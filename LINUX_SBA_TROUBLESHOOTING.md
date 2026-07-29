# CST8246 Final SBA — Troubleshooting Log

MN=76. Notes from setting up and testing the automated SBA scripts
(SSH, Basic Mail, Master/Slave DNS, Advanced Web Hosting) on RHEL 8
in VMware Workstation. Kept here so the same issues don't cost time
twice.

---

## 1. VM created with wrong guest OS type → no network, no drivers

**Symptom:** Fresh VM boots, `ip a` shows only `lo` — no NICs at all,
no network icon in the GUI top bar.

**Cause:** When creating the VM in VMware, guest OS was set to
"Other" instead of "Linux → Red Hat Enterprise Linux 8 64-bit."
VMware then defaults to legacy virtual hardware:
- NIC type: PCnet32 (`vlance`) — a driver RHEL 8 doesn't ship anymore
- SCSI controller: BusLogic — same problem, no modern driver

**Diagnosis path:**
```bash
ip a                          # only lo, no ensXXX interfaces
lspci | grep -i ethernet      # confirms hardware exists (PCnet32 found)
lsmod | grep pcnet32          # empty — module not loaded
modprobe pcnet32               # FATAL: Module not found
```
`lspci` finding hardware but `modprobe` failing confirms it's a
missing-driver issue, not a VMware attachment issue.

**Fix:** Delete the VM, recreate with guest OS explicitly set to
**Linux → Red Hat Enterprise Linux 8 64-bit**. This makes VMware
default to e1000/vmxnet3 NICs and LSI Logic SCSI automatically —
no manual `.vmx` patching needed.

---

## 2. Reused/snapshotted VM mistaken for a fresh install

**Why it matters:** The exam explicitly states a clone, snapshot, or
backup does not count as a fresh installation and can invalidate
the test.

**Check before trusting any VM is "fresh":**
```bash
rpm -q --queryformat '%{INSTALLTIME:date}\n' basesystem
journalctl --list-boots        # long boot history = reused VM
rpm -q bind httpd postfix sshpass   # should ALL say "not installed"
```
Caught a case where the install date printed a date from a month
prior — VM was a leftover SBA1 snapshot, not a real fresh install.

---

## 3. `dnf install` failing with 403 / SSL chain errors

**Symptom:**
```
Errors during downloading metadata for repository 'rhel-8-for-x86_64-baseos-rpms'
Status code: 403 for https://cdn.redhat.com/...
```
or, separately:
```
curl: (60) SSL certificate problem: self signed certificate in certificate chain
```

**Cause:** Subscription entitlement invalidated (consumer profile
deleted server-side — common after snapshot/clone reuse). Confirmed
via:
```bash
subscription-manager status
```
which showed the registered consumer profile had been deleted from
the entitlement server.

**Fix:**
```bash
subscription-manager clean
subscription-manager register --username <user> --password <pass>
subscription-manager attach --auto
subscription-manager repos --enable rhel-8-for-x86_64-baseos-rpms
subscription-manager repos --enable rhel-8-for-x86_64-appstream-rpms
dnf repolist        # confirm both repos show non-zero package counts
```
Note: internet connectivity (`ping 8.8.8.8`) working is not proof
package installs will work — subscription state is separate from
raw network reachability.

---

## 4. Wrong RED interface name assumed in config

**Symptom:** `setup_httpd.sh` fails at the alias-IP step:
```
Device "enp1s0" does not exist.
Cannot find device "enp1s0"
```

**Cause:** `config.sh` had a guessed placeholder (`enp1s0`) instead
of the VM's actual interface name.

**Fix:** Check actual names with `ip route` or `ip a`, update
`RED_IFACE` (and `ALIAS_IFACE`) in `config.sh` accordingly. On this
hardware it turned out to be `ens192` (RED network) and `ens160`
(NAT/internet). **Interface names can differ per VM/hypervisor —
always confirm on install, don't assume from a previous run.**

---

## 5. Apache HTTPS vhost fails syntax check — default `ssl.conf` conflict

**Symptom:**
```
AH00526: Syntax error on line 85 of /etc/httpd/conf.d/ssl.conf:
SSLCertificateFile: file '/etc/pki/tls/certs/localhost.crt' does not exist or is empty
```

**Cause:** `mod_ssl` installs a default `ssl.conf` referencing a
placeholder cert that's never generated. It's separate from (and
conflicts with) the custom `secure-ssl.conf` vhost the setup script
writes for `secure.blue.lab`.

**Fix:** Disable the default file before writing the custom one:
```bash
mv /etc/httpd/conf.d/ssl.conf /etc/httpd/conf.d/ssl.conf.disabled
```
Now baked into `setup_httpd.sh` automatically — runs this move
before generating the real cert and vhost config.

---

## 6. Apache starts fine but nothing listens on 443

**Symptom:** `systemctl status httpd` shows `active (running)`, but:
```bash
ss -tlnp | grep :443     # returns nothing
curl https://secure.blue.lab/    # Connection refused
```

**Cause:** The default `ssl.conf` disabled in issue #5 was also the
file providing the `Listen 443 https` directive. Without it, Apache
never opens the port at all — no error, it just silently doesn't bind.

**Fix:** Add the directive explicitly into the custom vhost file:
```apache
Listen 443 https
<VirtualHost ${ALIAS_IP}:443>
    ...
```
Now included automatically at the top of `secure-ssl.conf` by
`setup_httpd.sh`.

---

## 7. Manual SSH key exchange is too slow/error-prone under exam time pressure

**Problem:** Copy-pasting public keys into `authorized_keys` by hand
on both `foo` and `root` is exactly the kind of step that gets
fumbled under a 1-hour timer.

**Fix:** Automated with `sshpass` since the account passwords are
already known (`foo`/`bar`, `root`/`abc`):
```bash
ssh-keygen -t rsa -b 2048 -N "" -f ~/.ssh/id_rsa   # if no keypair yet
dnf install -y sshpass
sshpass -p "$ADMIN_PASS" ssh-copy-id -o StrictHostKeyChecking=no "$ADMIN_USER@$RED_IP"
sshpass -p "$ROOT_PASS"  ssh-copy-id -o StrictHostKeyChecking=no "root@$RED_IP"
```
Wrapped into `setup_ssh_keys.sh`, which also self-tests passwordless
login immediately after, and auto-includes a third `EXTRA_USER` if
one is set in `config.sh`.

---

## 8. Unknown "extra user" requirement (exam notice, not yet specified)

The official exam guidelines state: *"You will create and use
another user account during the exam"* — beyond the given `foo`
account, with no further detail until exam day.

**Handling:** Added placeholder variables to `config.sh`:
```bash
EXTRA_USER=""
EXTRA_PASS=""
```
plus a standalone `setup_extra_user.sh` that no-ops if left blank,
and creates the account (with `.ssh` prepped for key auth) once
filled in. `setup_ssh_keys.sh` automatically detects and includes
it in the key push if set. Kept separate from `setup_ssh.sh` so
nothing already working needs to be touched under time pressure.

---

---

## Quick-reference commands (diagnostics under time pressure)

Commands that came up repeatedly while debugging — useful to have in
one place rather than re-deriving them mid-exam.

### iptables — inspecting and resetting firewall state
```bash
iptables -L -n --line-numbers        # list all rules with line numbers, no DNS lookups (fast)
iptables -L INPUT -n -v              # INPUT chain only, with packet/byte counters
iptables -F                          # flush (delete) all rules in all chains
iptables -F INPUT                    # flush just the INPUT chain
iptables -X                          # delete any custom chains (run after -F)
iptables -P INPUT ACCEPT             # temporarily open everything — use ONLY to rule out
                                      # firewall as the cause, then restore default-deny after
iptables-save > /etc/sysconfig/iptables   # persist current rules to survive reboot
iptables-restore < /etc/sysconfig/iptables # reload saved rules
```
`firewall_helpers.sh`'s `open_port()` already checks for duplicate
rules before adding (`iptables -C ...`), so re-running a setup script
is safe and won't stack the same rule twice.

### Checking what's actually listening on a port
```bash
ss -tlnp                    # all TCP ports currently listening, with owning process
ss -tlnp | grep :443        # check one specific port (443, 53, 25, 389, 22, 80 etc.)
ss -ulnp | grep :53         # UDP listeners (needed for DNS — it uses both TCP and UDP)
netstat -tlnp | grep :80    # older alternative if ss isn't available
```
Key lesson from today: `systemctl status <service>` showing
`active (running)` does **not** guarantee the port is actually open
— always cross-check with `ss` for anything network-facing. A
service can be "running" while its config forgot to `Listen` on the
port you need (this is exactly what happened with Apache/443).

### Service restarts and status — the services this SBA touches
```bash
systemctl status sshd named httpd postfix   # check all four minor/major services at once
systemctl restart sshd
systemctl restart named        # DNS — restart after any zone file edit
systemctl restart httpd        # after any vhost/ssl config change
systemctl restart postfix      # after any main.cf change
systemctl enable --now <service>   # enable at boot AND start now, one command
journalctl -xe -u <service> --no-pager | tail -30   # last 30 log lines if a service won't start
```

### Config syntax checks — catch errors before restarting
```bash
named-checkconf                      # BIND main config
named-checkzone blue.lab /var/named/blue.lab.zone   # a specific zone file
httpd -t                             # Apache config, all vhosts
apachectl -S                         # show parsed vhost bindings (IP:port -> ServerName)
postfix check                        # Postfix config sanity check
```
Running the relevant check before `systemctl restart` catches typos
immediately instead of finding out from a failed restart.

### Network basics
```bash
ip a                          # all interfaces + assigned IPs
ip route                      # routing table, confirms which interface is "default"
nmcli con show                # NetworkManager connection profile names
ping -c 2 <ip>                 # basic reachability
dig @<ip> <domain> +short      # quick DNS query against a specific server
curl -sk --resolve host:port:ip https://host/   # test a vhost by name without needing
                                                 # DNS to already resolve it
```


1. **Never trust a VM is fresh without checking** — install date,
   boot history, and confirming zero relevant packages installed.
2. **Guest OS selection in the hypervisor matters** — wrong
   selection cascades into NIC driver, SCSI controller, and other
   hardware mismatches that look unrelated at first.
3. **Interface names are not portable across VMs** — always verify,
   never hardcode from memory.
4. **`systemctl status: active` does not mean a port is actually
   open** — always confirm with `ss -tlnp` for anything
   network-facing.
5. Subscription/registration issues are a real risk on cloned/reused
   lab VMs and will silently block every `dnf install` in the whole
   pipeline if not caught early.

# CST8246 Lab 6 - Troubleshooting Reference

MN=76 | SRV 172.16.30.76 | CLT 172.16.31.76 | ALIAS 172.16.32.76 | iface ens192

---

## 1. `nc` testing — "Broken pipe" / 400 Bad Request

**Symptom:** `nc localhost 80` sends a `GET` request, connection drops or returns 400.

**Cause:** HTTP/1.1 requires a `Host:` header. Requests also need a blank line to terminate — miss it and the server times out or rejects malformed input.

**Fix:**
```bash
nc localhost 80
GET /index.html HTTP/1.1
Host: localhost
<press Enter on empty line>
```
Easier alternative — HTTP/1.0 doesn't require `Host:`:
```bash
nc localhost 80
GET /index.html HTTP/1.0
<press Enter twice>
```

---

## 2. Apache user/group must exist before restart

**Cause:** `User apache` / `Group apache` directives fail if the account doesn't exist (rare on RHEL since `dnf install httpd` normally creates it, but worth checking).

**Fix:**
```bash
getent group apache &>/dev/null || groupadd -r apache
id apache &>/dev/null || useradd -r -g apache -d /var/www -s /sbin/nologin apache
```

---

## 3. DNS zone file wrong path

**Symptom:** `named-checkzone` / script errors: `zone file not found`.

**Cause:** Our BIND setup (Lab 4) uses `/var/named/fwd.<domain>`, **not** `/var/named/<domain>.zone`. Always confirm actual convention before scripting:
```bash
cat /var/named/fwd.example76.lab
```

---

## 4. Missing DNS A records

**Symptom:** `dig` returns `NXDOMAIN` for a hostname even though the zone is authoritative.

**Cause:** Record was never added to the zone file (host record for the server itself is easy to forget — DNS setup typically only covers `ns1`/`ftp`/service records, not the machine's own hostname).

**Fix:** Add records + bump serial + reload:
```bash
echo "kass0079-SRV   IN A    172.16.30.76" >> /var/named/fwd.example76.lab
# increment the serial number in the SOA record, then:
named-checkzone example76.lab /var/named/fwd.example76.lab
systemctl reload named
```

---

## 5. Stale DNS resolver (stray nameserver)

**Symptom:** `ping <hostname>` fails or resolves via wrong server; `/etc/resolv.conf` shows an unexpected `nameserver` (e.g. `192.168.197.2`) instead of the lab DNS server.

**Cause:** DHCP on an internet-facing NIC (separate from the lab NIC) injects its own DNS server into `resolv.conf`, overriding the lab's BIND server.

**Fix:**
```bash
nmcli con mod ens192 ipv4.dns 172.16.30.76
nmcli con mod ens192 ipv4.dns-search example76.lab
nmcli con mod ens192 ipv4.ignore-auto-dns yes
nmcli con up ens192
```
If a second NIC (e.g. internet-facing) keeps re-injecting a nameserver, disable auto-dns on it too:
```bash
nmcli con mod <other-nic> ipv4.ignore-auto-dns yes
```

---

## 6. `/etc/hosts` typo — 127.x instead of 172.x

**Symptom:** Name resolves locally but to the wrong/loopback address.

**Cause:** Manual edit typo — `127.16.30.76` instead of `172.16.30.76`. `/etc/hosts` (`files`) is checked before DNS, so a bad entry here silently overrides correct DNS records.

**Fix:** Always double check:
```bash
cat /etc/hosts
```

---

## 7. `dig` not expanding short names (false alarm)

**Symptom:** `dig kass0079-SRV` returns `SERVFAIL`/`NXDOMAIN` even though `ping kass0079-SRV` works or should work.

**Cause:** Unlike `ping`/`curl`, plain `dig` does **not** apply the `search` domain from `resolv.conf` by default.

**Fix / correct test:**
```bash
dig +search kass0079-SRV
# or just use the FQDN directly:
dig kass0079-SRV.example76.lab
```
Trust `ping`/`getent hosts` over bare `dig` when testing short-name resolution.

---

## 8. `AH00534: More than one MPM loaded`

**Symptom:** `httpd` fails to start after adding a manual `LoadModule mpm_prefork_module` line to `httpd.conf`.

**Cause:** RHEL's default `httpd` package already loads `mpm_event` via `/etc/httpd/conf.modules.d/00-mpm.conf`. Adding a second MPM (`prefork`) in `httpd.conf` conflicts — only one MPM can be active.

**Fix:** Disable the default in `00-mpm.conf`, keep only one:
```bash
sed -i '/mpm_event_module/s/^LoadModule/#LoadModule/' /etc/httpd/conf.modules.d/00-mpm.conf
sed -i '/mpm_worker_module/s/^LoadModule/#LoadModule/' /etc/httpd/conf.modules.d/00-mpm.conf
apachectl -M | grep mpm    # should show exactly one
```

---

## 9. `Config variable ${VAR} is not defined`

**Symptom:** `AH00111` syntax error referencing a literal `${...}` string.

**Cause:** A config file has an unsubstituted shell/template variable left in as literal text (e.g. copy-pasted from a template without running it through a script).

**Fix:** Find and replace with the actual value:
```bash
grep -rn 'EXAMPLE_DOM' /etc/httpd/conf/ /etc/httpd/conf.d/
sed -i 's/\${EXAMPLE_DOM}/example76.lab/g' <file>
```

---

## 10. `SSLCertificateFile: does not exist or is empty`

**Cause (compound):**
1. Wrong path (typo, e.g. `examples76.key` instead of `example76.key`, or wrong directory).
2. Wrong file type — `SSLCertificateFile` must point at the `.cert`, never the `.key`.

**Fix:** Confirm real paths first, then correct:
```bash
ls /etc/httpd/tls/cert/ /etc/httpd/tls/key/
grep -n 'SSLCertificateFile\|SSLCertificateKeyFile' /etc/httpd/conf.d/*.conf /etc/httpd/conf/httpd.conf
```

---

## 11. Leftover/duplicate VirtualHost blocks

**Symptom:** Same errors persist even after fixing the "clean" vhost file.

**Cause:** An earlier manual edit left a second (broken) `<VirtualHost>` block directly inside `httpd.conf`, in addition to the correct one in `conf.d/vhosts.conf`. Apache parses both.

**Fix:** Find and remove or comment out the stale block:
```bash
grep -n 'VirtualHost' /etc/httpd/conf/httpd.conf
sed -n '365,387p' /etc/httpd/conf/httpd.conf     # confirm exact range
sed -i '365,386d' /etc/httpd/conf/httpd.conf      # delete
# OR, to keep for reference/grading:
sed -i '365,386s/^/#/' /etc/httpd/conf/httpd.conf # comment out every line
```

---

## 12. `IncludeOptional conf.d/*.conf` commented out — root cause of multiple symptoms

**Symptom:** Vhost configs exist and look correct, but `apachectl -S` doesn't list them; port 443 never listens even though `Listen 443` is present somewhere; clients see the old/default page instead of vhost content.

**Cause:** `httpd.conf` had `#IncludeOptional conf.d/*.conf` — commented out. **None** of the files in `conf.d/` (vhosts, SSL, everything) were being loaded at all.

**Fix:**
```bash
grep -n "conf.d" /etc/httpd/conf/httpd.conf
sed -i 's/^#IncludeOptional conf.d\/\*.conf/IncludeOptional conf.d\/*.conf/' /etc/httpd/conf/httpd.conf
apachectl -t && systemctl restart httpd
apachectl -S    # confirm your vhosts now show up
```
**Always confirm with `apachectl -S`** — it lists exactly which VirtualHosts Apache actually parsed. Fastest way to catch "my config isn't being loaded" problems.

---

## 13. Testing firewall from SRV itself (false negative)

**Symptom:** `curl` from SRV to its own alias IP gets "Connection refused" even though the config is correct.

**Cause:** The firewall rule "reject server network access to all HTTP ports" correctly blocks SRV (172.16.30.0/24) from reaching itself. This is expected behavior, not a bug — SRV's own curl request is a client request originating from `SERVER_NET`.

**Fix:** Always test from CLT (172.16.31.0/24), which is explicitly allowed:
```bash
# from CLT:
curl -k https://secure.example76.lab
```
Check iptables counters to confirm which rule fired:
```bash
iptables -Z INPUT            # zero counters first
# run the test, then:
iptables -L INPUT -n -v --line-numbers
```

---

## 14. Duplicate static IP across interfaces → routed via `lo`

**Symptom:** `ping <alias-IP>` succeeds instantly with unrealistically low latency; `curl` to the same IP gets "Connection refused"; SRV-side iptables counters stay at 0,0 (traffic never arrives).

**Cause:** The alias IP (e.g. `172.16.32.76`, meant only for SRV) was also statically assigned on a CLT interface. The kernel treats it as a local address and routes it via loopback (`dev lo`) instead of sending it out over the network — so it never reaches SRV at all.

**Diagnosis:**
```bash
ip route get 172.16.32.76
# "local ... dev lo" = duplicate IP assigned locally
```

**Fix:** Remove the stray IP from the wrong machine/interface, both live and in the saved profile:
```bash
ip addr del 172.16.32.76/24 dev <iface>
nmcli con mod <profile> -ipv4.addresses 172.16.32.76/24
nmcli con up <profile>
```
Always double-check saved nmcli profiles, not just live `ip a` state — a reboot or `con up` will silently reapply a stale static IP.

---

## General debugging order that worked

1. `curl -v` before `nc` — removes typing/timing variables.
2. `ss -tulnp | grep :<port>` — confirm the service is actually listening, and on which address.
3. `apachectl -S` — confirms which vhosts are *actually* loaded, not just what's on disk.
4. `apachectl -t` — syntax only; does **not** catch binding conflicts or missing includes.
5. `journalctl -u httpd -n 30` / `systemctl status httpd` — real failure reason when restart "succeeds" but service misbehaves.
6. `ip route get <ip>` — catches duplicate-IP/routing issues that ping/curl alone won't explain.
7. Test firewall rules from the correct source network — not from the server itself.
8. `iptables -Z INPUT` then retest then `-L -n -v` — pinpoints exactly which rule matched.

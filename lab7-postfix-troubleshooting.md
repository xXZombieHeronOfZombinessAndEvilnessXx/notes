# CST8246 Lab 7 – Postfix Mail Server Troubleshooting

Environment: `kass0079-SRV` (172.16.30.76), `example76.lab`, zone file `/var/named/fwd.example76.lab`

## Issue 1: `dig mx example76.lab` returned NXDOMAIN on SRV

**Symptom:** Query showed `SERVER: 192.168.197.2#53` instead of the local BIND server.

**Cause:** `/etc/resolv.conf` was pointing to an external/DHCP-assigned DNS server instead of SRV itself. NetworkManager kept overwriting manual edits on every restart.

**Fix:**
- Set `PEERDNS=no` and `DNS1=172.16.30.76` in the BLUE interface config (`ens160`)
- Disabled `PEERDNS` on the RED interface as well so DHCP couldn't re-inject its DNS server
- Restarted NetworkManager and confirmed `/etc/resolv.conf` held `nameserver 172.16.30.76`

## Issue 2: MX record not appearing in `dig` results despite correct-looking zone file

**Symptom:** `ANSWER: 0` even after adding the MX line and restarting `named`.

**Cause:** The MX record line had a blank owner name, so it inherited the owner from the line above (`mail`) instead of applying to the zone apex. This created an MX record for `mail.example76.lab`, not for `example76.lab`.

**Fix:** Explicitly set the owner to `@`:
```
@    IN  MX  10  mail.example76.lab.
```

## Issue 3: False alarm — typo in dig command

Ran `dig mix example76.lab` instead of `dig mx example76.lab`, which queried a nonexistent name (`mix.`) and returned NXDOMAIN. Not a real config issue — just a typo.

## Issue 4: CLT couldn't send mail — `/usr/sbin/sendmail: No such file or directory`

**Cause:** CLT had no MTA installed; `mailx` alone can't hand off mail without a `sendmail` binary.

**Fix:**
```bash
dnf install sendmail -y
```
Configured `/etc/mail.rc` to relay through SRV:
```
set smtp=smtp://172.16.30.76:25
```

## Issue 5: `550 5.1.1 Recipient address rejected: User unknown in local recipient table`

**Cause:** The `geeks` alias didn't exist yet in `/etc/aliases` on SRV.

**Fix:** Added to `/etc/aliases`:
```
dnsadmin:   root
geeks:      cst8246, dnsadmin, abc@mail.example76.lab.
```
Rebuilt the alias database:
```bash
postalias /etc/aliases
postalias -q geeks /etc/aliases
```

## Outcome

After these fixes, all three required tests delivered successfully with `250 2.0.0 Ok: queued`:
- `geeks@[172.16.30.76]` (IP-based)
- `cst8246@mail.example76.lab` (hostname-based)
- `geeks@example76.lab` (domain-based / masquerade)

## Note for future runs

Firewall automation script assumes the alias subnet is `172.16.32.0/28` — verify this matches the actual alias network before relying on it.

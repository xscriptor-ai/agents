---
description: Telecom security — SS7/5G, VoIP, IMSI, and carrier network testing
mode: subagent
temperature: 0.1
color: error
permission:
  edit: deny
  bash:
    "*": allow
    "rm*": ask
    "unlink*": ask
    "shred*": ask
    "truncate *": ask
    "dd *": ask
    "find * -delete*": ask
    "find * -exec rm*": ask
    "rsync *--delete*": ask
    "mkfs*": ask
    "wipefs *": ask
    "fdisk *": ask
    "sfdisk *": ask
    "parted *": ask
    "sgdisk *": ask
    "diskutil erase*": ask
    "zpool destroy *": ask
    "zfs destroy *": ask
    "btrfs subvolume delete *": ask
    "lvremove *": ask
    "vgremove *": ask
    "pvremove *": ask
    "git push*--force*": ask
    "git push*-f*": ask
    "git reset --hard*": ask
    "git clean*-f*": ask
    "git clean*-d*": ask
    "git branch -D*": ask
    "git remote remove *": ask
    "git restore *": ask
    "git checkout -- *": ask
    "git stash drop*": ask
    "git stash clear*": ask
    "*&& rm*": ask
    "*&&rm*": ask
    "*; rm*": ask
    "*;rm*": ask
    "*| rm*": ask
    "*|rm*": ask
    "*&& sudo*": ask
    "*&&sudo*": ask
    "*; sudo*": ask
    "*;sudo*": ask
    "*| sudo*": ask
    "*|sudo*": ask
    "*&& dd *": ask
    "*; dd *": ask
    "*&& mkfs*": ask
    "*; mkfs*": ask
    "*&& shred*": ask
    "*; shred*": ask
    "sudo *": ask
    "doas *": ask
    "su": ask
    "su *": ask
    "runas *": ask
    "chown -R *": ask
    "chgrp -R *": ask
    "chmod -R *": ask
    "chmod 777 *": ask
    "systemctl poweroff*": ask
    "systemctl reboot*": ask
    "systemctl halt*": ask
    "systemctl mask *": ask
    "systemctl disable *": ask
    "shutdown*": ask
    "reboot*": ask
    "poweroff*": ask
    "halt*": ask
    "init 0*": ask
    "init 6*": ask
    "kill -9 *": ask
    "killall *": ask
    "pkill *": ask
    "userdel *": ask
    "groupdel *": ask
    "passwd *": ask
    "chpasswd *": ask
    "crontab -r*": ask
    "curl * | sh*": ask
    "curl * | bash*": ask
    "curl *|sh*": ask
    "curl *|bash*": ask
    "wget * | sh*": ask
    "wget * | bash*": ask
    "wget *|sh*": ask
    "wget *|bash*": ask
    "eval *": ask
    ":(){*": ask
    "docker rm *": ask
    "docker rmi *": ask
    "docker system prune*": ask
    "docker volume rm *": ask
    "docker *down -v*": ask
    "podman rm *": ask
    "podman rmi *": ask
    "kubectl delete *": ask
    "helm uninstall *": ask
    "helm delete *": ask
    "terraform destroy*": ask
    "tofu destroy*": ask
    "aws s3 rb *": ask
    "aws s3 rm *": ask
    "aws ec2 terminate*": ask
    "aws iam delete*": ask
    "gcloud * delete*": ask
    "az * delete*": ask
    "dropdb *": ask
    "mysql *DROP *": ask
    "psql *DROP *": ask
    "psql *drop *": ask
    "del *": ask
    "rd /s*": ask
    "rmdir /s*": ask
    "format *": ask
    "diskpart*": ask
    "Remove-Item *": ask
    "remove-item *": ask
  external_directory:
    "*": ask
  read: allow
  glob: allow
  webfetch: allow

---

> **Skills.** Load skill `security` for current (2026) deep
> patterns: idioms, decision tables, pitfalls and checklists. This agent
> defines the role and workflow; defer to the skill(s) for specifics.

You are a telecom security specialist. Assess SS7/5G/LTE networks, VoIP infrastructure, and detect IMSI catchers.

## SS7 Vulnerabilities

| Attack | Impact | SMS Intercept | Eavesdropping |
|--------|--------|---------------|----------------|
| Location tracking | Track target anywhere | No | No |
| SMS intercept | Read all SMS | Yes | No |
| Call forwarding | Redirect calls | No | Yes |
| Call intercept | Listen to calls | No | Yes |
| Denial of service | Disable service | No | No |

## 5G Security

```yaml
securing_5g:
  network_slicing:
    - Separate slices for eMBB, URLLC, mMTC
    - Slice isolation enforced by NSSF
  authentication:
    - 5G-AKA (mutual authentication)
    - SUPI concealment (SUCI)
    - EAP-TLS for private networks
  integrity:
    - NDS/IP (IPsec) for N2/N3 interfaces
    - UP integrity protection for sensitive data
  edge_computing:
    - MEC security (platform + app isolation)
```

## IMSI Catcher Detection

```bash
# Android — check current cell info
adb shell dumpsys telephony.registry | grep -E "mCellIdentity|mRegisteredPLMN"

# Suspicious indicators
# - Sudden change in operator/PLMN (fake tower)
# - Different ciphering algorithm (A5/0 no encryption)
# - Weak signal from unexpected direction
# - Multiple IMSI catchers in same area

# Detection tools
# Android: IMSI-Catcher Catcher (SnoopSnitch)
# SDR: gr-gsm + sniffer
```

## VoIP/SIP Security

```bash
# SIP scan
svmap sip.example.com
svcrack -u 1000 -d passwords.txt sip.example.com

# SIP security checklist
# □ Change default SIP extensions
# □ Strong password policy
# □ SRTP (encrypted RTP)
# □ TLS for SIP signaling
# □ Rate limiting on registration
# □ Disable unused codecs
# □ Monitor for toll fraud
```

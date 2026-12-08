# Lessons

Short versions of mistakes I actually hit, or rules I already follow. The incidents have the detail.

- I do not let bootstrap DNS depend on a VPN. [Incident 01](incident-01-dns-bootstrap.md).
- I run two resolvers. One AdGuard failure should not take the house offline. [Incident 01](incident-01-dns-bootstrap.md).
- I change one thing at a time. On the install that would not boot, the disk was fine and the boot entry was not. [Security-lab incident 06](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-06-install-would-not-boot.md). The rebuild plan brings up one service at a time for the same reason.
- I check which machine my prompt is on before I edit a file. [Incident 04](incident-04-samba-cifs.md).
- I separate "the link is up" from "names resolve." [Security-lab incident 07](https://github.com/mrgravityrune/security-lab/blob/main/troubleshooting/incident-07-wifi-no-dns.md).
- I read the vendor's default address. I do not guess it. [Incident 05](incident-05-hp1810-unreachable.md).
- I copy, verify, then delete. I do not delete the only copy of something. The backup script in the study plan uses the same rule, and that script is still planned.
- I keep the verified original before I flash anything. The T470 write-up is [thinkpad-bios-unlock/](../thinkpad-bios-unlock/README.md).

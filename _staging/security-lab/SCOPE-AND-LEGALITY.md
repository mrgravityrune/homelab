# Scope and legality

This is the rule for everything else in this repo.

I only test systems I own, or systems where I have written permission. I do not scan my ISP, my neighbours, or public websites. Wireless tests are only against my own network.

I live in the United States, in Oregon. The Computer Fraud and Abuse Act applies to me, and so does Oregon law. I am not a lawyer, and this page is not legal advice. My working rule is narrower than an argument about statutes: if it is not mine and I do not have permission, I do not touch it.

For practice that is not my own hardware, I use platforms that invite it: Hack The Box, TryHackMe, and picoCTF.

The lab I want looks like this: attacker and target virtual machines on an isolated network, with no path to the home LAN. That network is **Planned**. It is not built. The Kali VM I have today uses libvirt's default NAT network, so it can reach the internet. I am not calling that isolated. The design is in [lab-network/isolated-lab-design.md](lab-network/isolated-lab-design.md).

Bug bounty practice only inside a program's published scope.

I never put real credentials, personal data, or out-of-scope targets in this repo.

## Verification

- [ ] This matches the rule you want public
- [ ] You have not added scan logs, credentials, or someone else's network

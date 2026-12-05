# Roadmap

**Status:** Planned. Every box below is open. Nothing on this page is a claim that the work is done.

Security+ study has started in a small way (practice questions and acronym flashcards, Oct 29 to Nov 2 2026). That does not check the certification box. I hold no certifications, and I have no exam date.

## Verification

- [ ] I have re-read this list and it still matches what I intend to do next

## Checklist

- [ ] Wazuh, after the [feasibility note](11-wazuh-feasibility.md). Not installed anywhere today.
- [ ] OPNsense on `hyena` under Proxmox, plus a USB gigabit NIC for that role.
- [ ] Lab VLAN and port mirroring on the HP 1810-24G.
- [ ] ufw default-deny on the Linux servers, and a written firewalld policy on Fedora. See [hardening](08-security-hardening.md).
- [ ] Monitoring, Uptime Kuma first.
- [ ] Backups I have actually restored. restic is a candidate. The current nightly copy is not this checkbox.
- [ ] Ansible for the [rebuild](09-rebuild-plan.md).
- [ ] Tailscale ACLs.
- [ ] Security+ SY0-701, after the fundamentals work in the security-lab study plan. Studying is not the same as holding the cert.

## Related

- [Wazuh feasibility](11-wazuh-feasibility.md)
- Staged study plan: [`../_staging/security-lab/study-plan/README.md`](../_staging/security-lab/study-plan/README.md)

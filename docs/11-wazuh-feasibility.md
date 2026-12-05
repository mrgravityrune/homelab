# Wazuh feasibility

**Status:** Planned. Wazuh is not installed on `hyena`, `jackal`, `control`, or `coyote`.

An earlier template of this repository's README described a Wazuh manager on `jackal` with agents on the other machines. That text was wrong. I am leaving this note so the mistake is not repeated.

## Verification

- [ ] Still not installed
- [ ] Hyena's size is written down before any install decision

TODO(Marlo): if you did install Wazuh after these notes, replace this page with the date and the host. If you did not, leave the status as Planned.

TODO(Marlo): on `hyena`, run `nproc && free -h && df -h /` and paste the result here before choosing a manager host.

## The question

Can `hyena` run Wazuh?

Wazuh's single-node quick start wants about 4 CPU cores, 8 GB of RAM, and 50 GB of disk. I do not have `hyena`'s specs written down. It is an old laptop. That gap is why I am not putting the manager there by default.

## Options, none chosen

**Status:** Planned: choose a manager host.

- Manager on `jackal` (about 14 GB RAM and 8 threads, which is closer to the quick-start size than an unknown old laptop), with agents on the other machines.
- Manager on a future rebuilt server, agents elsewhere.
- Skip it until the [rebuild](09-rebuild-plan.md) has a machine I am willing to dedicate.

I have no screenshots and no alerts. There is nothing to detect yet because the software is not there.

## Related

- [Roadmap](10-roadmap.md)
- [Hosts](01-overview-and-hosts.md)

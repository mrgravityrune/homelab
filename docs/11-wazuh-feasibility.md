# Wazuh feasibility

**Status:** Planned. Wazuh is not installed on `hyena`, `jackal`, `control`, or `coyote`.

## Verification

- [x] Still not installed

Hyena is an old laptop, and I never measured its CPU, RAM, or disk. Wazuh stays Planned until I choose a manager host.

## The question

Can `hyena` run Wazuh?

Wazuh's single-node quick start wants about 4 CPU cores, 8 GB of RAM, and 50 GB of disk. Hyena is an old laptop, so the manager is not going there by default.

## Options, none chosen

**Status:** Planned: choose a manager host.

- Manager on `jackal` (about 14 GB RAM and 8 threads, which is closer to the quick-start size than an unknown old laptop), with the other machines reporting in.
- Manager on a future rebuilt server, with the other machines reporting in.
- Skip it until the [rebuild](09-rebuild-plan.md) has a machine I am willing to dedicate.

Nothing is collecting alerts yet, because the software is not installed.

## Related

- [Roadmap](10-roadmap.md)
- [Hosts](01-overview-and-hosts.md)

# Frequently Asked Questions

Browse by category or use the troubleshooting quick links below.

## Categories

| Category | Questions | Description |
|----------|-----------|-------------|
| [Platform Comparisons](FAQ-Platform-Comparisons) | 6 | How COI differs from Docker, DevContainers, Distrobox, plain VMs, and Docker Sandboxes |
| [Security and Trust](FAQ-Security-and-Trust) | 5 | What COI protects against, credential handling, prompt injection, and trustworthiness |
| [Setup and Operation](FAQ-Setup-and-Operation) | 9 | Platform support, configuration, Docker-in-COI, local AI models, and daily use |

## Troubleshooting Quick Links

**Agent freezes or hangs mid-task** - Almost always a full `/tmp`. See [Troubleshooting - Agent Freezes Completely Mid-Task](Troubleshooting#agent-freezes-completely-mid-task) for diagnosis steps and fixes.

**Many orphaned firewalld zone bindings** - Usually caused by Docker running on the host, not COI. Run `coi clean --orphans` to clean up. See [Troubleshooting - Orphaned Firewalld Zone Bindings](Troubleshooting#orphaned-firewalld-zone-bindings) for details.

## More Questions?

[Join the COI community on Slack](https://slack.karafka.io) for live discussion and support.

---

## See Also

- [Troubleshooting](Troubleshooting) - Diagnosis steps for common operational issues
- [Security Monitoring](Security-Monitoring) - How COI detects and responds to threats
- [Architecture and Security Model](Architecture-and-Security-Model) - How COI's defense layers work
- [Getting Started](Getting-Started) - New to COI? Start here

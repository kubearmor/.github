<p align="center">
  <img src="https://kubearmor.io/img/kubearmor/kubearmor-light-bg.svg" alt="KubeArmor" width="360">
</p>

<p align="center">
  <b>Cloud-native runtime security enforcement, powered by eBPF and Linux Security Modules.</b><br/>
  A CNCF Sandbox project.
</p>

<p align="center">
  <a href="https://docs.kubearmor.io/kubearmor/">Documentation</a> ·
  <a href="https://docs.kubearmor.io/kubearmor/quick-links/deployment_guide">Get started</a> ·
  <a href="https://kubearmor.io/blog">Blog</a> ·
  <a href="https://cloud-native.slack.com/archives/C02R319HVL3">Slack</a> ·
  <a href="http://zoom.kubearmor.io">Community call</a>
</p>

---

## What KubeArmor does

KubeArmor restricts what a workload is allowed to do at the system level. Process execution, file
access, network operations, for pods, containers, and hosts.

Most runtime security tools watch an action, then react. They kill the process or quarantine the pod
*after* the code runs. KubeArmor decides inside the kernel, at a Linux Security Module hook, before
the action completes. An unauthorized `exec` returns `Permission denied`. Nothing runs first.

<img src="https://raw.githubusercontent.com/kubearmor/KubeArmor/main/.gitbook/assets/diagrams/fig2-decision-point.svg" alt="Two timelines for the same syscall. In the detect and respond model the syscall completes, a probe copies the event, a userspace engine matches a rule, and a kill or quarantine response lands milliseconds to minutes later, by which time the data is read or gone. In the inline model the LSM hook checks the rule inside the same syscall, which returns Permission denied, so nothing ran." width="100%">

That is why KubeArmor can sandbox an untrusted workload, and a detect-and-respond engine cannot.

## Start here

| I want to | Go to |
|---|---|
| Install it on a cluster in 2 minutes | [Deployment guide](https://docs.kubearmor.io/kubearmor/quick-links/deployment_guide) |
| Understand the design | [KubeArmor README](https://github.com/kubearmor/KubeArmor#readme) |
| Compare it to Falco or Tetragon | [Differentiation](https://docs.kubearmor.io/kubearmor/quick-links/differentiation) |
| Sandbox an AI agent or an untrusted model | [ModelArmor](https://docs.kubearmor.io/kubearmor/use-cases/modelarmor) |
| See which platforms are supported | [Support matrix](https://docs.kubearmor.io/kubearmor/quick-links/support_matrix) |
| Contribute a first patch | [Contribution guide](https://github.com/kubearmor/KubeArmor/blob/main/contribution/contribution_guide.md) |

```sh
helm repo add kubearmor https://kubearmor.github.io/charts
helm repo update kubearmor
helm upgrade --install kubearmor-operator kubearmor/kubearmor-operator -n kubearmor --create-namespace
```

## Repositories worth knowing

Around 40 repositories live here. These six are the ones a new visitor needs.

| Repository | What it is |
|---|---|
| [KubeArmor](https://github.com/kubearmor/KubeArmor) | The enforcement daemon. Start here. |
| [kubearmor-client](https://github.com/kubearmor/kubearmor-client) | `karmor`, the CLI for install, telemetry, and policy recommendation. |
| [charts](https://github.com/kubearmor/charts) | Helm charts for KubeArmor and the operator. |
| [policy-templates](https://github.com/kubearmor/policy-templates) | Ready-made hardening policies, mapped to MITRE, CIS, NIST, and STIGs. |
| [modelarmor](https://github.com/kubearmor/modelarmor) | Sandboxing for AI and ML workloads, with attack proofs of concept. |
| [kubearmor.io](https://github.com/kubearmor/kubearmor.io) | The website and the blog. |

Full list, grouped by purpose:
[Related Repositories](https://github.com/kubearmor/KubeArmor#related-repositories).

## Where it runs

- **Managed Kubernetes**: EKS, GKE, AKS, OKE, IKS.
- **Self-managed and on-prem**: any cluster, plus standalone containers.
- **VMs and bare metal**: through systemd, with or without Kubernetes.
- **IoT and edge**: x86_64 and ARM.
- **Hardened distros**: Bottlerocket, Talos, GKE COS work without node changes, because KubeArmor
  never replaces the container runtime.

Detail per platform and per LSM:
[support matrix](https://docs.kubearmor.io/kubearmor/quick-links/support_matrix).

## Community and governance

KubeArmor is community-governed and vendor-neutral.

| Document | What it covers |
|---|---|
| [Governance](https://github.com/kubearmor/KubeArmor/blob/main/GOVERNANCE.md) | Roles, voting, and how decisions get made. |
| [Maintainers](https://github.com/kubearmor/KubeArmor/blob/main/MAINTAINERS.md) | Current Maintainers and Reviewers, with affiliations. |
| [Code of Conduct](https://github.com/kubearmor/KubeArmor/blob/main/CODE_OF_CONDUCT.md) | We follow the CNCF Code of Conduct. |
| [Release process](https://github.com/kubearmor/KubeArmor/blob/main/RELEASES.md) | Cadence and support window. |
| [Security policy](https://github.com/kubearmor/KubeArmor/blob/main/SECURITY.md) | How to report a vulnerability. |

- **Biweekly community call** on [Zoom](http://zoom.kubearmor.io), with
  [public minutes](https://docs.google.com/document/d/1IqIIG9Vz-PYpbUwrH0u99KYEM1mtnYe6BHrson4NqEs/edit).
- **Questions** go to `#kubearmor` in CNCF Slack, or to
  [GitHub Discussions](https://github.com/kubearmor/KubeArmor/discussions).

<p align="center">
  <a href="https://www.cncf.io/projects/kubearmor/">
    <img src="https://raw.githubusercontent.com/cncf/artwork/master/other/cncf/horizontal/color/cncf-color.svg" alt="CNCF" width="300">
  </a>
</p>

<p align="center">
  <sub>KubeArmor is a Sandbox project of the Cloud Native Computing Foundation.
  The Linux Foundation has registered trademarks and uses trademarks.
  See <a href="https://www.linuxfoundation.org/trademark-usage">Trademark Usage</a>.</sub>
</p>

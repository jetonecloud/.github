<p align="center">
  <a href="https://jetonecloud.com">
    <img src="https://avatars.githubusercontent.com/u/244311199?s=200&v=4" alt="Jet1" height="88">
  </a>
</p>

<h2 align="center">Accountable infrastructure operations</h2>

<p align="center">
  Pipelines, AWS, and on-call, run under an SLA by a senior DevOps team,<br>
  in your repos and your cloud accounts.
</p>

<p align="center">
  <a href="https://jetonecloud.com/book"><img alt="Book a technical review" src="https://img.shields.io/badge/Book%20a%20technical%20review-2563eb?style=for-the-badge"></a>
  <a href="https://jetonecloud.com"><img alt="Website" src="https://img.shields.io/badge/Website-334155?style=for-the-badge"></a>
  <a href="https://jetonecloud.com/case-studies/zero-downtime-deployment-on-aws/"><img alt="Case study" src="https://img.shields.io/badge/Case%20study-334155?style=for-the-badge"></a>
</p>

---

## <img alt="" width="22" src="https://api.iconify.design/lucide/layers.svg?color=%232563eb"> What we do

Jet1 is a managed DevOps team. We take SLA-backed ownership of the parts of a platform that usually belong to nobody in particular.

| | | |
| :---: | --- | --- |
| <img alt="" width="24" src="https://api.iconify.design/lucide/rocket.svg?color=%232563eb"> | **Deploys** | CI/CD with canary releases and automatic rollback. No maintenance windows, no late-night deploys. |
| <img alt="" width="24" src="https://api.iconify.design/lucide/cloud.svg?color=%232563eb"> | **AWS** | Everything as code, least-privilege access, and a monthly cost-review pull request you approve line by line. |
| <img alt="" width="24" src="https://api.iconify.design/lucide/bell-ring.svg?color=%232563eb"> | **On-call** | Engineers who know your setup, backed by documented runbooks your team keeps. |

> [!NOTE]
> Everything we build lives in your repositories and your AWS accounts. If you stop working with us, there's nothing to migrate. Month to month, no lock-in.

## <img alt="" width="22" src="https://api.iconify.design/lucide/chart-line.svg?color=%232563eb"> Proof: FTL Transport

A full truck load freight platform in Australia, running 24/7 for dispatchers, drivers and customers.

| | Before | After |
| --- | --- | --- |
| **Deploy downtime** | 45–120 sec | **0 sec** |
| **Rollback** | 15–30 min, manual | **Under 90 sec, automatic** |
| **API latency** | 310 ms | **121 ms** |
| **Error rate under load** | 3.8% | **0.1%** |

[Read the case study →](https://jetonecloud.com/case-studies/zero-downtime-deployment-on-aws/)

## <img alt="" width="22" src="https://api.iconify.design/lucide/package-open.svg?color=%232563eb"> Open source

<img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache--2.0-2563eb">

| | Project | What it does |
| :---: | --- | --- |
| <img alt="" width="20" src="https://api.iconify.design/lucide/search-check.svg?color=%232563eb"> | [**preflight**](https://github.com/jetonecloud/preflight) | Read-only AWS audit you run on your own machine. Credentials never leave your laptop. |
| <img alt="" width="20" src="https://api.iconify.design/lucide/git-compare.svg?color=%232563eb"> | [**crosswind**](https://github.com/jetonecloud/crosswind) | Read-only Terraform drift checker: what changed, who changed it, why it matters. |
| <img alt="" width="20" src="https://api.iconify.design/lucide/lock.svg?color=%232563eb"> | [**bastion-free-ami**](https://github.com/jetonecloud/bastion-free-ami) | Private AWS access with no public bastion, inbound ports, or SSH keys. |
| <img alt="" width="20" src="https://api.iconify.design/lucide/shield-check.svg?color=%232563eb"> | [**hardened-al2023**](https://github.com/jetonecloud/hardened-al2023) | CIS-aligned Amazon Linux 2023 AMI, tested and scanned on every release. |
| <img alt="" width="20" src="https://api.iconify.design/lucide/server.svg?color=%232563eb"> | [**github-runner-ami**](https://github.com/jetonecloud/github-runner-ami) | Ephemeral, hardened AMI for self-hosted GitHub Actions runners. |

### <img alt="" width="20" src="https://api.iconify.design/lucide/terminal.svg?color=%232563eb"> Try Preflight in under a minute

No AWS account needed for the demo:

```sh
curl -fsSL https://jetonecloud.com/preflight | sh
preflight demo
```

<details>
<summary><b>Prefer to read the install script first?</b></summary>
<br>

```sh
curl -fsSL https://jetonecloud.com/preflight -o install.sh
less install.sh
sh install.sh
```

</details>

## <img alt="" width="22" src="https://api.iconify.design/lucide/route.svg?color=%232563eb"> How we work

**Discover** → **Align** → **Build** → **Operate**

Nothing reaches production without your sign-off.

## <img alt="" width="22" src="https://api.iconify.design/lucide/message-circle.svg?color=%232563eb"> Talk to an engineer

[**Book a free 20-minute technical review**](https://jetonecloud.com/book) or email [contact@jetonecloud.com](mailto:contact@jetonecloud.com).

<sub>Contributions are welcome. Report vulnerabilities privately via each repo's <code>SECURITY.md</code>.</sub>

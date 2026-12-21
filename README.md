![Awesome-Managed-Kubernetes Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord " /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ☸️ Awesome-Managed-Kubernetes

Top Managed Kubernetes (Open-Source & SaaS/Hosted Platforms) 🌟 Star if you like it! 🌟

---

## 📊 Sector Overview & Market Dynamics

The global **Managed Kubernetes Services** market is valued at approximately **$18.7 billion in 2025** (with the broader Kubernetes solutions & services market expanding from **~$2.6B in 2025 to $3.1B–$6.1B in 2026** at a 17%–21% CAGR). The sector exhibits a **concentrated, winner-take-most oligopoly at the hyperscaler tier**—dominated by AWS (EKS), Google Cloud (GKE), and Microsoft Azure (AKS)—paired with a **moderately fragmented long tail** of specialized multi-cloud, edge, and open-source platforms competing on developer experience, cost predictability, and hybrid-cloud flexibility.

---

## ☁️ SaaS / Hosted Platforms

Sorted by company size (annual revenue / valuation, descending):

| Platform | Provider | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Amazon EKS](https://aws.amazon.com/eks/) | Amazon (AWS) | **$0.10 / cluster / hour** (~$73/mo) for standard control plane + EC2/Fargate node costs | **No free tier for EKS control plane** ($0.10/hr always applies); eligible EC2 worker nodes (e.g., `t2.micro`/`t3.micro`) can use AWS 12-month Free Tier | **$797.5B** TTM revenue (FY2025: $716.9B) |
| [Google Kubernetes Engine (GKE)](https://cloud.google.com/kubernetes-engine) | Alphabet (Google Cloud) | **$0.10 / cluster / hour** management fee + GCE compute/storage costs | **$74.40 / month** free credit per billing account (covers 1 zonal Standard or Autopilot cluster control plane); regional clusters & compute excluded | **$471.1B** TTM revenue (FY2025: $402.8B) |
| [Azure Kubernetes Service (AKS)](https://azure.microsoft.com/en-us/products/kubernetes-service) | Microsoft | **$0.00 / cluster / hour** (Free tier) or **$0.10 / cluster / hour** (~$73/mo, Standard tier with SLA) + Azure VM costs | **Free forever control plane** (no Uptime SLA, intended for dev/test); Standard tier ($0.10/hr) required for 99.9%/99.95% SLA | **$331.8B** FY2026 revenue (FY2025: $281.7B) |
| [Red Hat OpenShift (ROSA / OSD)](https://www.redhat.com/en/technologies/cloud-computing/openshift) | IBM (Red Hat) | **$0.171 / 4 vCPU / hour** (ROSA on-demand) + $0.25/hr for Hosted Control Planes + AWS/GCP IaaS costs | **60-day free trial** for OpenShift Dedicated (waives Red Hat subscription fee for 1 cluster up to 40 vCPU; cloud IaaS costs still apply) | **$69.9B** TTM revenue (FY2025: $67.5B) |
| [Oracle Kubernetes Engine (OKE)](https://www.oracle.com/cloud/cloud-native/container-engine-kubernetes/) | Oracle | **$0.00 / cluster / hour** (Basic Cluster) + OCI compute costs | **Always Free**: $0 control plane (Basic Cluster) + up to **4 ARM Ampere A1 OCPUs, 24 GB RAM**, and 200 GB block storage | **$67.4B** FY2026 revenue (FY2025: $57.4B) |
| [DigitalOcean Kubernetes (DOKS)](https://www.digitalocean.com/products/kubernetes) | DigitalOcean | **$0.00 / cluster / hour** (Standard control plane) or **$40 / month** (HA control plane); worker nodes start at **$12 / month** | **Free forever standard control plane** (no management fee; worker nodes, load balancers, and block storage billed separately) | **$1.1B** TTM revenue (FY2025: $901.4M) |
| [Spectro Cloud Palette](https://www.spectrocloud.com/) | Spectro Cloud | **Usage-based** (kilocore hours for cloud/virtual, per-node for edge/bare metal, flat per-GPU for PaletteAI) | **No public self-serve free tier or trial**; limited free edge-cluster management available only under specific production support contracts | **$1B** valuation (Series D, July 2026) |
| [Platform9 Managed Kubernetes](https://platform9.com/) | Platform9 | **$99 / month** (Basic) or **~$160 / node / month** (scaled/enterprise) | **Free forever Community Edition** (Private Cloud Director Community Edition for single-region labs, edge, and dev/test with no time limit) | **$20M–$50M** est. annual revenue ($100M+ valuation) |
| [Civo Kubernetes](https://www.civo.com/) | Civo | **$0.00 / cluster / hour** (control plane) + worker nodes starting at **$5.43 / month** | **$250 free credit** valid for **1 month** upon sign-up (requires valid credit/debit card for verification) | **$9M–$12.6M** est. ARR |

---

## 🔓 Open-Source

Sorted by GitHub stars (descending):

- **[k3s](https://github.com/k3s-io/k3s)** [![GitHub Repo stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers) — Lightweight, CNCF-certified Kubernetes distribution built for IoT, edge computing, and resource-constrained environments.
- **[Minikube](https://github.com/kubernetes/minikube)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubernetes/minikube?style=social&color=white)](https://github.com/kubernetes/minikube/stargazers) — Official tool for running a local Kubernetes cluster for development and testing.
- **[Rancher](https://github.com/rancher/rancher)** [![GitHub Repo stars](https://img.shields.io/github/stars/rancher/rancher?style=social&color=white)](https://github.com/rancher/rancher/stargazers) — Complete container management platform for multi-cluster Kubernetes operations across any infrastructure.
- **[KubeSphere](https://github.com/kubesphere/kubesphere)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubesphere/kubesphere?style=social&color=white)](https://github.com/kubesphere/kubesphere/stargazers) — Distributed operating system for cloud-native application management with a rich multi-tenant web UI.
- **[Kind](https://github.com/kubernetes-sigs/kind)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubernetes-sigs/kind?style=social&color=white)](https://github.com/kubernetes-sigs/kind/stargazers) — Tool for running local Kubernetes clusters using Docker container "nodes", primarily for testing Kubernetes itself and CI.
- **[Talos Linux](https://github.com/siderolabs/talos)** [![GitHub Repo stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers) — Modern, immutable, API-driven Linux OS purpose-built for running Kubernetes securely.
- **[vCluster](https://github.com/loft-sh/vcluster)** [![GitHub Repo stars](https://img.shields.io/github/stars/loft-sh/vcluster?style=social&color=white)](https://github.com/loft-sh/vcluster/stargazers) — Virtual Kubernetes clusters that run inside namespaces of other Kubernetes clusters for multi-tenancy and isolation.
- **[MicroK8s](https://github.com/canonical/microk8s)** [![GitHub Repo stars](https://img.shields.io/github/stars/canonical/microk8s?style=social&color=white)](https://github.com/canonical/microk8s/stargazers) — Zero-ops, pure-upstream Kubernetes distribution by Canonical, ideal for workstations, edge, and CI/CD.
- **[k0s](https://github.com/k0sproject/k0s)** [![GitHub Repo stars](https://img.shields.io/github/stars/k0sproject/k0s?style=social&color=white)](https://github.com/k0sproject/k0s/stargazers) — Zero-friction, single-binary Kubernetes distribution by Mirantis.
- **[Cluster API (CAPI)](https://github.com/kubernetes-sigs/cluster-api)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social&color=white)](https://github.com/kubernetes-sigs/cluster-api/stargazers) — Kubernetes SIG sub-project providing declarative APIs and tooling to simplify provisioning, upgrading, and operating multiple Kubernetes clusters.
- **[Gardener](https://github.com/gardener/gardener)** [![GitHub Repo stars](https://img.shields.io/github/stars/gardener/gardener?style=social&color=white)](https://github.com/gardener/gardener/stargazers) — Homogeneous Kubernetes cluster management at scale across AWS, Azure, GCP, OpenStack, and bare metal.
- **[OKD](https://github.com/okd-project/okd)** [![GitHub Repo stars](https://img.shields.io/github/stars/okd-project/okd?style=social&color=white)](https://github.com/okd-project/okd/stargazers) — The community distribution of Kubernetes that powers Red Hat OpenShift.
- **[Kairos](https://github.com/kairos-io/kairos)** [![GitHub Repo stars](https://img.shields.io/github/stars/kairos-io/kairos?style=social&color=white)](https://github.com/kairos-io/kairos/stargazers) — Immutable, meta-Linux distribution for edge Kubernetes clusters built with cloud-native principles.
- **[Kubermatic Kubernetes Platform (KKP)](https://github.com/kubermatic/kubermatic)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubermatic/kubermatic?style=social&color=white)](https://github.com/kubermatic/kubermatic/stargazers) — Automated multi-cloud, hybrid, and edge Kubernetes cluster management platform.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Managed-Kubernetes&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Managed-Kubernetes&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome-Managed-Kubernetes**! 🙏 If you find this list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

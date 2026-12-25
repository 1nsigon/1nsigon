# Hi, I'm Eliezer

Cloud native / DevOps engineer working with Kubernetes, Linux and AWS. Based in Canton, MA.

## Golden Kubestronaut

Kubestronaut in September 2025, Golden Kubestronaut in December 2025: the full CNCF certification track.

- Kubernetes: CKA, CKAD, CKS, KCNA, KCSA, CNPA
- CNCF projects: Istio (ICA), Cilium (CCA), GitOps (CGOA), Argo (CAPA), Backstage (CBA), Kyverno (KCA), OpenTelemetry (OTCA), Prometheus (PCA)
- Linux, IaC and cloud: LFCS, Terraform Associate (004), AWS Solutions Architect Associate, AWS Developer Associate
- Java: Java Programming Certificate, Massasoit Community College

The CNCF, AWS and Terraform ones are on [Credly](https://www.credly.com/users/eliezer-weisman).

## What I'm building

[rke2-secure-gitops](https://github.com/1nsigon/rke2-secure-gitops): three RKE2 clusters on my Mac, with Argo CD
deploying everything from Git. CI tests, scans and signs the images, Kyverno only lets signed and pinned images in,
and there's a small Spring Boot app running on top with default-deny networking, HTTPS and monitoring.

Next up is the same idea on AWS with Terraform and EKS.

The older public repos here are Java and Spring Boot work from before I moved into cloud native.

## What I work with

- Languages: Java, Bash, Python (some), YAML, JSON, SQL
- Linux: Ubuntu/Debian, RHEL/CentOS, systemd, networking, troubleshooting, jq/yq
- Kubernetes: RKE2, kubeadm, etcd, Helm, Kustomize, CRDs and operators, Gateway API, RBAC, NetworkPolicies,
  StorageClasses/CSI, PodDisruptionBudgets, topology spread
- GitOps and CI/CD: Git, Argo CD, GitHub Actions, Dependabot
- Networking: TCP/IP, DNS, TLS/PKI, CIDRs and subnetting, L4/L7 load balancing, VXLAN, Cilium (eBPF,
  kube-proxy replacement, Hubble), Istio, Envoy, Nginx, HAProxy, CoreDNS
- Security: Kyverno, OPA/Gatekeeper, Falco (custom rules), cosign/Sigstore, Trivy, Sealed Secrets, cert-manager,
  Pod Security Standards, seccomp, AppArmor, CIS benchmarks and kube-bench
- Observability: Prometheus, Grafana, OpenTelemetry
- Infrastructure: Terraform, Docker, Podman
- AWS: EKS, ECS, ECR, EC2, VPC, IAM, KMS, Lambda, EventBridge, CloudWatch, GuardDuty
- Development: Spring Boot, Spring Cloud, Spring Security, OAuth2/JWT, microservices, Gradle
- Databases: PostgreSQL, MySQL, MongoDB, Redis, DynamoDB, Redshift

## Contact

[LinkedIn](https://www.linkedin.com/in/eliezer-weisman-bb0a63293) · [Credly](https://www.credly.com/users/eliezer-weisman)

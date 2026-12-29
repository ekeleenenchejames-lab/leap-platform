# leap-platform
Infrastructure and GitOps for the LEAP DevOps CI/CD project.
| Folder | What lives there |

|---|---|
| bootstrap/ | One-time scripts: Terraform state bucket, Ansible inventory |
| terraform/ | VPC, EKS, ECR, GitHub OIDC roles, LB Controller IAM, SonarQube EC2 |
| ansible/ | Installs SonarQube (Docker Compose + PostgreSQL) on the EC2 server |
| helm/naijamart-api/ | Helm chart for the app |
| argocd/ | Argo CD Helm values + the Application that deploys the chart |
| monitoring/ | kube-prometheus-stack values; Slack config example |
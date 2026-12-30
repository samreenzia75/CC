# Assignment 02: Deploy a Multi-Tier Web Stack with Terraform and Nginx

**Course:** Cloud Computing  
**Repository:** `samreenzia75/CC`  
**Submission Directory:** `Assignments/Assignment02`  
**Evidence Directory:** `Assignments/Assignment02/screenshots`  
**Target Region & AZ:** Asia Pacific (Singapore) — `ap-southeast-1`, subnet Availability Zone `ap-southeast-1a`  
**Guest Operating System:** Amazon Linux 2023 x86-64 (across all four EC2 instances)

---

## Executive Summary

This project implements a modular, reproducible **multi-tier AWS web stack** using **Terraform** (Infrastructure-as-Code) and **Nginx** (reverse proxy, TLS termination, load balancing, response caching, failover, custom error pages, rate limiting, and health checks). All networking primitives, security boundaries, compute instances, and bootstrap scripts are organized into clean root files, reusable modules, and shell scripts so that provisioning, verification, and teardown remain consistent and auditable.

---

## System Architecture & Traffic Flow

```text
                        [ Client / Operator ]
                         /                   \
        HTTPS (TCP 443) /                     \ HTTP (TCP 80 -> 301 Redirect)
                       v                       v
              +-----------------------------------------+
              |         Assignment VPC (Root)         |
              |  DNS Support & Hostnames Enabled        |
              |                                         |
              |  +-----------------------------------+  |
              |  | Internet Gateway (Networking Mod) |  |
              |  +-----------------------------------+  |
              |                    |                    |
              |  +-----------------------------------+  |
              |  | Public Subnet (ap-southeast-1a)   |  |
              |  | Default/Main Route Table          |  |
              |  | (0.0.0.0/0 -> IGW)                |  |
              |  |                                   |  |
              |  |  +-----------------------------+  |  |
              |  |  | nginx-proxy (EC2)           |  |  |
              |  |  | - TLS 1.2/1.3 (443)         |  |  |
              |  |  | - Proxy cache (/var/cache)  |  |  |
              |  |  | - /health & /backend-check  |  |  |
              |  |  | - Rate limit & custom pages |  |  |
              |  |  +--------------+--------------+  |  |
              |  |                 |                 |  |
              |  |    Private HTTP (TCP 80, SG-gated)|  |
              |  |     +-----------+-----------+     |  |
              |  |     |           |           |     |  |
              |  |     v           v           v     |  |
              |  |  [web-1]     [web-2]     [web-3]  |  |
              |  |  Primary    Primary     Backup  |  |
              |  +-----------------------------------+  |
              +-----------------------------------------+
```

Key design characteristics:
* **Single-AZ scope:** All four instances (`nginx-proxy`, `web-1`, `web-2`, `web-3`) live in one public subnet in `ap-southeast-1a` using the VPC's default/main route table.
* **Least-privilege security groups:** SSH (`TCP 22`) is restricted to the operator's `/32` egress IPv4 address; HTTP/HTTPS (`80`/`443`) are exposed on `nginx-proxy`; backend Apache instances only accept `TCP 80` from the Nginx security group ID.
* **Metadata hardening:** EC2 instances enforce **IMDSv2** (`http_tokens = "required"`), and User Data scripts retrieve instance metadata with session tokens before rendering identity pages or TLS certificates.
* **Resilience & caching:** Upstream routing balances across `web-1` and `web-2`, fails over to `web-3` (`backup`) when primaries are unavailable, caches `200` responses under `/var/cache/nginx`, and exposes `X-Cache-Status` (`MISS` / `HIT`).

---

## Repository Structure

```text
CC/
└── Assignments/
    └── Assignment02/
        ├── README.md
        ├── Assignment02_Solution.pdf
        ├── project/
        │   ├── README.md
        │   ├── .gitignore
        │   ├── .terraform.lock.hcl
        │   ├── locals.tf
        │   ├── main.tf
        │   ├── outputs.tf
        │   ├── terraform.tfvars.example
        │   ├── variables.tf
        │   ├── modules/
        │   │   ├── networking/
        │   │   │   ├── main.tf
        │   │   │   ├── outputs.tf
        │   │   │   └── variables.tf
        │   │   ├── security/
        │   │   │   ├── main.tf
        │   │   │   ├── outputs.tf
        │   │   │   └── variables.tf
        │   │   └── webserver/
        │   │       ├── main.tf
        │   │       ├── outputs.tf
        │   │       └── variables.tf
        │   └── scripts/
        │       ├── apache-setup.sh
        │       ├── nginx-setup.sh
        │       └── health-check.sh
        └── screenshots/
```

---

## Module, File & Script Reference

| Path | Responsibility | Key Details & Outputs |
| --- | --- | --- |
| `main.tf` | Root orchestration | Creates `aws_vpc.myapp_vpc` (DNS support & hostnames); wires `networking`, `security`, `nginx_server`, and `for_each` `backend_servers`. |
| `variables.tf` | Input contract & validation | Defines region, AZ, AMI, VPC/subnet CIDRs, `env_prefix`, instance type, public key path, and `backend_servers` (`web-1`, `web-2`, `web-3`) with CIDR checks. |
| `locals.tf` | Derived values & tags | Resolves operator IPv4 via `https://icanhazip.com` as `/32`, defines `common_tags`, and exposes `backend_servers`. |
| `outputs.tf` | Stack outputs | Exposes VPC, subnet, IGW, and route table IDs, Nginx IP/ID, backend metadata map, and upstream `configuration_guide`. |
| `terraform.tfvars.example` | Variable template | Non-secret sample values; copy locally to ignored `terraform.tfvars`. |
| `.terraform.lock.hcl` | Provider lockfile | Pins `hashicorp/aws` and `hashicorp/http` versions for reproducible runs. |
| `.gitignore` | Secret & state hygiene | Excludes `.terraform/`, `*.tfstate*`, `*.tfplan`, `*.tfvars*`, `*.pem`, `*.key`, and `outputs.json`. |
| `modules/networking/` | Network plumbing | Public subnet (`map_public_ip_on_launch = true`), Internet Gateway, and `aws_default_route_table` (`0.0.0.0/0` -> IGW); outputs IDs. |
| `modules/security/` | Firewall rules | Creates Nginx SG (SSH `/32`, HTTP 80, HTTPS 443) and Backend SG (SSH `/32`, HTTP 80 from Nginx SG ID); outputs both IDs. |
| `modules/webserver/` | Compute module | Creates per-instance EC2 key pair, IMDSv2-enforced EC2 instance, `templatefile` User Data; outputs ID, public IP, private IP. |
| `scripts/apache-setup.sh` | Backend bootstrap | Upgrades packages, installs `httpd`, sets hostname, queries IMDSv2 metadata, writes `/var/www/html/index.html`, enables service. |
| `scripts/nginx-setup.sh` | Proxy bootstrap | Installs `nginx` and `openssl`, generates self-signed SAN cert, configures cache, loopback upstreams, `/health`, `/backend-check`, headers, redirect. |
| `scripts/health-check.sh` | Automated verification | Checks endpoint reachability, backend status, and operational logging. |

---

## Prerequisites & Environment Setup

1. **Tools:** Git, SSH client (`~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub`), Terraform, and AWS CLI.
2. **Account & Region Verification:**
   ```bash
   aws sts get-caller-identity
   aws configure get region
   ```
   Confirm both CLI and provider target `ap-southeast-1`.
3. **Local Variables File:**
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   ```
   Edit `terraform.tfvars` locally with your chosen `env_prefix` and valid Singapore Amazon Linux 2023 x86-64 AMI ID. Do not commit `terraform.tfvars`.

---

## End-to-End Deployment, Configuration & Verification

### Phase 1: Initialize, Validate, Plan & Apply
```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=assignment02.tfplan
terraform apply assignment02.tfplan

terraform output
terraform output -json > outputs.json
```

Verify in the **Singapore (`ap-southeast-1`) AWS Console**:
* VPC matches `vpc_id` and has DNS support/hostnames enabled.
* Public subnet is in `ap-southeast-1a`, uses the main route table (`route_table_id`), and routes `0.0.0.0/0` to `igw_id`.
* Security groups and EC2 key pairs exist, and all four instances (`nginx-proxy`, `web-1`, `web-2`, `web-3`) are `running`.

### Phase 2: Configure Nginx Upstreams & Restart
```bash
assignment02_nginx_ip=$(terraform output -raw nginx_public_ip)
ssh -i ~/.ssh/id_ed25519 ec2-user@"$assignment02_nginx_ip"
```
In `/etc/nginx/nginx.conf`, replace the loopback placeholders inside `upstream backend_servers` with the private IPv4 addresses from `terraform output`:
```nginx
upstream backend_servers {
    zone backends 64k;
    server <web-1-private-ip>:80 max_fails=1 fail_timeout=5s;
    server <web-2-private-ip>:80 max_fails=1 fail_timeout=5s;
    server <web-3-private-ip>:80 backup max_fails=1 fail_timeout=5s;
}
```
Validate and reload:
```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl status nginx --no-pager
```

### Phase 3: Verify HTTPS, Load Balancing & Caching
From your client/Codespace:
```bash
assignment02_cert="$HOME/.ssh/assignment02-nginx.crt"
scp -i ~/.ssh/id_ed25519 "ec2-user@$assignment02_nginx_ip:/etc/ssl/certs/selfsigned.crt" "$assignment02_cert"

curl --cacert "$assignment02_cert" -fsS "https://$assignment02_nginx_ip/health"

for a02_request in $(seq 1 10); do
  curl --cacert "$assignment02_cert" -fsS "https://$assignment02_nginx_ip/backend-check" | grep 'Backend:'
done

assignment02_cache_url="https://$assignment02_nginx_ip/?cache-test=$(date +%s)"
curl --cacert "$assignment02_cert" -fsS -D - -o /dev/null "$assignment02_cache_url"
curl --cacert "$assignment02_cert" -fsS -D - -o /dev/null "$assignment02_cache_url"
```
Expected behavior:
* `/backend-check` alternates across `web-1` and `web-2` while primaries are healthy; `web-3` does not serve normal traffic.
* First cache request returns `X-Cache-Status: MISS`; second request to the same URL returns `X-Cache-Status: HIT`.

### Phase 4: Failover, Hardening & Health Monitoring
* **Failover test:** Stop/disable Apache on `web-1` and `web-2` and verify `/backend-check` fails over to `web-3` (`Backup`), then restore both primary services and inspect Nginx error/access logs.
* **TLS, headers & redirect:** Confirm self-signed SAN certificate details, security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `X-Cache-Status`), and `301` redirect from `http://<nginx-ip>/` to `https://`.
* **Task 6 controls:** Verify custom `404` and `502` error pages, rate-limiting configuration and burst/429 test output, and `scripts/health-check.sh` plus its log output.

---

## Evidence & Screenshot Inventory (61 Files)

Store all 61 PNG screenshots under `Assignments/Assignment02/screenshots/` using exact filenames (no secrets, keys, tokens, or state files):

* **Part 1 (9):** `assignment_part1_project_structure.png`, `assignment_part1_gitignore.png`, `assignment_part1_variables_tf.png`, `assignment_part1_terraform_tfvars.png`, `assignment_part1_networking_module_main.png`, `assignment_part1_networking_module_outputs.png`, `assignment_part1_security_module.png`, `assignment_part1_security_groups_console.png`, `assignment_part1_locals_tf.png`
* **Part 2 (4):** `assignment_part2_webserver_module_variables.png`, `assignment_part2_webserver_module_main.png`, `assignment_part2_webserver_module_outputs.png`, `assignment_part2_main_tf_modules.png`
* **Part 3 (4):** `assignment_part3_apache_script.png`, `assignment_part3_backend_webpage.png`, `assignment_part3_nginx_script.png`, `assignment_part3_nginx_default_page.png`
* **Part 4 (11):** `assignment_part4_ssh_keygen.png`, `assignment_part4_terraform_init.png`, `assignment_part4_terraform_validate.png`, `assignment_part4_terraform_plan.png`, `assignment_part4_terraform_apply.png`, `assignment_part4_terraform_output.png`, `assignment_part4_outputs_json.png`, `assignment_part4_aws_vpc.png`, `assignment_part4_aws_subnet.png`, `assignment_part4_aws_security_groups.png`, `assignment_part4_aws_instances.png`
* **Part 5 (22):** `assignment_part5_ssh_nginx.png`, `assignment_part5_nginx_conf_updated.png`, `assignment_part5_nginx_test.png`, `assignment_part5_nginx_restart.png`, `assignment_part5_ssl_warning.png`, `assignment_part5_web1_response.png`, `assignment_part5_web2_response.png`, `assignment_part5_load_balancing_demo.png`, `assignment_part5_cache_miss.png`, `assignment_part5_cache_hit.png`, `assignment_part5_cache_directory.png`, `assignment_part5_access_log_cache.png`, `assignment_part5_web1_stopped.png`, `assignment_part5_web2_stopped.png`, `assignment_part5_backup_activated.png`, `assignment_part5_nginx_error_log.png`, `assignment_part5_services_restored.png`, `assignment_part5_ssl_certificate.png`, `assignment_part5_security_headers.png`, `assignment_part5_http_redirect.png`, `assignment_part5_error_log_analysis.png`, `assignment_part5_access_log_analysis.png`
* **Task 6 (6):** `task6_custom_404.png`, `task6_custom_502.png`, `task6_rate_limit_config.png`, `task6_rate_limit_test.png`, `task6_health_check_script.png`, `task6_health_log.png`
* **Part 6 / Task 7 (5):** `assignment_part6_readme.png`, `assignment_part6_terraform_destroy_prompt.png`, `assignment_part6_terraform_destroy_complete.png`, `assignment_part6_aws_instances_destroyed.png`, `assignment_part6_empty_state.png`

---

## Teardown & Cleanup

After completing all tests and capturing evidence:
```bash
terraform destroy
```
Confirm in the AWS Console (`ap-southeast-1`) that all four EC2 instances are terminated and no lingering lab resources remain.

---

## Troubleshooting & Operational Notes

* **Git push authentication:** If HTTPS prompts for a password and fails, switch to SSH (`git@github.com:samreenzia75/CC.git`) or authenticate via GitHub CLI / Personal Access Token without resetting local edits.
* **Bootstrap inspection:** If `httpd` or `nginx` is not ready immediately after apply, inspect `/var/log/cloud-init-output.log` on the target instance.
* **Path accuracy:** Keep `Assignments/Assignment02/README.md` (submission overview) distinct from `Assignments/Assignment02/project/README.md` (implementation guide), and verify the directory name is `screenshots/`.

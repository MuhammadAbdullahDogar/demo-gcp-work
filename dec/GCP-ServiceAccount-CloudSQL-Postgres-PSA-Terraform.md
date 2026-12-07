# Terraform Best Practices: GCP Service Account → Cloud SQL for PostgreSQL over Private Service Access (PSA)

| | |
|---|---|
| **Status** | Draft |
| **Last updated** | 2026-12-07 |
| **Owner** | _<your name / team>_ |
| **Applies to** | GCP, Terraform ≥ 1.6, `hashicorp/google` provider 7.x |

---

## 1. Overview

This page describes the standard, secure way to let an application running on GCP connect to **Cloud SQL for PostgreSQL** using a **dedicated service account**, with **no public IP**, **no passwords**, and **no service account keys**, all managed with **Terraform**.

**What we build**

1. A VPC with a **Private Service Access (PSA)** range peered to Google's service producer network.
2. A **Cloud SQL Postgres** instance with **private IP only** and **IAM database authentication** turned on.
3. A **least-privilege service account** for the app, registered as an **IAM database user**.
4. The workload (GKE / Cloud Run / GCE) runs **as that service account** and connects via the **Cloud SQL Auth Proxy** or a **Cloud SQL language connector** using automatic IAM auth.

**Traffic flow**

```
App workload (runs as app-sa@PROJECT.iam.gserviceaccount.com)
   │  OAuth2 token (no password)
   ▼
Cloud SQL Auth Proxy / Connector  ──(TLS, private IP)──►  VPC
                                                          │  PSA peering (servicenetworking)
                                                          ▼
                                               Cloud SQL Postgres (private IP only)
```

**Why this design**

| Decision | Reason |
|---|---|
| PSA + private IP only | DB is not reachable from the internet; no authorized networks to manage. |
| IAM database auth | No DB passwords to store or rotate; access is granted and removed through IAM. |
| No service account keys | Keys leak and don't expire. Use attached SAs, Workload Identity, and Workload Identity Federation for CI. |
| Auth Proxy / connector | Handles TLS and token refresh for us; enforces IAM authorization. |

---

## 2. Terraform conventions

### 2.1 Repository layout

```
infra/
├── modules/
│   ├── network-psa/        # VPC, subnet, PSA range, service networking connection
│   ├── cloudsql-postgres/  # instance, databases, flags, backups
│   └── app-identity/       # service account, IAM roles, IAM DB user, Workload Identity
└── envs/
    ├── dev/
    │   ├── main.tf
    │   ├── backend.tf
    │   └── terraform.tfvars
    ├── staging/
    └── prod/
```

- **One state per environment** (dev / staging / prod). Never share state across environments.
- Modules are **versioned** (git tags) and pinned from env folders.
- Environment differences go in `tfvars`, not in copy-pasted code.

### 2.2 Versions and backend

```hcl
# envs/prod/backend.tf
terraform {
  required_version = ">= 1.6"

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 7.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }

  backend "gcs" {
    bucket = "acme-tfstate-prod"   # versioning ON, uniform bucket-level access ON
    prefix = "cloudsql/app"
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
}
```

**State bucket rules**

- Object **versioning enabled** so state can be rolled back.
- **Uniform bucket-level access**, no public access; only the Terraform deployer SA and a small break-glass group can read it.
- Optional: CMEK encryption.
- State can contain secrets (e.g. generated passwords). Treat the bucket as sensitive.

### 2.3 General rules

- Pin provider versions; commit `.terraform.lock.hcl`.
- Run `terraform fmt`, `terraform validate`, `tflint`, and a policy/security scanner (e.g. `checkov`, `trivy config`) in CI.
- **Plan in PR, apply from CI only**, using a deployer SA via **Workload Identity Federation** (no JSON keys in CI).
- Use `google_project_iam_member` (additive), **not** `google_project_iam_policy` / `_binding`, unless you deliberately own the whole policy.
- Use consistent naming: `<app>-<env>-<resource>`, e.g. `orders-prod-pg`.
- Add `labels` to all resources (`env`, `app`, `owner`, `cost-center`).
- Turn on `deletion_protection` for stateful resources.

---

## 3. Enable required APIs

```hcl
locals {
  services = [
    "compute.googleapis.com",
    "servicenetworking.googleapis.com",
    "sqladmin.googleapis.com",
    "iam.googleapis.com",
    "iamcredentials.googleapis.com",
    "secretmanager.googleapis.com",
  ]
}

resource "google_project_service" "apis" {
  for_each           = toset(local.services)
  project            = var.project_id
  service            = each.value
  disable_on_destroy = false
}
```

> `disable_on_destroy = false` stops a `terraform destroy` in one stack from disabling an API that other stacks use.

---

## 4. Networking: VPC + Private Service Access

```hcl
# modules/network-psa/main.tf

resource "google_compute_network" "vpc" {
  name                    = "${var.name}-vpc"
  project                 = var.project_id
  auto_create_subnetworks = false
  routing_mode            = "REGIONAL"
}

resource "google_compute_subnetwork" "app" {
  name                     = "${var.name}-app-subnet"
  project                  = var.project_id
  region                   = var.region
  network                  = google_compute_network.vpc.id
  ip_cidr_range            = var.app_subnet_cidr      # e.g. 10.10.0.0/20
  private_ip_google_access = true

  log_config {
    aggregation_interval = "INTERVAL_5_SEC"
    flow_sampling        = 0.5
    metadata             = "INCLUDE_ALL_METADATA"
  }
}

# Reserved range that Google uses for Cloud SQL (and other managed services)
resource "google_compute_global_address" "psa_range" {
  name          = "${var.name}-psa-range"
  project       = var.project_id
  purpose       = "VPC_PEERING"
  address_type  = "INTERNAL"
  address       = var.psa_range_start   # e.g. "10.100.0.0"
  prefix_length = var.psa_prefix_length # /16 recommended, /20 minimum-ish
  network       = google_compute_network.vpc.id
}

resource "google_service_networking_connection" "psa" {
  network                 = google_compute_network.vpc.id
  service                 = "servicenetworking.googleapis.com"
  reserved_peering_ranges = [google_compute_global_address.psa_range.name]

  # Deleting the peering often fails while Cloud SQL still holds IPs in it.
  # ABANDON lets Terraform remove it from state without breaking destroys.
  deletion_policy = "ABANDON"
}

output "network_id"         { value = google_compute_network.vpc.id }
output "psa_connection_id"  { value = google_service_networking_connection.psa.id }
```

**PSA best practices**

- **Size the range generously** (`/16` if you can). Every Cloud SQL instance, Memorystore, etc. in this VPC takes addresses from it, and running out is painful to fix.
- **Pick a fixed `address`** that is documented in your IPAM and does **not overlap** with on-prem, other VPCs, or peered networks.
- In a **Shared VPC**, create the PSA range and connection **once in the host project**, owned by the network team. Service projects only reference the network.
- PSA peering is **not transitive**: other peered VPCs can't reach Cloud SQL through it. Use Private Service Connect (PSC) if you need that (see section 9).
- If you need to export custom routes (e.g. for on-prem through VPN/Interconnect), configure `google_compute_network_peering_routes_config` on the `servicenetworking-googleapis-com` peering.

---

## 5. Cloud SQL Postgres instance (private IP + IAM auth)

```hcl
# modules/cloudsql-postgres/main.tf

resource "google_sql_database_instance" "pg" {
  name                = "${var.name}-pg"
  project             = var.project_id
  region              = var.region
  database_version    = "POSTGRES_16"
  deletion_protection = true   # Terraform-level guard

  settings {
    tier                        = var.tier              # e.g. "db-custom-2-7680"
    edition                     = "ENTERPRISE"          # or ENTERPRISE_PLUS
    availability_type           = var.env == "prod" ? "REGIONAL" : "ZONAL"
    disk_type                   = "PD_SSD"
    disk_autoresize             = true
    deletion_protection_enabled = true                  # API-level guard
    user_labels                 = var.labels

    ip_configuration {
      ipv4_enabled                                  = false   # NO public IP
      private_network                               = var.network_id
      ssl_mode                                      = "ENCRYPTED_ONLY"
      enable_private_path_for_google_cloud_services = true
    }

    database_flags {
      name  = "cloudsql.iam_authentication"
      value = "on"
    }
    database_flags {
      name  = "log_connections"
      value = "on"
    }
    database_flags {
      name  = "log_disconnections"
      value = "on"
    }

    backup_configuration {
      enabled                        = true
      point_in_time_recovery_enabled = true
      start_time                     = "20:00"   # UTC
      transaction_log_retention_days = 7
      backup_retention_settings {
        retained_backups = 14
      }
    }

    maintenance_window {
      day          = 7   # Sunday
      hour         = 21  # UTC
      update_track = "stable"
    }

    insights_config {
      query_insights_enabled  = true
      record_application_tags = true
      record_client_address   = true
    }
  }

  # The PSA peering must exist before a private-IP instance can be created
  depends_on = [var.psa_connection_id]
}

resource "google_sql_database" "app" {
  name     = var.db_name
  project  = var.project_id
  instance = google_sql_database_instance.pg.name
}

output "instance_name"            { value = google_sql_database_instance.pg.name }
output "instance_connection_name" { value = google_sql_database_instance.pg.connection_name }
output "private_ip"               { value = google_sql_database_instance.pg.private_ip_address }
```

> Because `depends_on` in a module cannot take a plain variable, either pass the connection ID into a resource attribute or put `depends_on = [module.network]` on the module call in the env folder (shown in section 7).

### 5.1 The built-in `postgres` admin user

IAM auth covers the app, but you still need an admin to run `GRANT`s and migrations.

- **Preferred:** grant a small DBA **Google group** `roles/cloudsql.instanceUser` and create it as a `CLOUD_IAM_GROUP` DB user. Humans log in with their Google identity.
- If you must set a password for `postgres`, generate it and keep it in **Secret Manager**, and remember it will be stored in Terraform state. Where your provider version supports write-only arguments (e.g. `password_wo`), use them so the value is not saved in state.

```hcl
resource "random_password" "pg_admin" {
  length  = 32
  special = true
}

resource "google_secret_manager_secret" "pg_admin" {
  secret_id = "${var.name}-pg-admin-password"
  project   = var.project_id
  replication {
    auto {}
  }
}

resource "google_secret_manager_secret_version" "pg_admin" {
  secret      = google_secret_manager_secret.pg_admin.id
  secret_data = random_password.pg_admin.result
}

resource "google_sql_user" "postgres" {
  name     = "postgres"
  project  = var.project_id
  instance = google_sql_database_instance.pg.name
  password = random_password.pg_admin.result
}
```

---

## 6. Service account, IAM roles, and IAM database user

```hcl
# modules/app-identity/main.tf

resource "google_service_account" "app" {
  account_id   = "${var.name}-app"          # max 30 chars
  project      = var.project_id
  display_name = "${var.name} application runtime"
  description  = "Runtime identity for ${var.name}; connects to Cloud SQL via IAM auth"
}

# Allows connecting through the Auth Proxy / connectors
resource "google_project_iam_member" "sql_client" {
  project = var.project_id
  role    = "roles/cloudsql.client"
  member  = "serviceAccount:${google_service_account.app.email}"
}

# Allows logging in to the database with IAM auth
resource "google_project_iam_member" "sql_instance_user" {
  project = var.project_id
  role    = "roles/cloudsql.instanceUser"
  member  = "serviceAccount:${google_service_account.app.email}"
}

# Register the SA as a database user.
# Postgres username = SA email WITHOUT ".gserviceaccount.com"
resource "google_sql_user" "app_iam" {
  name     = trimsuffix(google_service_account.app.email, ".gserviceaccount.com")
  project  = var.project_id
  instance = var.instance_name
  type     = "CLOUD_IAM_SERVICE_ACCOUNT"
}

output "app_sa_email" { value = google_service_account.app.email }
output "db_username"  { value = google_sql_user.app_iam.name }
```

**Optional: restrict the role to one instance with an IAM condition**

```hcl
resource "google_project_iam_member" "sql_client_scoped" {
  project = var.project_id
  role    = "roles/cloudsql.client"
  member  = "serviceAccount:${google_service_account.app.email}"

  condition {
    title      = "only-${var.instance_name}"
    expression = "resource.name == 'projects/${var.project_id}/instances/${var.instance_name}' && resource.service == 'sqladmin.googleapis.com'"
  }
}
```

### 6.1 Let the workload run as the service account

**GKE (Workload Identity)**

```hcl
resource "google_service_account_iam_member" "wi_binding" {
  service_account_id = google_service_account.app.name
  role               = "roles/iam.workloadIdentityUser"
  member             = "serviceAccount:${var.project_id}.svc.id.goog[${var.k8s_namespace}/${var.k8s_service_account}]"
}
```

Kubernetes side:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders-app
  namespace: orders
  annotations:
    iam.gke.io/gcp-service-account: orders-prod-app@PROJECT_ID.iam.gserviceaccount.com
```

**Cloud Run**: set `service_account = google_service_account.app.email` in the `template` block and give it a route into the VPC (**Direct VPC egress**, or a Serverless VPC Access connector), otherwise it can't reach the private IP.

**GCE**: attach the SA to the instance (`service_account { email = ..., scopes = ["cloud-platform"] }`).

**CI/CD**: use **Workload Identity Federation** (e.g. GitHub OIDC) to impersonate a deployer SA. Do not create SA keys.

---

## 7. Wiring it together (env folder)

```hcl
# envs/prod/main.tf

module "network" {
  source            = "git::https://github.com/acme/infra-modules.git//network-psa?ref=v1.4.0"
  project_id        = var.project_id
  region            = var.region
  name              = "orders-prod"
  app_subnet_cidr   = "10.10.0.0/20"
  psa_range_start   = "10.100.0.0"
  psa_prefix_length = 16
}

module "postgres" {
  source            = "git::https://github.com/acme/infra-modules.git//cloudsql-postgres?ref=v2.1.0"
  project_id        = var.project_id
  region            = var.region
  env               = "prod"
  name              = "orders-prod"
  tier              = "db-custom-2-7680"
  db_name           = "orders"
  network_id        = module.network.network_id
  psa_connection_id = module.network.psa_connection_id
  labels            = local.labels

  depends_on = [module.network]
}

module "app_identity" {
  source              = "git::https://github.com/acme/infra-modules.git//app-identity?ref=v1.2.0"
  project_id          = var.project_id
  name                = "orders-prod"
  instance_name       = module.postgres.instance_name
  k8s_namespace       = "orders"
  k8s_service_account = "orders-app"
}

output "instance_connection_name" { value = module.postgres.instance_connection_name }
output "db_username"              { value = module.app_identity.db_username }
```

---

## 8. Database privileges (GRANTs)

A new IAM database user can **log in but owns nothing and has no table privileges**. Grant them explicitly, as the admin:

```sql
-- run as postgres / DBA group in database "orders"
GRANT CONNECT ON DATABASE orders TO "orders-prod-app@PROJECT_ID.iam";
GRANT USAGE ON SCHEMA public TO "orders-prod-app@PROJECT_ID.iam";
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO "orders-prod-app@PROJECT_ID.iam";
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO "orders-prod-app@PROJECT_ID.iam";

-- cover tables created later by the migration role
ALTER DEFAULT PRIVILEGES FOR ROLE migrator IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO "orders-prod-app@PROJECT_ID.iam";
```

**Recommended pattern**

- Create a **group role** (e.g. `app_rw`) and grant privileges to it; grant the role to IAM users. Adding a new service later is one `GRANT app_rw TO ...`.
- Use a **separate migration identity** (`migrator`) that owns the schema; the runtime SA only gets DML.
- Manage grants with your **migration tool** (Flyway, Liquibase, Alembic, Prisma Migrate, etc.) or with the `cyrilgdn/postgresql` Terraform provider. Note the Terraform provider needs network access to the private IP (run it from a runner inside the VPC or through the Auth Proxy).

---

## 9. Connecting from the application

### 9.1 Cloud SQL Auth Proxy (sidecar)

```yaml
- name: cloud-sql-proxy
  image: gcr.io/cloud-sql-connectors/cloud-sql-proxy:2   # pin to a specific 2.x tag
  args:
    - "--auto-iam-authn"
    - "--private-ip"
    - "--structured-logs"
    - "--port=5432"
    - "PROJECT_ID:REGION:orders-prod-pg"
  securityContext:
    runAsNonRoot: true
  resources:
    requests: { cpu: "100m", memory: "128Mi" }
```

App connection string (no password):

```
host=127.0.0.1 port=5432 dbname=orders user=orders-prod-app@PROJECT_ID.iam sslmode=disable
```

> `sslmode=disable` is correct here only because the proxy itself encrypts the hop to Cloud SQL; the app-to-proxy hop is localhost.

### 9.2 Cloud SQL language connectors (no sidecar)

Python example:

```python
from google.cloud.sql.connector import Connector, IPTypes
import sqlalchemy

connector = Connector()

def getconn():
    return connector.connect(
        "PROJECT_ID:REGION:orders-prod-pg",
        "pg8000",
        user="orders-prod-app@PROJECT_ID.iam",
        db="orders",
        enable_iam_auth=True,
        ip_type=IPTypes.PRIVATE,
    )

engine = sqlalchemy.create_engine("postgresql+pg8000://", creator=getconn)
```

Connectors also exist for Java, Go, and Node.js with the same options (IAM auth on, private IP).

### 9.3 PSA vs Private Service Connect (PSC)

| | PSA (this guide) | PSC |
|---|---|---|
| Setup | Reserved range + VPC peering | Endpoint (forwarding rule) in your VPC |
| Reach from other VPCs / projects | Not transitive | Each consumer VPC gets its own endpoint |
| IP planning | Needs a large reserved range | One IP per endpoint |
| Good for | Single VPC / Shared VPC | Multi-VPC, multi-tenant, strict isolation |

---

## 10. Security and operations checklist

**Identity and access**

- [ ] One SA **per application per environment** (no shared "app" SA).
- [ ] Only `roles/cloudsql.client` + `roles/cloudsql.instanceUser` on the runtime SA. No `roles/editor`, no `roles/cloudsql.admin`.
- [ ] Org policy `iam.disableServiceAccountKeyCreation` enforced; **no SA keys**.
- [ ] Humans use a Google group as `CLOUD_IAM_GROUP` DB user, not shared passwords.
- [ ] Terraform deployer SA is separate from runtime SAs and used only from CI via WIF.

**Network**

- [ ] `ipv4_enabled = false` (no public IP); org policy `sql.restrictPublicIp` enforced.
- [ ] `ssl_mode = "ENCRYPTED_ONLY"` (or `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` if all clients use proxy/connectors).
- [ ] PSA range documented in IPAM, non-overlapping, sized for growth.
- [ ] Firewall egress rules allow only what the app needs.

**Data protection**

- [ ] Automated backups + PITR enabled; restore tested at least once a quarter.
- [ ] `deletion_protection` (Terraform) **and** `deletion_protection_enabled` (API) set.
- [ ] `REGIONAL` availability for prod.
- [ ] CMEK (`encryption_key_name`) if required by compliance.

**Observability**

- [ ] Cloud Audit Logs **Data Access** logs enabled for Cloud SQL.
- [ ] `log_connections` / `log_disconnections` on; Query Insights on.
- [ ] Alerts on CPU, memory, disk, connections, replication lag.

**Terraform hygiene**

- [ ] Remote GCS state with versioning; restricted access.
- [ ] Provider and module versions pinned; lock file committed.
- [ ] `fmt` / `validate` / `tflint` / security scan in CI; plan reviewed in PR.
- [ ] No secrets in `tfvars` or git; secrets in Secret Manager.

**Don't**

- ❌ Use `authorized_networks` with `0.0.0.0/0`.
- ❌ Put DB passwords in env vars, ConfigMaps, or code.
- ❌ Download SA JSON keys "just for testing".
- ❌ Use `google_project_iam_policy` in an app stack (it overwrites the whole project policy).
- ❌ Give the runtime SA ownership of the schema.

---

## 11. Rollout steps

1. **Network team**: create/confirm VPC, PSA range, and service networking connection (`module.network`).
2. `terraform plan` → review → `terraform apply` for `module.postgres` (instance creation takes ~10–15 min).
3. Apply `module.app_identity` (SA, IAM roles, IAM DB user, Workload Identity binding).
4. DBA runs the **GRANT** script / migration (section 8).
5. Deploy the app with the Auth Proxy sidecar or connector, running as the SA.
6. Verify (below), then remove any temporary access.

### 11.1 Verification

```bash
# Instance has private IP only and IAM auth flag on
gcloud sql instances describe orders-prod-pg \
  --format="yaml(ipAddresses,settings.ipConfiguration,settings.databaseFlags)"

# IAM DB user exists
gcloud sql users list --instance=orders-prod-pg

# SA has the right roles
gcloud projects get-iam-policy PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:orders-prod-app@PROJECT_ID.iam.gserviceaccount.com" \
  --format="table(bindings.role)"

# From inside the VPC (e.g. a debug pod running as the KSA)
psql "host=127.0.0.1 dbname=orders user=orders-prod-app@PROJECT_ID.iam" -c "select current_user;"
```

---

## 12. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Failed to create subnetwork. Couldn't find free blocks in allocated IP ranges` | PSA range is full or too small | Add another `google_compute_global_address` and append it to `reserved_peering_ranges` |
| Instance create fails: network not peered | Instance created before the PSA connection | Add `depends_on` on the PSA connection / network module |
| `FATAL: Cloud SQL IAM user authentication failed` | Missing `roles/cloudsql.instanceUser`, flag off, or wrong username | Check role, `cloudsql.iam_authentication=on`, username = email minus `.gserviceaccount.com` |
| `permission denied for table ...` | IAM user logged in but has no GRANTs | Run section 8 grants |
| Connection timeout from Cloud Run | No VPC egress configured | Enable Direct VPC egress or a Serverless VPC connector |
| `403 ... cloudsql.instances.connect` | Missing `roles/cloudsql.client` (or IAM condition doesn't match) | Grant the role / fix the condition expression |
| `terraform destroy` hangs on `google_service_networking_connection` | Producer still holds IPs | Use `deletion_policy = "ABANDON"`; delete the instance first |
| Workload uses default compute SA | KSA annotation / WI binding missing | Check `iam.gke.io/gcp-service-account` annotation and `roles/iam.workloadIdentityUser` binding |

---

## 13. References

- Cloud SQL for PostgreSQL – Configure private IP / Private Service Access
- Cloud SQL – IAM database authentication
- Cloud SQL Auth Proxy and Cloud SQL language connectors
- Terraform `hashicorp/google` provider docs: `google_sql_database_instance`, `google_sql_user`, `google_service_networking_connection`, `google_compute_global_address`
- GKE Workload Identity; Workload Identity Federation for CI/CD

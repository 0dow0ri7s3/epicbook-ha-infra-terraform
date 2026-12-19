# EpicBook: From Single-Server Risk to a Repeatable, Multi-AZ AWS Environment

**Case study — Odoworitse Afari, AWS & DevOps Engineer**
Terraform · AWS (VPC, EC2, ALB, Auto Scaling, RDS, IAM, S3) · GitHub Actions (OIDC) · Node.js/PM2
Repository: github.com/0dow0ri7s3/epicbook-ha-infra-terraform

---

## The problem

Most small teams start the same way: the web server, the application, and the database all on one EC2 instance with a public IP. It works — until it doesn't:

- One instance dies and the whole application is down
- The database is exposed to the internet
- Scaling means resizing the instance and taking downtime
- Rebuilding means repeating console clicks and hoping you remember every step

EpicBook was built to solve exactly those four problems — the same failure pattern I see in startups and agency client projects that have outgrown their first server.

## What I built

A three-tier AWS environment across two Availability Zones, provisioned entirely as code with Terraform:

```
Internet → Application Load Balancer (public subnets)
         → Auto Scaling Group, EC2 + Node.js (private app subnets, no public IPs)
         → RDS MySQL (private database subnets, unreachable from the internet)
```

- **Layered network isolation.** Only the load balancer is public. App servers are reachable only through the ALB; the database is reachable only from the app tier.
- **Reusable Terraform modules** (network, security groups, compute, RDS) split from environment configuration — so a staging or production environment is a new directory with different values, not a copy-paste of the stack.
- **Remote state in S3 with locking**, so state isn't trapped on one laptop and concurrent applies can't corrupt it.

## Decisions that matter

**Security groups reference each other, not IP ranges.** The app tier accepts traffic only from the ALB's security group; RDS accepts MySQL traffic only from the app tier's security group. Nothing between tiers is allowed by CIDR — so the database can't be reached directly even from inside the same VPC, and the rules stay correct when the Auto Scaling Group replaces instances and their IPs change.

**GitHub Actions authenticates with OIDC, not access keys.** The pipeline assumes a scoped IAM role with a short-lived token. There is no permanent credential sitting in repository secrets waiting to leak or needing manual rotation.

**Access policy readable in one place.** Security groups live in their own module, so "what can reach the database?" is answered in one file instead of being scattered across resources.

## The debugging story

After deployment, the application couldn't read from the database. The error said "database connection" — so the first hypothesis was the security groups. I reviewed the chain (ALB → app → database, port 3306): correct. Then, instead of continuing to edit infrastructure, I connected to the database manually from the EC2 instance. **It connected** — proving the network path, security groups, routing, and credentials were all fine, and eliminating the entire infrastructure layer in a single test.

The fault was in the application, in two layers: the setup docs named the database `epicbook`, but the actual SQL dump created `bookstore`; and the app's config file had connection values hardcoded, ignoring the `.env` file the docs said it would read. I recreated the database with the correct name and rewired the config to read credentials from the environment.

That is how I work on client systems too: test the layer the error points at, cut the search space in half, verify documentation against reality, and write down what was actually wrong.

## What this proves for your team

- Your AWS environment can be **rebuilt repeatably** from code — no console click-ops, no "only one person knows how it's set up"
- Your database and app servers can be **invisible to the internet** by design, not by luck
- Your CI/CD can deploy to AWS **without long-lived access keys** in your repository
- When something breaks, you get a **root cause**, not a guess — and documentation so it doesn't break the same way twice

## Honest scope

EpicBook began as a structured DevOps programme project; the Terraform module structure, security-group design, OIDC configuration, and troubleshooting are my own work, extended independently. It is a demonstration environment, not a client's production system — and I'd rather tell you that than dress it up. Known next steps I'd take it through for production: HTTPS via ACM, credentials in Secrets Manager, pinned provider versions, staging/production environments, and a `terraform plan` step on pull requests.

## Work with me

I help startups, agencies, and small engineering teams replace manual AWS deployments with reliable CI/CD — GitHub Actions pipelines that build, test, and deploy on every push, with health checks and a rollback path. Fixed scope, about a week, documented handover.

Still deploying by hand, or something in your AWS setup is failing? Send me your stack or the error — I'll tell you straight whether I can help.

**Odoworitse Afari** · LinkedIn: linkedin.com/in/odoworitse-afari · GitHub: github.com/0dow0ri7s3
Remote — full working-hours overlap with the UK/EU, comfortable overlap with US East Coast mornings.

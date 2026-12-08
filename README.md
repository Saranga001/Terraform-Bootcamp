# Terraform Learning Bootcamp

Hands-on, project-based Terraform learning on AWS: from the first S3 bucket to a production-style capstone.

## Index

| #   | Topic           | Folder                                       | What I practice                    | Status |
| --- | --------------- | -------------------------------------------- | ---------------------------------- | ------ |
| 01  | Basics          | [01-basics](./01-basics)                     | First S3 bucket, core workflow     | ⬜     |
| 02  | Providers       | [02-providers](./02-providers)               | Provider config, versions, aliases | ⬜     |
| 03  | Resources       | [03-resources](./03-resources)               | Resource blocks, dependencies      | ⬜     |
| 04  | Variables       | [04-variables](./04-variables)               | Inputs, validation, tfvars         | ⬜     |
| 05  | Outputs         | [05-outputs](./05-outputs)                   | Exposing values                    | ⬜     |
| 06  | Locals          | [06-locals](./06-locals)                     | Internal computed values           | ⬜     |
| 07  | Functions       | [07-functions](./07-functions)               | Built-in functions practice        | ⬜     |
| 08  | State           | [08-state](./08-state)                       | Local state experiments            | ⬜     |
| 09  | Backend         | [09-backend](./09-backend)                   | S3 backend + locking               | ⬜     |
| 10  | Data Sources    | [10-data-sources](./10-data-sources)         | Read existing AWS info             | ⬜     |
| 11  | Modules         | [11-modules](./11-modules)                   | VPC, EC2, ALB modules              | ⬜     |
| 12  | Workspaces      | [12-workspaces](./12-workspaces)             | Workspace experiments              | ⬜     |
| 13  | AWS Networking  | [13-aws-networking](./13-aws-networking)     | VPC project                        | ⬜     |
| 14  | EC2             | [14-ec2](./14-ec2)                           | Compute                            | ⬜     |
| 15  | ALB             | [15-alb](./15-alb)                           | Load balancer + ASG                | ⬜     |
| 16  | Security Groups | [16-security-groups](./16-security-groups)   | Firewall rules                     | ⬜     |
| 17  | RDS             | [17-rds](./17-rds)                           | Database tier                      | ⬜     |
| 18  | ECS             | [18-ecs](./18-ecs)                           | Fargate                            | ⬜     |
| 19  | Monitoring      | [19-monitoring](./19-monitoring)             | CloudWatch                         | ⬜     |
| 20  | Capstone        | [20-capstone-project](./20-capstone-project) | Final production setup             | ⬜     |

## Learning Path

```text
Foundations (01-07)  →  State & Reuse (08-12)  →  AWS Infrastructure (13-19)  →  Capstone (20)
```

| Phase              | Folders | Focus                                                                   |
| ------------------ | ------- | ----------------------------------------------------------------------- |
| Foundations        | 01-07   | HCL syntax, providers, resources, variables, outputs, locals, functions |
| State & Reuse      | 08-12   | State, S3 backend, data sources, modules, workspaces                    |
| AWS Infrastructure | 13-19   | VPC, EC2, ALB + ASG, security groups, RDS, ECS Fargate, CloudWatch      |
| Capstone           | 20      | End-to-end production-style setup                                       |

## Repo Structure

```text
terraform-learning-bootcamp/
├── 01-basics/            # first S3 bucket, workflow
├── 02-providers/         # provider config, versions, aliases
├── 03-resources/         # resource blocks, dependencies
├── 04-variables/         # inputs, validation, tfvars
├── 05-outputs/           # exposing values
├── 06-locals/            # internal computed values
├── 07-functions/         # built-in functions practice
├── 08-state/             # local state experiments
├── 09-backend/           # S3 backend + locking
├── 10-data-sources/      # read existing AWS info
├── 11-modules/           # vpc, ec2, alb modules
├── 12-workspaces/        # workspace experiments
├── 13-aws-networking/    # VPC project
├── 14-ec2/               # compute
├── 15-alb/               # load balancer + ASG
├── 16-security-groups/   # firewall rules
├── 17-rds/               # database tier
├── 18-ecs/               # Fargate
├── 19-monitoring/        # CloudWatch
├── 20-capstone-project/  # final production setup
├── .gitignore
└── README.md
```

## Prerequisites

- Terraform CLI installed (`terraform -version`)
- AWS CLI configured (`aws sts get-caller-identity`)
- IAM user with least-privilege permissions
- VS Code + HashiCorp Terraform extension

## Core Workflow

```bash
terraform init       # download providers
terraform fmt        # format code
terraform validate   # check syntax
terraform plan       # preview changes
terraform apply      # create resources
terraform destroy    # clean up (avoid AWS bills!)
```

## Security Rules

- Never commit `*.tfstate`, `*.tfvars`, or access keys
- Use least-privilege IAM policies
- Use remote state with encryption and locking
- Always run `terraform destroy` after practice (especially RDS, ALB, NAT Gateway: they cost money)

## Progress Log

- [ ] 01-basics
- [ ] 02-providers
- [ ] 03-resources
- [ ] 04-variables
- [ ] 05-outputs
- [ ] 06-locals
- [ ] 07-functions
- [ ] 08-state
- [ ] 09-backend
- [ ] 10-data-sources
- [ ] 11-modules
- [ ] 12-workspaces
- [ ] 13-aws-networking
- [ ] 14-ec2
- [ ] 15-alb
- [ ] 16-security-groups
- [ ] 17-rds
- [ ] 18-ecs
- [ ] 19-monitoring
- [ ] 20-capstone-project

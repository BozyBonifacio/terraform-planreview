# Terraform Plan Review & Approval Gate

A safe, GitHub-ready Terraform demo that showcases a **plan → review → manual
approval → apply** workflow. It reviews the Terraform plan changes and requires
a human approval before `terraform apply` runs.

It creates **no cloud resources** and needs **no cloud credentials** — it uses
only the `random` and `local` providers — so the full pipeline, including
`apply`, is safe to run for portfolio demos and interviews.

> Adapted from [terraform-infracost](https://github.com/BozyBonifacio/terraform-infracost),
> with the cost-estimation focus replaced by a plan-review and approval gate.

## What this demonstrates

- Reviewing the Terraform **plan** before anything is applied
- A **saved plan** as the contract between review and apply (apply runs the exact
  reviewed plan — no drift)
- A **manual approval stage** before `apply`, enforced by GitHub Environment
  required reviewers
- Plan output posted to the pull request for reviewers
- Environment separation for `dev` and `prod`
- Reusable module design, variable validation, and outputs
- `terraform fmt`, `init`, `validate`, and `plan` in CI

## Repository structure

```text
.
├── .github/workflows/
│   ├── terraform-ci.yml            # PR: fmt + validate + plan, posts plan for review
│   └── terraform-plan-apply.yml    # plan → approval gate → apply (saved plan)
├── environments/
│   ├── dev/
│   └── prod/
├── modules/
│   └── deployment-metadata/
├── docs/
│   └── PROCESS.md
├── scripts/
│   └── validate-local.sh
├── .gitignore
└── README.md
```

## How the approval gate works

`terraform-plan-apply.yml` has three stages:

1. **plan** — runs `terraform plan -out=tfplan`, renders the plan to the job
   summary for review, and uploads the saved plan as an artifact.
2. **approval** — the `apply` job targets a GitHub **Environment** (`dev`/`prod`).
   When that environment has **Required reviewers** configured, GitHub pauses the
   job and requests approval. Nothing applies until a reviewer approves.
3. **apply** — downloads the saved plan and runs `terraform apply tfplan`, so the
   applied changes are exactly what was reviewed.

### One-time setup (enables the gate)

1. **Settings → Environments → New environment** → name it `dev` (repeat for `prod`).
2. Enable **Required reviewers** and add yourself or your team. Save.

Then go to **Actions → Terraform Plan, Review and Apply → Run workflow**, pick an
environment, and the run will stop at the apply step until you approve it. Full
walkthrough in [docs/PROCESS.md](docs/PROCESS.md).

> If no required reviewers are configured, the environment imposes no gate and
> apply runs immediately. Configuring reviewers is what makes it an approval flow.

## Quick start (local)

Install Terraform, then:

```bash
cd environments/dev
terraform init -backend=false
terraform fmt -check -recursive ../..
terraform validate
terraform plan -var-file="terraform.tfvars" -out=tfplan
terraform show tfplan      # review
terraform apply tfplan     # apply exactly what you reviewed
```

Or validate and plan both environments at once:

```bash
bash scripts/validate-local.sh
```

## Try the review flow

1. Open a pull request that changes a value — e.g. set `replicas = 2` in
   [environments/dev/terraform.tfvars](environments/dev/terraform.tfvars).
2. `terraform-ci.yml` runs `fmt`/`validate`/`plan` and posts the plan as a PR
   comment so you can review the change.
3. Merge, then run the **Terraform Plan, Review and Apply** workflow and approve
   the apply when prompted.

## No real cloud cost

This project never provisions real infrastructure. It uses `random_id` to
simulate a generated deployment ID and `local_file` to write deployment metadata.
Safe for public demos and interviews.

## Talking points for interviews

- I never apply un-reviewed Terraform; the plan is reviewed first.
- I apply a **saved plan** so what ships equals what was approved.
- I gate apply behind a manual approval using GitHub Environments.
- I separate environments and keep environment values in tfvars.
- I run fmt/validate/plan as required PR checks.
- I keep secrets out of Terraform code.

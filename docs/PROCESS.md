# Terraform Plan Review and Approval Process

This document explains the gated workflow this repository demonstrates: every
change is **planned**, the plan is **reviewed**, an approver gives a **manual
approval**, and only then is the reviewed plan **applied**.

## The pipeline

```
 open PR ──► terraform-ci.yml ──► plan posted on PR for review ──► merge
                                                                     │
 workflow_dispatch ──► terraform-plan-apply.yml                      │
        │                                                            │
        ├─ 1. plan      generate + upload a saved plan, render summary
        │
        ├─ 2. approval  GitHub Environment "Required reviewers" pauses here
        │               (reviewer reads the plan, then Approve / Reject)
        │
        └─ 3. apply     terraform apply <saved plan>  (exactly what was approved)
```

## 1. Format

```bash
terraform fmt -recursive
```

## 2. Initialize

```bash
terraform init -backend=false
```

## 3. Validate

```bash
terraform validate
```

## 4. Plan (the change to review)

```bash
terraform plan -var-file="terraform.tfvars" -out=tfplan
terraform show -no-color tfplan   # human-readable rendering used for review
```

The plan is saved to a file (`-out=tfplan`). Saving it is what makes review
meaningful: the apply step consumes this exact file, so a reviewer approves
precisely what will run — no drift between "what I reviewed" and "what applied".

## 5. Review

- On a pull request, `terraform-ci.yml` posts the plan output as a PR comment
  and to the Actions job summary. Reviewers read the proposed changes there.
- In the apply pipeline, the `plan` job renders the same plan to the job summary
  so the approver can read it before approving.

## 6. Approval (the gate before apply)

The approval stage is enforced by a **GitHub Environment protection rule**, not
by custom code. The `apply` job declares `environment: dev` (or `prod`); if that
environment has **Required reviewers** configured, GitHub holds the job in a
`Waiting` state and requests approval.

One-time setup, per environment:

1. Repo **Settings → Environments → New environment**.
2. Name it `dev` (repeat for `prod`).
3. Enable **Required reviewers** and add yourself or your team.
4. (Optional) Add a **Wait timer** or restrict deployment branches to `main`.
5. Save.

Now running **Actions → Terraform Plan, Review and Apply → Run workflow** will:

1. Run `plan` and upload the saved plan.
2. Stop at `apply` with a "Review pending" prompt.
3. Apply only after a reviewer clicks **Approve**.

> Without required reviewers configured, the environment simply imposes no gate
> and the apply runs immediately — so configuring reviewers is what turns this
> into an approval workflow.

## 7. Apply (the reviewed plan)

```bash
terraform apply tfplan
```

Applying the saved plan file (rather than re-planning) guarantees the applied
changes match what was reviewed and approved.

## Safety note

This is a demo. It uses only the `random` and `local` providers, so it creates
no cloud resources and incurs no cost — it is safe to run `apply` end to end
while showcasing the review-and-approval gate.

## Secret management guidance

Do not commit secrets to Terraform code or tfvars files. For real projects use
GitHub Actions secrets, a cloud secret manager, Terraform Cloud / backend
variables, or Vault.

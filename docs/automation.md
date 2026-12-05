# Automation and Rollback — Lab 7

## CI vs CD
- **Continuous Integration (CI):** Every push to main runs the GitHub Actions workflow. It checks out the code, validates Terraform, builds the Docker image and tests it with curl. If any step fails, the run shows a red cross and the bad code is not merged.
- **Continuous Deployment (CD):** After CI passes, the tested image can be deployed automatically to the server. In this lab we do not deploy to a live cloud server, because our AWS credits are finished. The pipeline stops after the build and test steps.

## Infrastructure resources (Terraform)
- `docker_image.nginx` — nginx:latest image.
- `docker_container.lab7_nginx` — container named lab7-nginx, port 8090 on the host mapped to port 80 in the container.
- `terraform plan` showed "Plan: 2 to add, 0 to change, 0 to destroy" before apply. `terraform apply` created both resources. `terraform destroy` removed them cleanly.

## Terraform state
- Terraform keeps the state in `terraform.tfstate`. This file tells Terraform what already exists.
- State files may contain sensitive data, so they must never be committed to Git. I added `*.tfstate` and `.terraform/` to `.gitignore`.

## Pipeline stages
1. Checkout code (actions/checkout@v4)
2. Setup Terraform (hashicorp/setup-terraform@v3, version 1.9.8)
3. Validate Terraform (fmt, init, validate)
4. Build Docker image (docker build -t lab7-web ./docker)
5. Test Docker image (run container, curl http://localhost:8080/, stop and remove container)

## Rollback
If a release fails after deployment:
1. Find the last good commit with `git log --oneline`.
2. Roll back the code with `git revert <bad-commit>` and push it, or redeploy the previous image tag, for example `docker run -d -p 8090:80 lab7-web:previous`.
3. Re-run the CI workflow to confirm the old version passes, then check the site again.

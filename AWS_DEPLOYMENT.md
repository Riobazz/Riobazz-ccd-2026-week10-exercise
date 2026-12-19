# Week 10 Terraform AWS EC2 Provisioning Evidence

Fill out every field below after running `terraform apply`, verifying the Nginx webpage at `website_url`, and running `terraform destroy`.

- **Student Name:** Riwaz Bajracharya
- **Student ID:** Riobazz (AWS Academy user5667510)
- **AWS Region:** `us-east-1`
- **Terraform Output `instance_id`:** `i-0de3f3671098ba091`
- **Terraform Output `website_url`:** `http://52.90.70.173`
- **Cleanup Confirmed (`terraform destroy` Complete):** Yes (`Destroy complete! Resources: 2 destroyed.` — both `aws_instance.web_server` and `aws_security_group.web_sg` were destroyed).

## Reflection & Observations
1. `terraform plan -var="student_name=riwaz"` reported `Plan: 2 to add, 0 to change, 0 to destroy.` (`aws_security_group.web_sg` and `aws_instance.web_server` using Ubuntu 22.04 AMI `ami-052747b81684b3dd7`). `terraform apply` completed in 46s with `Apply complete! Resources: 2 added, 0 changed, 0 destroyed.` and output `instance_id = "i-0de3f3671098ba091"`, `public_ip = "52.90.70.173"`, `website_url = "http://52.90.70.173"`. Visiting `http://52.90.70.173` returned HTTP 200 with `"Provisioned Automatically with Terraform on AWS EC2!"`.
2. `terraform.tfstate` tracks the mapping between HCL configuration resources and live AWS resource IDs/attributes so Terraform knows what to create, update, or destroy. It must NEVER be committed to GitHub because it can contain sensitive metadata (IPs, ARNs, outputs, or secrets) and causes state conflicts across machines.
3. `user_data.sh` runs automatically as `root` via `cloud-init` on the EC2 instance's first boot, updating `apt`, installing Nginx, writing `/var/www/html/index.html`, and enabling/restarting the service—eliminating manual SSH setup.
4. Provisioning via AWS Console clicks (Week 2) is manual, slow to repeat, and error-prone across environments, whereas Terraform HCL (Week 10) is declarative, version-controlled, repeatable in a single `apply`, and cleanly reversible with `terraform destroy`.
5. Running `terraform destroy -auto-approve -var="student_name=riwaz"` terminated `i-0de3f3671098ba091` (33s) and deleted `sg-091039153f2f4c2db` (1s), outputting `Destroy complete! Resources: 2 destroyed.`.

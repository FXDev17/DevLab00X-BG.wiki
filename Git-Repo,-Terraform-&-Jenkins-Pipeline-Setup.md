## Git Repo, Terraform & Jenkins Pipeline Setup
I set up the Git repository DevLab00X-BG for the project i initialized it, created the dev branch, and added the necessary configurations After that, I began structuring the directory layout to keep everything organized.
Next, I added the provider.tf and backend.tf and i initialized Terraform and started defining the infrastructure. I set up the Jenkins pipeline by working on the Terraform configuration file located at /env/dev/infra/EC2/Pipeline.tf. The configuration provisions an EC2 instance with a security group allowing:
Ingress rules for SSH (port 22, for programmatic access) and Jenkins server access (port 8080).
Egress rules opened for outbound traffic.

**Security Consideration:** I’ll need to restrict the security group IP ranges later to tighten access—right now, it’s open for testing, but that should be locked down before moving to production.

I also created an IAM role with the necessary policies and attached it to the EC2 instance via an instance profile. This ensures the Jenkins server has the right permissions for deployment tasks.

Finally, I added a bootstrap bash script under /scripts/EC2/ to automate the installation of required tools when the instance spins up. This way, the pipeline environment will be ready as soon as the infrastructure deploys.

Next Steps:

- Test the Terraform deployment to verify the Jenkins instance comes up correctly.
- Refine security group rules to restrict access.
- Begin configuring Jenkins pipelines and integrating with the rest of the DevOps toolchain.
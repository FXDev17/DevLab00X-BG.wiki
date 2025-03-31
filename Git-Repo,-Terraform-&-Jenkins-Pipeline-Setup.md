# **🛠️ How to Set Up Git with Terraform and Jenkins**  
*Configuring the DevLab00X-BG Project for Automated Infrastructure Deployment*  

This guide outlines the steps to set up a Git repository with Terraform and Jenkins for the `DevLab00X-BG` project’s `dev branch`. The setup provisions a Jenkins server on AWS EC2, integrated with Terraform for infrastructure management.

---

## **Prerequisites**  
- **Git Installed:** For repository management.  
- **Terraform Installed:** For infrastructure provisioning.  
- **AWS Account:** With credentials configured (e.g., via AWS CLI).  
- **Jenkins Knowledge:** Basic familiarity with pipeline configuration.  

---

## **Step-by-Step Setup**  

### **1. Initialize the Git Repository**  
- **Action:** Create and initialize the `DevLab00X-BG` repository.  
- **Steps:**  
  1. Initialize the repo with Git.  
  2. Create the `dev` branch.  
  3. Add initial configurations (e.g., `.gitignore`).  
  4. Commit and push to GitHub.  
- **Purpose:** Establishes version control for the project.  

### **2. Structure the Directory Layout**  
- **Action:** Organize the repository for clarity.  
- **Structure:**  
  - Place Terraform configs under `/env/dev/infra/EC2/`.  
  - Store scripts in `/scripts/EC2/`.  
  - Keep provider and backend files at the root.  
- **Purpose:** Ensures a modular and manageable layout.  

### **3. Configure Terraform**  
- **Action:** Set up Terraform provider and backend.  
- **Steps:**  
  1. Define the AWS provider with your region (e.g., `eu-west-2`).  
  2. Configure an S3 backend for Terraform state storage.  
  3. Initialize Terraform to download plugins and set up the backend.  
- **Purpose:** Links Terraform to AWS and ensures state consistency.  

### **4. Define the Jenkins EC2 Infrastructure**  
- **Action:** Create Terraform configuration for the Jenkins server.  
- **Steps:**  
  1. Set up a security group allowing SSH (port 22) and Jenkins access (port 8080), with open egress.  
  2. Create an IAM role with policies for deployment tasks.  
  3. Attach the role to the EC2 instance via an instance profile.  
  4. Reference a bootstrap script for tool installation.  
- **Security Note:** Security group rules are open for testing; restrict IP ranges before production.  
- **Purpose:** Provisions a Jenkins-ready EC2 instance with necessary permissions.  

### **5. Add Bootstrap Script**  
- **Action:** Automate tool installation on the EC2 instance.  
- **Steps:**  
  1. Create a script in `/scripts/EC2/` to install Jenkins, Git, and Terraform.  
  2. Configure the EC2 instance to run the script on launch.  
- **Purpose:** Prepares the Jenkins server environment automatically.  

### **6. Set Up the Jenkins Pipeline**  
- **Action:** Configure Jenkins to use Terraform for deployment.  
- **Steps:**  
  1. Install the Terraform and Git plugins in Jenkins.  
  2. Configure Terraform as a global tool in Jenkins.  
  3. Create a pipeline job linked to the `dev` branch of the Git repo.  
  4. Define stages for Terraform initialization, planning, and application.  
- **Purpose:** Automates Terraform execution via Jenkins on Git pushes.  

### **7. Test and Refine**  
- **Action:** Validate the setup.  
- **Steps:**  
  1. Commit and push changes to the `dev` branch.  
  2. Run the Jenkins pipeline to deploy the EC2 instance.  
  3. Access the Jenkins server and finalize its configuration.  
  4. Tighten security group rules post-testing (e.g., limit SSH and Jenkins port access).  
- **Purpose:** Ensures the setup works and is secure.  

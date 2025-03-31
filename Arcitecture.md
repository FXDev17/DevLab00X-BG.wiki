## **🏗️ Architecture Overview**  
---

### **Deployed Resources**  
Upon successful completion, the pipeline deploys:  
- **VPC**: Network container for all resources.  
- **EC2 Instances**: Compute instances running the application.  
- **Default ASG**: Auto Scaling Group managing EC2 instances.  
- **ALB**: Application Load Balancer distributing traffic.  
- **Route 53**: DNS service routing traffic to the ALB.  

---

### **Key Features**  
- **Security-First:** Comprehensive scans (Checkov, Trivy, Snyk, Gitleaks) catch issues early.  
- **Validation:** Terraform Plan and Approval stages ensure safe, intentional changes.  
- **Automation:** Jenkins orchestrates the process, minimizing manual intervention.  

---

### **Dev Branch Architecture**  
The `dev branch` establishes the foundational infrastructure for the project. Below is the deployment flow:  

```mermaid
graph LR
    A[dev branch] -->|git push| B(Jenkins Trigger)
    B --> C1[Security Checks]
    C1 --> C2[Terraform Plan]
    C2 --> C3[Terraform Apply]
    C3 --> D1[VPC]
    C3 --> D2[EC2]
    C3 --> D3[ASG]
    C3 --> D4[ALB]
    C3 --> D5[Route53]
    D1 --- D2
    D1 --- D3
    D1 --- D4
    D3 --> D2
    D4 --> D2
    D5 --> D4

    style A fill:#24292e, color:#fff
    style B fill:#d34234, color:#fff
    style C1 fill:#24292e, color:#fff
    style C2 fill:#24292e, color:#fff
    style C3 fill:#24292e, color:#fff
    style D1 fill:#24292e, color:#fff
    style D2 fill:#24292e, color:#fff
    style D3 fill:#24292e, color:#fff
    style D4 fill:#24292e, color:#fff
    style D5 fill:#24292e, color:#fff
    linkStyle default stroke:#666, stroke-width:1.5px
    classDef default font-family:Helvetica, font-size:13px
```

---

### **Full AWS Architecture**  
The complete architecture incorporates blue/green deployment with separate environments for iterative updates:  

```mermaid
graph LR
    A[dev branch] -->|git push| B(Jenkins Trigger)
    X[blue branch] -->|git push| B
    Y[green branch] -->|git push| B
    B --> C1[Security Checks]
    C1 --> C2[Terraform Plan]
    C2 --> C3[Terraform Apply]
    C3 --> D1[VPC]
    C3 --> D4[ALB]
    C3 --> D5[Route53]
    C3 --> D3[Default ASG]
    D3 --> D2[EC2 Instances]
    C3 --> E1[Blue ASG]
    E1 --> E2[Blue EC2 Instances]
    C3 --> F1[Green ASG]
    F1 --> F2[Green EC2 Instances]
    D1 --- D2
    D1 --- D3
    D1 --- D4
    D1 --- E1
    D1 --- E2
    D1 --- F1
    D1 --- F2
    D3 --> D2
    E1 --> E2
    F1 --> F2
    D4 --> D2
    D4 --> E2
    D4 --> F2
    D5 --> D4

    style A fill:#24292e, color:#fff
    style X fill:#1e90ff, color:#fff
    style Y fill:#32cd32, color:#fff
    style B fill:#d34234, color:#fff
    style C1 fill:#24292e, color:#fff
    style C2 fill:#24292e, color:#fff
    style C3 fill:#24292e, color:#fff
    style D1 fill:#24292e, color:#fff
    style D4 fill:#24292e, color:#fff
    style D5 fill:#24292e, color:#fff
    style D3 fill:#24292e, color:#fff
    style D2 fill:#24292e, color:#fff
    style E1 fill:#1e90ff, color:#fff
    style E2 fill:#1e90ff, color:#fff
    style F1 fill:#32cd32, color:#fff
    style F2 fill:#32cd32, color:#fff
    linkStyle default stroke:#666, stroke-width:1.5px
    classDef default font-family:Helvetica, font-size:13px
```

---

## **📋 How It Works**  

This section outlines the deployment process and traffic management, leveraging a blue/green deployment strategy for zero-downtime updates.

### **Dev Branch**  
- **Objective:** Deploys the core infrastructure.  
- **Workflow:**  
  - A Git push triggers Jenkins.  
  - Jenkins runs Terraform to provision:  
    - **VPC**: Network foundation for all resources.  
    - **ALB**: Load balancer for traffic distribution.  
    - **Default ASG**: Manages initial EC2 instances.  
    - **EC2 Instances**: Compute resources for the application.  

### **Blue Branch**  
- **Objective:** Updates the "Blue" environment.  
- **Workflow:**  
  - A Git push triggers Jenkins.  
  - Terraform updates the **Blue ASG**.  
  - The Blue ASG manages **Blue EC2 Instances** with a specific application version.  
- **Purpose:** Enables isolated updates in the blue/green strategy.  

### **Green Branch**  
- **Objective:** Updates the "Green" environment.  
- **Workflow:**  
  - A Git push triggers Jenkins.  
  - Terraform updates the **Green ASG**.  
  - The Green ASG manages **Green EC2 Instances** with a newer or alternate application version.  
- **Purpose:** Supports seamless transitions alongside the Blue environment.  

### **Route 53**  
- **Objective:** Controls traffic routing.  
- **Workflow:**  
  - Updates DNS records to direct traffic to the ALB.  
  - The ALB routes traffic to either **Blue EC2 Instances** or **Green EC2 Instances**, based on the active ASG.  
- **Advantage:** Ensures zero-downtime deployments by switching environments.  

### **Deployment Flow**  
- **Shared Infrastructure:** VPC and ALB, deployed by the `dev branch`, are consistent across all environments.  
- **Environment Updates:**  
  - `dev branch`: Provisions initial setup (VPC, ALB, Default ASG, EC2).  
  - `blue branch`: Updates the Blue ASG and its EC2 instances.  
  - `green branch`: Updates the Green ASG and its EC2 instances.  
- **Traffic Switching:** Route 53, via the ALB, toggles traffic between Blue and Green environments for continuous availability.  

### **Key Notes**  
- Utilizes a **blue/green deployment model** with parallel Blue and Green environments for uninterrupted service.  
- The `dev branch` sets the baseline; `blue` and `green` branches drive iterative releases.  

---

## **🔄 Pipeline Architecture**  
*Automated Infrastructure Deployment for the Dev Branch*  

This section outlines the Jenkins pipeline architecture used to deploy AWS infrastructure for the `dev branch`. The pipeline ensures security, validation, and approval before applying changes, leveraging Terraform and multiple security tools.

### **Pipeline Diagram**  
```mermaid
graph TD
    A[Git Push<br>dev branch] -->|Triggers| B(Jenkins Pipeline)
    
    B --> C1[Terraform Init]
    C1 --> C2[Security Testing]
    C2 --> C3[Terraform Plan]
    C3 --> C4[Approval]
    C4 --> C5[Terraform Apply]
    
    C2 -->|Sub-Stages| S1[Checkov<br>Static Analysis]
    C2 -->|Sub-Stages| S2[Trivy<br>Filesystem Scan]
    C2 -->|Sub-Stages| S3[Snyk<br>Vulnerability Scan]
    C2 -->|Sub-Stages| S4[Gitleaks<br>Secrets Detection]
    
    C5 --> D1[VPC]
    C5 --> D2[EC2 Instances]
    C5 --> D3[Default ASG]
    C5 --> D4[ALB]
    C5 --> D5[Route 53]
    
    D1 --- D2
    D1 --- D3
    D1 --- D4
    D3 --> D2
    D4 --> D2
    D5 --> D4

    style A fill:#24292e, color:#fff
    style B fill:#d34234, color:#fff
    style C1 fill:#24292e, color:#fff
    style C2 fill:#24292e, color:#fff
    style C3 fill:#24292e, color:#fff
    style C4 fill:#24292e, color:#fff
    style C5 fill:#24292e, color:#fff
    style S1 fill:#666, color:#fff
    style S2 fill:#666, color:#fff
    style S3 fill:#666, color:#fff
    style S4 fill:#666, color:#fff
    style D1 fill:#24292e, color:#fff
    style D2 fill:#24292e, color:#fff
    style D3 fill:#24292e, color:#fff
    style D4 fill:#24292e, color:#fff
    style D5 fill:#24292e, color:#fff
    linkStyle default stroke:#666, stroke-width:1.5px
    classDef default font-family:Helvetica, font-size:13px
```

---

### **Pipeline Stages Explained**  

#### **1. Terraform Init**  
- **Purpose:** Initializes the Terraform working directory.  
- **Actions:**  
  - Runs `terraform init` to download provider plugins (e.g., AWS) and set up the backend (e.g., S3 for state storage).  
- **Checks:**  
  - Verifies Terraform configuration files are valid and dependencies are accessible.  
- **Outcome:**  
  - Success: Proceeds to the next stage.  
  - Failure: Stops the pipeline with an error message (e.g., missing backend config or network issues).  

#### **2. Security Testing**  
- **Purpose:** Ensures the infrastructure code is secure before deployment.  
- **Sub-Stages and Checks:**  
  1. **Checkov - Static Analysis**  
     - **Tool:** Checkov (static code analysis for IaC).  
     - **Action:** Scans Terraform files for security misconfigurations (e.g., open ports, weak policies).  
     - **Check:** Runs `checkov -d . --soft-fail` in a virtual environment.  
     - **Outcome:** Logs issues but doesn’t fail the pipeline (`--soft-fail`), allowing review without halting progress.  
  2. **Trivy - Filesystem Scan**  
     - **Tool:** Trivy (vulnerability scanner).  
     - **Action:** Scans the filesystem for vulnerabilities in dependencies or scripts.  
     - **Check:** Runs `trivy fs --exit-code 1 --severity HIGH,CRITICAL .` to fail on high/critical issues.  
     - **Outcome:** Stops the pipeline if critical vulnerabilities are found, ensuring only secure code proceeds.  
  3. **Snyk - Vulnerability Scan**  
     - **Tool:** Snyk (dependency security).  
     - **Action:** Tests for vulnerabilities in project dependencies.  
     - **Check:** Runs `snyk test --severity-threshold=high` to flag high-severity issues.  
     - **Outcome:** Fails the pipeline if critical vulnerabilities are detected, enforcing dependency security.  
  4. **Gitleaks - Secrets Detection**  
     - **Tool:** Gitleaks (secrets scanner).  
     - **Action:** Scans the repository for exposed secrets (e.g., AWS keys, passwords).  
     - **Check:** Runs `gitleaks detect --source . --exit-code 1` to fail on detection.  
     - **Outcome:** Stops the pipeline if secrets are found, preventing leaks in the infrastructure.  
- **Overall Outcome:**  
  - Success: All tests pass, proceeding to the next stage.  
  - Failure: Pipeline halts if Trivy, Snyk, or Gitleaks detect critical issues; Checkov logs issues for review.  

#### **3. Terraform Plan**  
- **Purpose:** Previews infrastructure changes.  
- **Actions:**  
  - Runs `terraform plan -out=tfplan` to generate a plan file showing what will be created, modified, or destroyed.  
- **Checks:**  
  - Validates syntax, resource dependencies, and AWS permissions.  
- **Outcome:**  
  - Success: Saves the plan file (`tfplan`) and proceeds.  
  - Failure: Stops the pipeline if the plan cannot be generated (e.g., invalid config or permissions).  

#### **4. Approval**  
- **Purpose:** Ensures human oversight before applying changes.  
- **Actions:**  
  - Prompts a user (e.g., admin) to review the Terraform plan and choose "Approve" or "Reject."  
- **Checks:**  
  - Confirms the plan aligns with expectations and organizational policies.  
- **Outcome:**  
  - Approve: Proceeds to apply the changes.  
  - Reject: Stops the pipeline with a rejection message.  

#### **5. Terraform Apply**  
- **Purpose:** Deploys the infrastructure to AWS.  
- **Actions:**  
  - Runs `terraform apply -auto-approve tfplan` to execute the saved plan.  
- **Checks:**  
  - Applies the infrastructure (VPC, EC2, ASG, ALB, Route 53) and verifies successful deployment.  
- **Outcome:**  
  - Success: Infrastructure is deployed, and the pipeline completes.  
  - Failure: Stops with an error (e.g., AWS resource limits or misconfiguration).  

---

### **Post-Pipeline Actions**  
- **Always:** Cleans up by removing the `tfplan` file.  
- **Success:** Logs a success message: "Terraform changes applied successfully!"  
- **Failure:** Logs a failure message: "Pipeline failed. Review the logs for details."  


## **🔧 Current Focus**  
```diff
+ Automating Blue-Green Deployments with:
! Terraform: Infrastructure provisioning
! Jenkins: Pipeline orchestration
! Route 53: Instant traffic switching
```

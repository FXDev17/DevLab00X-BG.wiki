# **EC2 Checkov Failures Wiki**  
---

## 1. `CKV_AWS_126`: Enable Detailed Monitoring
**What it is:**  
- Enables **1-minute metric intervals** (vs. standard 5-minute).  

**Cost:**  
- **$3.50/month per instance** (if enabled).  

**Decision for Project:**  
- ❌ **Disabled**  - Reason: Personal project doesn’t need high-resolution metrics.  

**Fix:**  
```terraform
# checkov:skip=CKV_AWS_126: Detailed monitoring NOT required for personal project
resource "aws_instance" "example" {
  monitoring = false  # Default
}
```

---

## 2. `CKV_AWS_135`: Enable EBS Optimization
**What it is:**  
- Ensures **dedicated bandwidth** for EBS volumes.  

**Cost:**  
- **Free** on modern instances (e.g., `t3`, `m5`).  
- **Paid (~$0.01–$0.10/hr)** on older instances.  

**Decision for Project:**  
✅ **Enabled**  - Reason: No cost on `t3.micro` and improves consistency.  

**Fix:**  
```terraform
resource "aws_instance" "example" {
  ebs_optimized = true  # Free on t3/m5+
}
```

---

## 3. `CKV_AWS_79**: Enforce IMDSv2 (Disable v1)
**What it is:**  
- Forces **secure metadata service (IMDSv2)** to block SSRF attacks.  

**Cost:**  
- **Free** (security feature).  

**Decision for Project:**  
✅ **Enabled**  - Reason: Critical security best practice (looks good on CV).  

**Fix:**  
```terraform
resource "aws_instance" "example" {
  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required"  # IMDSv2 only
  }
}
```

---

## 4. `CKV_AWS_8`: Encrypt EBS Volumes
**What it is:**  
- Encrypts **root and additional EBS volumes**.  

**Cost:**  
- **Free** (AWS-managed keys).  
- **$1/month** (custom KMS keys, not needed).  

**Decision for Project:**  
✅ **Enabled**  
- Reason: Zero-cost security boost.  

**Fix:**  
```terraform
resource "aws_instance" "example" {
  root_block_device {
    encrypted = true  
  }
}
```

---

### **Summary Table**  
| **Check ID** | **Issue**               | **Cost**       | **Enabled?** | **Reason**                     |
|--------------|-------------------------|----------------|--------------|--------------------------------|
| `CKV_AWS_126` | Detailed Monitoring    | $3.50/month    | ❌ No        | Overkill for personal project  |
| `CKV_AWS_135` | EBS Optimization       | Free (t3/m5)   | ✅ Yes       | Free on modern instances       |
| `CKV_AWS_79`  | IMDSv2 Enforcement     | Free           | ✅ Yes       | Critical security              |
| `CKV_AWS_8`   | EBS Encryption         | Free (default) | ✅ Yes       | Zero-cost security upgrade     |

---

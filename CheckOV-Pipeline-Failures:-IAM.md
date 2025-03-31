# **IAM Checkov Failures Wiki**

## **1. CKV_AWS_108: Prevent Data Exfiltration**
**What it is:**  
Ensures IAM policies don't allow unrestricted S3 access that could lead to data theft.  

**Cost:**  
$0 (policy changes are free)  

**Decision for Project:**  
✅ **Fixed**  - *Reason: Limited S3 access to only Jenkins Bucket*  

**Fix:**  
```terraform
statement {
  actions = ["s3:GetObject", "s3:PutObject"]
  resources = [
    "arn:aws:s3:::jenkins-bucket",
    "arn:aws:s3:::jenkins-bucket/*"
  ]
}
```

---

## **2. CKV_AWS_111: Constrain Write Access**
**What it is:**  
Requires restrictions on write actions (e.g., S3 uploads, EC2 instance control).  

**Cost:**  
$0  

**Decision for Project:**  
✅ **Fixed**  - *Reason: Added tag-based restrictions for EC2 (attribute-based access control (ABAC)) and bucket limits for S3*  

**Fix:**  
```terraform
# EC2 control with tag requirement
condition {
  test     = "StringEquals"
  variable = "ec2:ResourceTag/ManagedBy"
  values   = ["jenkins"]
}
```

---

## **3. CKV_AWS_356: No Wildcard Resources**
**What it is:**  
Blocks `"*"` resource usage for restrictable actions.  

**Cost:**  
$0  

**Decision for Project:**  
✅ **Fixed**  - *Reason: Replaced wildcards with specific ARN*  

**Fix:**  
```terraform
resources = ["arn:aws:s3:::jenkins-bucket/*"]
```

---

### **Summary Table**
| Check ID       | Issue                          | Cost | Enabled? | Reason |
|----------------|--------------------------------|------|----------|--------|
| CKV_AWS_108    | Data exfiltration risk         | $0   | ✅ Yes   | Limited S3 access |
| CKV_AWS_111    | Unconstrained write access     | $0   | ✅ Yes   | Tag-based controls |
| CKV_AWS_356    | Wildcard resource usage        | $0   | ✅ Yes   | Specific ARNs only |

---



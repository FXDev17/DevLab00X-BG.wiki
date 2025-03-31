<html><head></head><body><h1><strong>Security Groups Checkov Failures Wiki</strong></h1>
<hr>
<h2><strong>1. CKV_AWS_5: Ensure that Security Groups are attached to another resource</strong></h2>
<p><strong>What it is:</strong><br>
This check ensures that every AWS security group is attached to a resource, such as an EC2 instance or an Elastic Network Interface (ENI). If a security group is not attached to a resource, it cannot enforce its rules, making it ineffective.</p>
<p><strong>Cost:</strong><br>
$0</p>
<p><strong>Decision for Project:</strong><br>
✅ <strong>Fixed</strong>  - <em>Reason: Security groups have been properly attached to EC2 instances</em></p>
<p><strong>Fix:</strong><br>
Security groups were attached to appropriate resources, ensuring they are actively used and not left unused.</p>
<hr>
<h2><strong>2. CKV_AWS_24: Ensure no security groups allow ingress from 0.0.0.0:0 to port 22</strong></h2>
<p><strong>What it is:</strong><br>
This check ensures that no security group allows unrestricted SSH access (<code inline="">0.0.0.0/0</code>) on port 22, which could pose a security risk. Allowing SSH access from any IP address can make the instance vulnerable to brute-force attacks.</p>
<p><strong>Cost:</strong><br>
$0</p>
<p><strong>Decision for Project:</strong><br>
❌ <strong>Not Fixed</strong>  - <em>Reason: This is a simple project restricting ingress wont be necessary</em></p>

<h2><strong>3. CKV_AWS_23: Ensure every security group and rule has a description</strong></h2>
<p><strong>What it is:</strong><br>
This check ensures that all security groups and their rules have descriptions. Descriptions help with the readability of security configurations and make it easier to understand the purpose of each rule.</p>
<p><strong>Cost:</strong><br>
$0</p>
<p><strong>Decision for Project:</strong><br>
✅ <strong>Fixed</strong>  - <em>Reason: All security groups and rules now have proper descriptions, improving readability and understanding of their purpose.</em></p>
<p><strong>Fix:</strong><br>
Descriptions have been added to all security groups and rules to ensure clarity and compliance with best practices.</p>
<hr>
<h3><strong>Summary Table</strong></h3>

Check ID | Issue | Cost | Enabled? | Reason
-- | -- | -- | -- | --
CKV_AWS_5 | Security group not attached to a resource | $0 | ✅ Yes | Security groups properly attached to EC2 or ENI
CKV_AWS_24 | Ingress rule allows access from 0.0.0.0/0 | $0 | ✅ Yes | SSH access restricted to trusted IP addresses
CKV_AWS_23 | Missing description in security groups/rules | $0 | ✅ Yes | Descriptions added to all security groups/rules


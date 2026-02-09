# Troubleshooting www.codedevops.cloud Access Issues

## Step 1: Verify Terraform Applied Successfully

```powershell
# Check if terraform state exists
terraform show

# Get ALB DNS name
terraform output alb_dns_name

# Verify all outputs
terraform output
```

## Step 2: Test ALB DNS Directly

```powershell
# Get the ALB DNS from terraform
$albDns = terraform output -raw alb_dns_name

# Test HTTP (should redirect to HTTPS)
curl http://$albDns -I

# Test HTTPS (will show certificate warning if using ALB DNS)
curl https://$albDns -k -I
```

## Step 3: Check DNS Propagation

```powershell
# Check if Route53 record exists
nslookup www.codedevops.cloud

# Check nameservers
nslookup -type=NS codedevops.cloud

# Get AWS nameservers from terraform
aws route53 get-hosted-zone --id $(terraform output -raw route53_zone_id) --query 'DelegationSet.NameServers'
```

**CRITICAL**: Your domain registrar must point to AWS nameservers!

## Step 4: Verify ACM Certificate Status

```powershell
# Check certificate validation status
aws acm describe-certificate --certificate-arn $(terraform output -raw acm_certificate_arn) --query 'Certificate.Status'
```

Status should be `ISSUED`. If `PENDING_VALIDATION`, DNS records aren't properly configured.

## Step 5: Check ALB Health

```powershell
# Check target health
aws elbv2 describe-target-health --target-group-arn $(terraform output -raw target_group_arn)
```

All targets should show `healthy`. If `unhealthy` or `initial`:
- Check EC2 instances are running
- Verify security group allows ALB → EC2 traffic
- Check application is running on port 80

## Step 6: Verify Security Groups

```powershell
# Check ALB security group allows 80 and 443
aws ec2 describe-security-groups --group-ids $(terraform output -raw security_group_id)

# Verify rules allow:
# Ingress: 0.0.0.0/0 → ports 80, 443
# Egress: all traffic
```

## Step 7: Test from Different Locations

```powershell
# Test locally
curl https://www.codedevops.cloud -I

# Check from external service
Start-Process "https://www.whatsmydns.net/#A/www.codedevops.cloud"
```

## Common Issues and Fixes

### Issue 1: Domain Not Pointing to AWS
**Symptom**: nslookup shows different nameservers
**Fix**: Update nameservers at your domain registrar to AWS Route53 nameservers

### Issue 2: Certificate Not Validated
**Symptom**: ACM status is PENDING_VALIDATION
**Fix**: 
```powershell
terraform apply --auto-approve
```
Wait 5-10 minutes for DNS propagation

### Issue 3: No Healthy Targets
**Symptom**: Target group shows 0 healthy targets
**Fix**:
- Verify Auto Scaling Group has running instances
- Check EC2 security group allows port 80 from ALB security group
- SSH/Session Manager into instance and check application logs

### Issue 4: DNS Not Propagating
**Symptom**: nslookup returns NXDOMAIN
**Fix**: Wait 24-48 hours for DNS propagation, or clear local DNS cache:
```powershell
ipconfig /flushdns
```

### Issue 5: WAF Blocking Requests
**Symptom**: 403 Forbidden errors
**Fix**: Check WAF rules:
```powershell
aws wafv2 get-web-acl --scope REGIONAL --id <waf-id> --region us-east-1
```

## Quick Diagnostic Script

```powershell
Write-Host "=== Terraform State ===" -ForegroundColor Cyan
terraform output

Write-Host "`n=== Testing ALB DNS ===" -ForegroundColor Cyan
$albDns = terraform output -raw alb_dns_name
curl "http://$albDns" -I -TimeoutSec 5

Write-Host "`n=== DNS Resolution ===" -ForegroundColor Cyan
nslookup www.codedevops.cloud

Write-Host "`n=== Target Health ===" -ForegroundColor Cyan
$tgArn = terraform output -raw target_group_arn
aws elbv2 describe-target-health --target-group-arn $tgArn

Write-Host "`n=== Certificate Status ===" -ForegroundColor Cyan
aws acm list-certificates --region us-east-1 --query 'CertificateSummaryList[?DomainName==`www.codedevops.cloud`]'
```

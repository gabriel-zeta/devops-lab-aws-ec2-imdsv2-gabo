# Submission

Fork URL: https://github.com/gabriel-zeta/devops-lab-aws-ec2-imdsv2-gabo

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the command and the (redacted) output that fetched the role credentials from `169.254.169.254` with IMDSv1. Which three values did you get and what could you do with them from your laptop?

From inside the server, with a plain GET (IMDSv1):

```bash
ubuntu@ip-172-31-1-226:~$ curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/
clippy-imds-role-gabriel
ubuntu@ip-172-31-1-226:~$ curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/clippy-imds-role-gabriel
{
  "Code" : "Success",
  "LastUpdated" : "2026-12-07T13:05:25Z",
  "Type" : "AWS-HMAC",
  "AccessKeyId" : "ASIAZ7YT...REDACTED",
  "SecretAccessKey" : "REDACTED",
  "Token" : "REDACTED",
  "Expiration" : "2026-12-07T19:41:02Z"
}
```

I got three values: the AccessKeyId, the SecretAccessKey and the session Token. I exported them on my laptop (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN) and AWS treated me as the server:

```bash
$ aws sts get-caller-identity
{
    "UserId": "AROAZ7YT7AEFCA4XBJGNZ:i-08d4cef2d8bf316a9",
    "Account": "686699774218",
    "Arn": "arn:aws:sts::686699774218:assumed-role/clippy-imds-role-gabriel/i-08d4cef2d8bf316a9"
}
```

`aws s3 ls` listed 66 buckets of the whole shared account, including payroll, finance and Terraform state buckets. With AmazonS3ReadOnlyAccess I could also have downloaded their contents, from anywhere in the world, until the credentials expired. If the role had AdministratorAccess, the attacker would own the whole account. Afterwards I unset the variables and closed that shell.


### Q2. Paste the `aws ec2 modify-instance-metadata-options` you used and the failed request afterwards. What is different about an IMDSv2 request, and why does a simple SSRF bug usually fail against it?

```bash
$ aws ec2 modify-instance-metadata-options --instance-id i-08d4cef2d8bf316a9 \
  --http-tokens required --http-put-response-hop-limit 1 --http-endpoint enabled
{
    "InstanceId": "i-08d4cef2d8bf316a9",
    "InstanceMetadataOptions": {
        "State": "pending",
        "HttpTokens": "required",
        "HttpPutResponseHopLimit": 1,
        "HttpEndpoint": "enabled",
        "HttpProtocolIpv6": "disabled",
        "InstanceMetadataTags": "disabled"
    }
}
```

I also detached AmazonS3ReadOnlyAccess from the role, so it has no permissions left:

```bash
$ aws iam detach-role-policy --role-name clippy-imds-role-gabriel \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
$ aws iam list-attached-role-policies --role-name clippy-imds-role-gabriel
{
    "AttachedPolicies": []
}
```

Then, from inside the server, the old request fails and the IMDSv2 one still works:

```bash
ubuntu@ip-172-31-1-226:~$ curl -s -o /dev/null -w '%{http_code}\n' http://169.254.169.254/latest/meta-data/iam/security-credentials/
401
ubuntu@ip-172-31-1-226:~$ TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
ubuntu@ip-172-31-1-226:~$ curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
clippy-imds-role-gabriel
```

An IMDSv2 request needs two steps: first a PUT to /latest/api/token to get a short-lived token, then the GET with that token in the X-aws-ec2-metadata-token header. A simple SSRF bug can usually only make the server do a plain GET to a URL; it cannot choose the PUT method or add custom headers, so it never gets a token and receives 401. The hop limit of 1 adds another layer: the token answer cannot travel beyond the instance, so a container or proxy one hop away cannot get it either. The AWS CLI and SDKs keep working because they do the PUT automatically.




### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

```
Your handle (from your IAM user name): gabriel
== The server ==
PASS  one running server tagged lab=aws-ec2-imdsv2 and student=gabriel
PASS  IMDSv2 is REQUIRED (HttpTokens = required)
PASS  the hop limit is 1 (a container or a proxy one hop away cannot reach the metadata service)
PASS  the metadata service is still enabled (the role must keep working)
PASS  a role is attached through an instance profile
PASS  the role has no AWS managed policy (the broad AmazonS3ReadOnlyAccess is gone)
PASS  any permission it still has is narrow: no '*' in actions or resources (an empty policy is fine)
PASS  SSH (22) is allowed from one /32 address only
PASS  only ports 22 and 80 are open
== The attack, from inside the server ==
PASS  IMDSv1 (a plain GET, the way an SSRF bug makes it) is refused with 401
PASS  IMDSv2 (PUT for a token, then GET with the token) still works: 200
PASS  Clippy still answers on port 80

ALL CHECKS PASSED (12/12)

```
### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
```
gabo@gz:~/DevOpsIH/Projects/devops-lab-aws-ec2-imdsv2-gabo$ ./teardown.sh
./verify-teardown.sh
terminated i-08d4cef2d8bf316a9
{
    "Return": true,
    "GroupId": "sg-0d232b6a331550dcf"
}
deleted security group sg-0d232b6a331550dcf
deleted key pair
deleted instance profile
deleted role
Now run ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle gabriel
PASS  no running or stopped server tagged lab=aws-ec2-imdsv2 and student=gabriel
PASS  no security group clippy-imds-gabriel
PASS  no key pair clippy-imds-gabriel
PASS  no role or instance profile clippy-imds-role-gabriel
PASS  no clippy-imds.pem file left

TEARDOWN VERIFIED (5/5) in account 686699774218
```


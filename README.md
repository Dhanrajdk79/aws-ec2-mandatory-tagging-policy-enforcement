# AWS EC2 Mandatory Tagging Policy Enforcement

## What's This About?

This project shows how to enforce required tags on EC2 instances using AWS IAM policies. In real-world AWS environments, tagging is essential for keeping track of resources, managing costs, and maintaining governance. This demo walks you through setting up a policy that prevents EC2 instances from being launched without the proper tags.

![Architecture Daigram](images/architecture-daigram.png)
## Why Do We Need Tags?

Tags help you:
- **Identify who owns a resource** (Name, Employee ID)
- **Track contact information** for resource owners (Email, Phone)
- **Know where resources are located** (Place, Region)
- **Control costs** by grouping resources for billing

## Required Tags for EC2 Instances

Every EC2 instance launched under this policy **must** have these four tags:

| Tag | Example |
|-----|---------|
| **Name** | Dhanraj |
| **emailID** | dhanarajkshirsagar35@gmail.com |
| **phoneNo** | 7057965479 |
| **Place** | Pune |

## The IAM Policy

Here's the policy that enforces tagging. It's simple—if you try to launch an instance without these tags, AWS blocks it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceRequiredTags",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "Null": {
          "aws:RequestTag/Name": "true",
          "aws:RequestTag/emailID": "true",
          "aws:RequestTag/phoneNo": "true",
          "aws:RequestTag/Place": "true"
        }
      }
    }
  ]
}
```

## Step 1: Create the IAM Policy

1. Go to **AWS Console** → **IAM** → **Policies**
2. Click **Create Policy**
3. Switch to **JSON** tab
4. Paste the policy above
5. Name it: `EC2-Enforce-Tagging-Policy`
6. Click **Create Policy**

![Creating the IAM Policy](images/ec2-policy-creation.PNG)

## Step 2: Attach the Policy to Your User/Role

Once the policy is created, attach it to the IAM user or role that will launch EC2 instances.

![Attaching the Policy](images/attach-policy.PNG)

## Step 3: Launch EC2 with Tags (This Works!)

When you have all required tags, the instance launches successfully:

1. Go to **EC2** → **Launch Instance**
2. Choose your AMI and instance type
3. Scroll down to **Tags** section
4. Add all four required tags
5. Click **Launch**

And it works! ✅

![Successful EC2 Launch with Tags](images/ec2-with-policy.PNG)

## Step 4: Try Launching Without Tags (This Fails!)

If you try to launch without tags, AWS will reject it:

1. Go to **EC2** → **Launch Instance**
2. Skip the **Tags** section (don't add any tags)
3. Try to **Launch**

AWS blocks the request immediately. ❌

![EC2 Launch Blocked - Missing Tags](images/ec2-without-tag-policy.PNG)

## Using AWS CLI (Optional)

If you prefer the command line:

```bash
aws ec2 run-instances \
  --image-id ami-xxxxxxxx \
  --instance-type t2.micro \
  --count 1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Dhanraj},{Key=emailID,Value=dhanraj@email.com},{Key=phoneNo,Value=9876543210},{Key=Place,Value=Pune}]'
```

## What Did We Learn?

✓ How to create an IAM policy for tag enforcement  
✓ How to attach policies to users/roles  
✓ How to launch EC2 instances with proper tags  
✓ How AWS prevents untagged resources from being created  

## Bottom Line

Forcing tags on EC2 instances keeps your AWS environment clean and organized. You always know who owns what, how to contact them, and where the resource is. Plus, it makes billing reports way easier to understand.

That's it! Pretty straightforward.


###############################################################################
# AWS CLOUD SECURITY / CTF CHEAT SHEET
# Platforms: TryHackMe | HackTheBox | HackSmarter | OffSec | CloudGoat
# Purpose: AWS enumeration, misconfiguration discovery, privilege analysis,
#          credential auditing, cloud exploitation and post-exploitation labs.
#
# Save as: aws-ctf-cheatsheet.ini
# Note: This is a Bash command reference with INI-style section organization.
###############################################################################

# CLOUD ATTACK CATEGORIES 

Cloud attack categories you should recognize in CTFs
Category	What to investigate
IAM privilege escalation	Excessive permissions, PassRole, trust policies
S3 attacks	Public buckets, exposed files, weak bucket policies
SSRF to cloud metadata	IMDS exposure and metadata protections
Lambda exploitation	Weak execution roles, exposed environment configuration
Secrets exposure	Secrets Manager, SSM, Git history
Cross-account access	Trust relationships, AssumeRole
EC2 exploitation	Instance profiles, security groups, user data
Container attacks	ECR, ECS, EKS, Kubernetes RBAC
Serverless attacks	API Gateway, Lambda integrations
Cloud persistence	IAM credentials, roles and resource policies
Logging weaknesses	CloudTrail and CloudWatch coverage
Infrastructure misconfiguration	Terraform and CloudFormation



###############################################################################
# 00. REUSABLE VARIABLES
###############################################################################

# AWS profile to use
export AWS_PROFILE=default

# AWS region
export AWS_DEFAULT_REGION=us-east-1

# Target account ID
export ACCOUNT_ID=123456789012

# Target S3 bucket
export BUCKET=target-bucket

# Target EC2 instance
export INSTANCE_ID=i-0123456789abcdef0

# Target IAM role
export ROLE_NAME=target-role

# Target IAM user
export IAM_USER=target-user

# Target Lambda function
export FUNCTION_NAME=target-function

# Target AWS region (alternative variable)
export REGION=us-east-1

# Target AWS account alias
export AWS_ACCOUNT=target-account

# Target domain
export DOMAIN=example.com


###############################################################################
# 01. INSTALLATION AND SETUP
###############################################################################

# Install AWS CLI v2 (use the official installation package for your OS)
# https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

# Check AWS CLI installation
aws --version

# Check Python version
python3 --version

# Install common Python packages
python3 -m pip install boto3 botocore requests

# Install AWS CLI completion (Bash)
complete -C aws_completer aws

# Show AWS CLI help
aws help

# Show help for a particular service
aws s3 help

# Show help for a specific operation
aws iam list-users help

# List all available AWS services in the CLI
aws help

# List AWS CLI configuration
aws configure list

# Display current AWS configuration file
cat ~/.aws/config

# Display stored AWS credentials file
# Do not expose these files or their contents in shared reports.
cat ~/.aws/credentials

# Check AWS CLI environment variables
env | grep '^AWS_'

# Check installed AWS CLI version
aws --version


###############################################################################
# 02. AWS AUTHENTICATION AND CREDENTIALS
###############################################################################

# Configure AWS access credentials interactively
aws configure

# Configure a named AWS profile
aws configure --profile lab

# Configure access key
aws configure set aws_access_key_id YOUR_ACCESS_KEY --profile lab

# Configure secret access key
aws configure set aws_secret_access_key YOUR_SECRET_KEY --profile lab

# Configure default region
aws configure set region us-east-1 --profile lab

# Configure output format
aws configure set output json --profile lab

# List configured profiles
aws configure list-profiles

# Use a particular profile
export AWS_PROFILE=lab

# Run a command with a specific profile
aws sts get-caller-identity --profile lab

# Run a command with a specific region
aws s3 ls --region us-east-1

# Authenticate using an AWS IAM Identity Center profile
aws configure sso

# Login to an SSO session
aws sso login --profile lab-sso

# Check SSO session
aws sts get-caller-identity --profile lab-sso

# Remove cached SSO login
aws sso logout --profile lab-sso

# Assume an IAM role using STS
aws sts assume-role \
    --role-arn arn:aws:iam::ACCOUNT_ID:role/ROLE_NAME \
    --role-session-name ctf-session

# Get caller identity
aws sts get-caller-identity

# Display current account ID, ARN and user ID
aws sts get-caller-identity --output json

# Check whether credentials are valid
aws sts get-caller-identity 2>&1


###############################################################################
# 03. AWS ENUMERATION - GENERAL DISCOVERY
###############################################################################

# Identify the currently authenticated AWS identity
aws sts get-caller-identity

# Get current account ID
aws sts get-caller-identity --query Account --output text

# Get current IAM ARN
aws sts get-caller-identity --query Arn --output text

# Get current user ID
aws sts get-caller-identity --query UserId --output text

# List available AWS regions
aws ec2 describe-regions --all-regions

# List only enabled regions
aws ec2 describe-regions \
    --query 'Regions[].RegionName' \
    --output table

# Get account alias
aws iam list-account-aliases

# Get account authorization details
aws iam get-account-authorization-details

# Get account summary
aws iam get-account-summary

# List account-level public access block settings for S3
aws s3control get-public-access-block \
    --account-id $ACCOUNT_ID

# List resources in current region using Resource Groups Tagging API
aws resourcegroupstaggingapi get-resources

# List supported AWS services
aws help


###############################################################################
# 04. IAM ENUMERATION - USERS
###############################################################################

# List all IAM users
aws iam list-users

# List IAM usernames only
aws iam list-users \
    --query 'Users[].UserName' \
    --output table

# Get details of a particular user
aws iam get-user --user-name $IAM_USER

# List user access keys (metadata only)
aws iam list-access-keys --user-name $IAM_USER

# List access key last-used information
aws iam get-access-key-last-used \
    --access-key-id ACCESS_KEY_ID

# List groups a user belongs to
aws iam list-groups-for-user --user-name $IAM_USER

# List policies directly attached to a user
aws iam list-attached-user-policies --user-name $IAM_USER

# List inline policies attached to a user
aws iam list-user-policies --user-name $IAM_USER

# Retrieve an inline user policy
aws iam get-user-policy \
    --user-name $IAM_USER \
    --policy-name POLICY_NAME

# List user signing certificates
aws iam list-signing-certificates --user-name $IAM_USER

# List SSH public keys associated with an IAM user
aws iam list-ssh-public-keys --user-name $IAM_USER

# List service-specific credentials
aws iam list-service-specific-credentials --user-name $IAM_USER

# List MFA devices associated with a user
aws iam list-mfa-devices --user-name $IAM_USER

# List login profile information
aws iam get-login-profile --user-name $IAM_USER


###############################################################################
# 05. IAM ENUMERATION - GROUPS
###############################################################################

# List all IAM groups
aws iam list-groups

# Get group details
aws iam get-group --group-name GROUP_NAME

# List users belonging to a group
aws iam get-group --group-name GROUP_NAME \
    --query 'Users[].UserName'

# List managed policies attached to a group
aws iam list-attached-group-policies \
    --group-name GROUP_NAME

# List inline policies attached to a group
aws iam list-group-policies --group-name GROUP_NAME

# Retrieve an inline group policy
aws iam get-group-policy \
    --group-name GROUP_NAME \
    --policy-name POLICY_NAME


###############################################################################
# 06. IAM ENUMERATION - ROLES
###############################################################################

# List all IAM roles
aws iam list-roles

# List role names
aws iam list-roles \
    --query 'Roles[].RoleName' \
    --output table

# Get details of a specific role
aws iam get-role --role-name $ROLE_NAME

# Display role trust policy
aws iam get-role \
    --role-name $ROLE_NAME \
    --query 'Role.AssumeRolePolicyDocument'

# List attached managed policies
aws iam list-attached-role-policies \
    --role-name $ROLE_NAME

# List inline role policies
aws iam list-role-policies --role-name $ROLE_NAME

# Retrieve a specific inline policy
aws iam get-role-policy \
    --role-name $ROLE_NAME \
    --policy-name POLICY_NAME

# List instance profiles associated with a role
aws iam list-instance-profiles-for-role \
    --role-name $ROLE_NAME

# List all instance profiles
aws iam list-instance-profiles

# Find roles with interesting trust relationships
aws iam list-roles \
    --query 'Roles[].[RoleName,AssumeRolePolicyDocument]' \
    --output json


###############################################################################
# 07. IAM POLICIES AND PERMISSIONS
###############################################################################

# List all managed IAM policies
aws iam list-policies --scope All

# List customer-managed policies
aws iam list-policies --scope Local

# List AWS-managed policies
aws iam list-policies --scope AWS

# Get policy metadata
aws iam get-policy --policy-arn POLICY_ARN

# Get policy version information
aws iam get-policy-version \
    --policy-arn POLICY_ARN \
    --version-id v1

# List available policy versions
aws iam list-policy-versions --policy-arn POLICY_ARN

# Get default policy version
aws iam get-policy \
    --policy-arn POLICY_ARN \
    --query 'Policy.DefaultVersionId'

# List entities attached to a managed policy
aws iam list-entities-for-policy --policy-arn POLICY_ARN

# Get all account authorization details
aws iam get-account-authorization-details

# List service last-accessed information for a role
aws iam generate-service-last-accessed-details \
    --arn ROLE_ARN

# Check the status of a generated service-access report
aws iam get-service-last-accessed-details \
    --job-id JOB_ID

# Simulate whether an identity can perform an action
aws iam simulate-principal-policy \
    --policy-source-arn USER_OR_ROLE_ARN \
    --action-names s3:ListBucket

# Simulate multiple actions
aws iam simulate-principal-policy \
    --policy-source-arn USER_OR_ROLE_ARN \
    --action-names s3:ListBucket s3:GetObject iam:ListUsers

# Simulate resource-level access
aws iam simulate-principal-policy \
    --policy-source-arn USER_OR_ROLE_ARN \
    --action-names s3:GetObject \
    --resource-arns arn:aws:s3:::BUCKET_NAME/*

# Simulate a resource policy
aws iam simulate-custom-policy \
    --policy-input-list file://policy.json \
    --action-names s3:GetObject

# Check account password policy
aws iam get-account-password-policy

# List virtual MFA devices
aws iam list-virtual-mfa-devices


###############################################################################
# 08. IAM PRIVILEGE ESCALATION RESEARCH
###############################################################################

# Enumerate permissions that may enable privilege escalation.
# Look for dangerous permissions and combinations, not just AdministratorAccess.
#
# iam:CreatePolicyVersion
# iam:SetDefaultPolicyVersion
# iam:AttachUserPolicy
# iam:AttachRolePolicy
# iam:PutUserPolicy
# iam:PutRolePolicy
# iam:CreateAccessKey
# iam:UpdateAssumeRolePolicy
# iam:PassRole
# iam:CreateLoginProfile
# iam:UpdateLoginProfile
# iam:AddUserToGroup
# iam:CreatePolicy
# iam:CreateRole
# iam:CreateInstanceProfile
# iam:AddRoleToInstanceProfile
# lambda:UpdateFunctionCode
# lambda:CreateFunction
# ec2:RunInstances
# ssm:SendCommand

# Check whether an identity has IAM policy administration permissions
aws iam simulate-principal-policy \
    --policy-source-arn USER_OR_ROLE_ARN \
    --action-names \
    iam:CreatePolicyVersion \
    iam:SetDefaultPolicyVersion \
    iam:AttachUserPolicy \
    iam:PutUserPolicy \
    iam:CreateAccessKey

# Check permissions related to role assumption
aws iam simulate-principal-policy \
    --policy-source-arn USER_OR_ROLE_ARN \
    --action-names sts:AssumeRole \
    --resource-arns ROLE_ARN

# Check PassRole permissions
aws iam simulate-principal-policy \
    --policy-source-arn USER_OR_ROLE_ARN \
    --action-names iam:PassRole \
    --resource-arns ROLE_ARN

# Inspect the trust relationship of a role
aws iam get-role --role-name $ROLE_NAME

# Inspect the role's attached policies
aws iam list-attached-role-policies --role-name $ROLE_NAME

# Inspect the role's inline policies
aws iam list-role-policies --role-name $ROLE_NAME

# IMPORTANT:
# A permission alone does not always establish an exploitable path.
# Check resource policies, trust policies, conditions and service constraints.


###############################################################################
# 09. S3 BUCKET ENUMERATION
###############################################################################

# List all buckets
aws s3 ls

# List buckets using the S3 API
aws s3api list-buckets

# List bucket names only
aws s3api list-buckets \
    --query 'Buckets[].Name' \
    --output table

# Get bucket location
aws s3api get-bucket-location --bucket $BUCKET

# List objects in a bucket
aws s3 ls s3://$BUCKET/

# Recursively list bucket contents
aws s3 ls s3://$BUCKET/ --recursive

# List objects using S3 API
aws s3api list-objects-v2 --bucket $BUCKET

# List objects and their sizes
aws s3api list-objects-v2 \
    --bucket $BUCKET \
    --query 'Contents[].[Key,Size]' \
    --output table

# List object versions
aws s3api list-object-versions --bucket $BUCKET

# Get bucket ACL
aws s3api get-bucket-acl --bucket $BUCKET

# Get bucket policy
aws s3api get-bucket-policy --bucket $BUCKET

# Get bucket policy status
aws s3api get-bucket-policy-status --bucket $BUCKET

# Get bucket public access block configuration
aws s3api get-public-access-block --bucket $BUCKET

# Get bucket encryption configuration
aws s3api get-bucket-encryption --bucket $BUCKET

# Get bucket versioning configuration
aws s3api get-bucket-versioning --bucket $BUCKET

# Get bucket logging configuration
aws s3api get-bucket-logging --bucket $BUCKET

# Get bucket website configuration
aws s3api get-bucket-website --bucket $BUCKET

# Get bucket lifecycle configuration
aws s3api get-bucket-lifecycle-configuration --bucket $BUCKET

# Get bucket CORS configuration
aws s3api get-bucket-cors --bucket $BUCKET

# Get bucket replication configuration
aws s3api get-bucket-replication --bucket $BUCKET

# Get bucket ownership controls
aws s3api get-bucket-ownership-controls --bucket $BUCKET

# Get object ACL
aws s3api get-object-acl \
    --bucket $BUCKET \
    --key OBJECT_KEY

# Get object metadata without downloading it
aws s3api head-object \
    --bucket $BUCKET \
    --key OBJECT_KEY

# Download an individual object
aws s3 cp s3://$BUCKET/OBJECT_KEY .

# Download an entire bucket (only when authorized)
aws s3 sync s3://$BUCKET/ ./bucket-download/

# Copy an object to a local directory
aws s3 cp s3://$BUCKET/file.txt ./file.txt

# Identify potentially interesting file extensions in downloaded content
find ./bucket-download -type f \
    | grep -Ei '\.(env|pem|key|json|yaml|yml|txt|conf|config|bak|sql|zip)$'

# Inspect an S3 bucket's access policy
aws s3api get-bucket-policy \
    --bucket $BUCKET \
    --query Policy \
    --output text

# Check if an object is accessible to the current identity
aws s3api get-object \
    --bucket $BUCKET \
    --key OBJECT_KEY \
    /tmp/object-output

# IMPORTANT:
# S3 access can be controlled by IAM policies, bucket policies, ACLs,
# access points, SCPs, VPC endpoint policies and public access blocks.


###############################################################################
# 10. S3 ACCESS POINTS AND OBJECT STORAGE
###############################################################################

# List S3 access points
aws s3control list-access-points --account-id $ACCOUNT_ID

# Get an access point
aws s3control get-access-point \
    --account-id $ACCOUNT_ID \
    --name ACCESS_POINT_NAME

# Get access point policy
aws s3control get-access-point-policy \
    --account-id $ACCOUNT_ID \
    --name ACCESS_POINT_NAME

# List S3 Multi-Region Access Points
aws s3control list-multi-region-access-points \
    --account-id $ACCOUNT_ID

# List S3 Storage Lens configurations
aws s3control list-storage-lens-configurations \
    --account-id $ACCOUNT_ID

# Check S3 bucket public access restrictions at account level
aws s3control get-public-access-block \
    --account-id $ACCOUNT_ID


###############################################################################
# 11. EC2 ENUMERATION
###############################################################################

# List EC2 instances
aws ec2 describe-instances

# List instance IDs
aws ec2 describe-instances \
    --query 'Reservations[].Instances[].InstanceId' \
    --output table

# Get instance information
aws ec2 describe-instances \
    --instance-ids $INSTANCE_ID

# List running instances
aws ec2 describe-instances \
    --filters Name=instance-state-name,Values=running

# List stopped instances
aws ec2 describe-instances \
    --filters Name=instance-state-name,Values=stopped

# List security groups
aws ec2 describe-security-groups

# List security groups and ingress rules
aws ec2 describe-security-groups \
    --query 'SecurityGroups[].[GroupId,GroupName,IpPermissions]'

# List network interfaces
aws ec2 describe-network-interfaces

# List Elastic IP addresses
aws ec2 describe-addresses

# List key pairs
aws ec2 describe-key-pairs

# List VPCs
aws ec2 describe-vpcs

# List subnets
aws ec2 describe-subnets

# List route tables
aws ec2 describe-route-tables

# List internet gateways
aws ec2 describe-internet-gateways

# List NAT gateways
aws ec2 describe-nat-gateways

# List network ACLs
aws ec2 describe-network-acls

# List snapshots
aws ec2 describe-snapshots --owner-ids self

# List volumes
aws ec2 describe-volumes

# List AMIs owned by the current account
aws ec2 describe-images --owners self

# List EC2 instance tags
aws ec2 describe-tags

# List instance metadata options
aws ec2 describe-instances \
    --query 'Reservations[].Instances[].[InstanceId,MetadataOptions]'

# Inspect EC2 user data configuration
aws ec2 describe-instance-attribute \
    --instance-id $INSTANCE_ID \
    --attribute userData

# List launch templates
aws ec2 describe-launch-templates

# List EC2 instance profiles through IAM
aws iam list-instance-profiles


###############################################################################
# 12. EC2 SECURITY GROUP AND NETWORK ANALYSIS
###############################################################################

# Inspect security group rules
aws ec2 describe-security-groups \
    --group-ids sg-xxxxxxxx

# Find security groups allowing SSH from anywhere
aws ec2 describe-security-groups \
    --filters Name=ip-permission.from-port,Values=22

# Find rules allowing unrestricted IPv4 access
aws ec2 describe-security-groups \
    --query 'SecurityGroups[?IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]]'

# Find unrestricted IPv6 rules
aws ec2 describe-security-groups \
    --query 'SecurityGroups[?IpPermissions[?Ipv6Ranges[?CidrIpv6==`::/0`]]]'

# Inspect VPC endpoints
aws ec2 describe-vpc-endpoints

# Inspect VPC peering connections
aws ec2 describe-vpc-peering-connections

# Inspect transit gateways
aws ec2 describe-transit-gateways

# Inspect transit gateway attachments
aws ec2 describe-transit-gateway-attachments

# Inspect EC2 instance metadata options
aws ec2 describe-instances \
    --query 'Reservations[].Instances[].[InstanceId,MetadataOptions.HttpTokens,MetadataOptions.HttpEndpoint]'


###############################################################################
# 13. EC2 INSTANCE METADATA SERVICE (IMDS)
###############################################################################

# IMDS is available from within EC2 instances.
# In an authorized lab, inspect whether the metadata endpoint is reachable.

# Check IMDSv1 accessibility
curl -sS http://169.254.169.254/latest/meta-data/

# Request an IMDSv2 session token
TOKEN=$(curl -sS -X PUT \
    "http://169.254.169.254/latest/api/token" \
    -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

# Check instance metadata using IMDSv2
curl -sS \
    -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/

# Retrieve instance identity document
curl -sS \
    -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/dynamic/instance-identity/document

# Retrieve instance hostname
curl -sS \
    -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/hostname

# Retrieve instance ID
curl -sS \
    -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/instance-id

# Retrieve availability zone
curl -sS \
    -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/placement/availability-zone

# Check IAM role names exposed through instance metadata
curl -sS \
    -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/iam/security-credentials/

# In an authorized lab, inspect the attached role's credential response.
# Treat returned temporary credentials as secrets; never print or share them.
#
# IMPORTANT:
# IMDSv2 requires a token. SSRF vulnerabilities do not automatically
# guarantee access to IMDS, particularly when request methods or headers
# cannot be controlled.


###############################################################################
# 14. AWS STS - SECURITY TOKEN SERVICE
###############################################################################

# Identify current caller
aws sts get-caller-identity

# Assume another IAM role
aws sts assume-role \
    --role-arn arn:aws:iam::ACCOUNT_ID:role/ROLE_NAME \
    --role-session-name ctf-session

# Assume role with an external ID
aws sts assume-role \
    --role-arn ROLE_ARN \
    --role-session-name ctf-session \
    --external-id EXTERNAL_ID

# Assume role with a source identity
aws sts assume-role \
    --role-arn ROLE_ARN \
    --role-session-name ctf-session \
    --source-identity ctf-user

# Inspect role trust policy
aws iam get-role --role-name $ROLE_NAME

# Get federated caller identity
aws sts get-caller-identity

# Decode an AWS authorization failure message when permitted
aws sts decode-authorization-message \
    --encoded-message ENCODED_MESSAGE

# Get session credentials through AssumeRole
# Use a protected temporary credentials workflow rather than exposing secrets.
# Session tokens must accompany temporary access and secret keys.


###############################################################################
# 15. AWS LAMBDA ENUMERATION
###############################################################################

# List Lambda functions
aws lambda list-functions

# List function names
aws lambda list-functions \
    --query 'Functions[].FunctionName' \
    --output table

# Get Lambda function details
aws lambda get-function --function-name $FUNCTION_NAME

# Get Lambda configuration
aws lambda get-function-configuration \
    --function-name $FUNCTION_NAME

# Get Lambda resource-based policy
aws lambda get-policy --function-name $FUNCTION_NAME

# List Lambda versions
aws lambda list-versions-by-function \
    --function-name $FUNCTION_NAME

# List Lambda aliases
aws lambda list-aliases \
    --function-name $FUNCTION_NAME

# List Lambda event source mappings
aws lambda list-event-source-mappings \
    --function-name $FUNCTION_NAME

# List Lambda layers
aws lambda list-layers

# List event source mappings
aws lambda list-event-source-mappings

# Inspect function environment variable configuration
# Handle any returned values as potentially sensitive.
aws lambda get-function-configuration \
    --function-name $FUNCTION_NAME \
    --query Environment

# Inspect Lambda execution role
aws lambda get-function-configuration \
    --function-name $FUNCTION_NAME \
    --query Role

# Download Lambda deployment package in an authorized lab
aws lambda get-function \
    --function-name $FUNCTION_NAME \
    --query 'Code.Location' \
    --output text

# Inspect Lambda concurrency
aws lambda get-function-concurrency \
    --function-name $FUNCTION_NAME


###############################################################################
# 16. API GATEWAY ENUMERATION
###############################################################################

# List REST APIs
aws apigateway get-rest-apis

# List API Gateway V2 APIs
aws apigatewayv2 get-apis

# List API resources
aws apigateway get-resources \
    --rest-api-id API_ID

# List API stages
aws apigateway get-stages \
    --rest-api-id API_ID

# Get REST API details
aws apigateway get-rest-api \
    --rest-api-id API_ID

# Get API Gateway resource policy
aws apigateway get-resource-policy \
    --rest-api-id API_ID

# List API Gateway V2 integrations
aws apigatewayv2 get-integrations \
    --api-id API_ID

# List API Gateway V2 routes
aws apigatewayv2 get-routes \
    --api-id API_ID

# Get API Gateway V2 stage information
aws apigatewayv2 get-stages --api-id API_ID

# List API Gateway authorizers
aws apigateway get-authorizers \
    --rest-api-id API_ID

# Check API Gateway domain names
aws apigateway get-domain-names


###############################################################################
# 17. SECRETS MANAGER
###############################################################################

# List secrets
aws secretsmanager list-secrets

# List secret names
aws secretsmanager list-secrets \
    --query 'SecretList[].Name' \
    --output table

# Describe a secret
aws secretsmanager describe-secret \
    --secret-id SECRET_NAME

# Get secret metadata
aws secretsmanager describe-secret \
    --secret-id SECRET_NAME

# Retrieve a secret value in an authorized lab
# WARNING: This may reveal credentials or API keys.
aws secretsmanager get-secret-value \
    --secret-id SECRET_NAME

# List secret versions
aws secretsmanager list-secret-version-ids \
    --secret-id SECRET_NAME

# List secrets filtered by name
aws secretsmanager list-secrets \
    --filters Key=name,Values=SECRET_NAME

# List secrets replicated across regions
aws secretsmanager list-secrets \
    --query 'SecretList[].[Name,ReplicationStatus]'


###############################################################################
# 18. SYSTEMS MANAGER - SSM
###############################################################################

# List managed instances
aws ssm describe-instance-information

# List SSM parameters
aws ssm describe-parameters

# List parameter names
aws ssm describe-parameters \
    --query 'Parameters[].Name' \
    --output table

# Get parameter metadata
aws ssm get-parameter \
    --name PARAMETER_NAME

# Retrieve a parameter value in an authorized lab
aws ssm get-parameter \
    --name PARAMETER_NAME \
    --with-decryption

# Get multiple parameters
aws ssm get-parameters \
    --names PARAMETER_NAME_1 PARAMETER_NAME_2

# Get parameters by path
aws ssm get-parameters-by-path \
    --path / \
    --recursive

# Get encrypted parameters by path in an authorized lab
aws ssm get-parameters-by-path \
    --path / \
    --recursive \
    --with-decryption

# List available SSM documents
aws ssm list-documents

# Describe an SSM document
aws ssm describe-document \
    --name DOCUMENT_NAME

# List SSM associations
aws ssm list-associations

# List SSM command invocations
aws ssm list-command-invocations

# List SSM patch baselines
aws ssm describe-patch-baselines


###############################################################################
# 19. KMS - KEY MANAGEMENT SERVICE
###############################################################################

# List KMS keys
aws kms list-keys

# List key aliases
aws kms list-aliases

# Describe a KMS key
aws kms describe-key --key-id KEY_ID

# Get key policy
aws kms get-key-policy \
    --key-id KEY_ID \
    --policy-name default

# List key policy names
aws kms list-key-policies --key-id KEY_ID

# List KMS grants
aws kms list-grants --key-id KEY_ID

# List key rotation status
aws kms get-key-rotation-status --key-id KEY_ID

# List imported key material information
aws kms describe-key --key-id KEY_ID

# Check whether a key is enabled
aws kms describe-key \
    --key-id KEY_ID \
    --query 'KeyMetadata.Enabled'

# Inspect KMS aliases for interesting naming conventions
aws kms list-aliases \
    --query 'Aliases[].[AliasName,TargetKeyId]'


###############################################################################
# 20. ECR - ELASTIC CONTAINER REGISTRY
###############################################################################

# List ECR repositories
aws ecr describe-repositories

# List repository names
aws ecr describe-repositories \
    --query 'repositories[].repositoryName' \
    --output table

# Describe a repository
aws ecr describe-repositories \
    --repository-names REPOSITORY_NAME

# List images in a repository
aws ecr list-images \
    --repository-name REPOSITORY_NAME

# Describe images
aws ecr describe-images \
    --repository-name REPOSITORY_NAME

# Get repository policy
aws ecr get-repository-policy \
    --repository-name REPOSITORY_NAME

# Get ECR registry scanning configuration
aws ecr get-registry-scanning-configuration

# Get ECR authorization token
# Handle the token securely.
aws ecr get-authorization-token

# List public ECR repositories
aws ecr-public describe-repositories \
    --region us-east-1

# List image tags
aws ecr describe-images \
    --repository-name REPOSITORY_NAME \
    --query 'imageDetails[].imageTags[]'


###############################################################################
# 21. ECS - ELASTIC CONTAINER SERVICE
###############################################################################

# List ECS clusters
aws ecs list-clusters

# Describe ECS clusters
aws ecs describe-clusters --clusters CLUSTER_NAME

# List services
aws ecs list-services --cluster CLUSTER_NAME

# Describe ECS services
aws ecs describe-services \
    --cluster CLUSTER_NAME \
    --services SERVICE_NAME

# List task definitions
aws ecs list-task-definitions

# Describe task definition
aws ecs describe-task-definition \
    --task-definition TASK_DEFINITION

# List tasks
aws ecs list-tasks --cluster CLUSTER_NAME

# Describe running tasks
aws ecs describe-tasks \
    --cluster CLUSTER_NAME \
    --tasks TASK_ID

# List container instances
aws ecs list-container-instances \
    --cluster CLUSTER_NAME

# Describe container instances
aws ecs describe-container-instances \
    --cluster CLUSTER_NAME \
    --container-instances CONTAINER_INSTANCE_ID

# Inspect ECS task execution roles and task roles
aws ecs describe-task-definition \
    --task-definition TASK_DEFINITION \
    --query 'taskDefinition.[taskRoleArn,executionRoleArn]'


###############################################################################
# 22. EKS - ELASTIC KUBERNETES SERVICE
###############################################################################

# List EKS clusters
aws eks list-clusters

# Describe an EKS cluster
aws eks describe-cluster --name CLUSTER_NAME

# List EKS node groups
aws eks list-nodegroups --cluster-name CLUSTER_NAME

# Describe node group
aws eks describe-nodegroup \
    --cluster-name CLUSTER_NAME \
    --nodegroup-name NODEGROUP_NAME

# List EKS Fargate profiles
aws eks list-fargate-profiles --cluster-name CLUSTER_NAME

# Get EKS cluster endpoint
aws eks describe-cluster \
    --name CLUSTER_NAME \
    --query 'cluster.endpoint'

# Update local Kubernetes configuration
aws eks update-kubeconfig --name CLUSTER_NAME

# List Kubernetes contexts
kubectl config get-contexts

# Display current context
kubectl config current-context

# List Kubernetes nodes
kubectl get nodes

# List pods across all namespaces
kubectl get pods -A

# List services across namespaces
kubectl get services -A

# List namespaces
kubectl get namespaces

# List secrets across namespaces
# Requires appropriate Kubernetes authorization.
kubectl get secrets -A

# Describe a pod
kubectl describe pod POD_NAME -n NAMESPACE

# Get service accounts
kubectl get serviceaccounts -A

# List roles and cluster roles
kubectl get roles,clusterroles -A

# List role bindings and cluster role bindings
kubectl get rolebindings,clusterrolebindings -A

# Inspect RBAC permissions
kubectl auth can-i --list

# Test a specific permission
kubectl auth can-i get secrets --all-namespaces

# Inspect Kubernetes service account configuration
kubectl describe serviceaccount SERVICE_ACCOUNT -n NAMESPACE


###############################################################################
# 23. CLOUDTRAIL - AUDIT LOGGING
###############################################################################

# List CloudTrail trails
aws cloudtrail describe-trails

# List trail names
aws cloudtrail describe-trails \
    --query 'trailList[].Name'

# Get trail status
aws cloudtrail get-trail-status \
    --name TRAIL_NAME

# List recent management events
aws cloudtrail lookup-events

# Search events by username
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=Username,AttributeValue=USERNAME

# Search events by event name
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin

# Search events by resource name
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=ResourceName,AttributeValue=RESOURCE_NAME

# Get event history for a specific time period
aws cloudtrail lookup-events \
    --start-time 2026-01-01T00:00:00Z \
    --end-time 2026-01-02T00:00:00Z

# List event data stores
aws cloudtrail list-event-data-stores

# Get event selectors
aws cloudtrail get-event-selectors \
    --trail-name TRAIL_NAME

# Inspect advanced event selectors
aws cloudtrail get-event-selectors \
    --trail-name TRAIL_NAME


###############################################################################
# 24. CLOUDWATCH - LOGS AND MONITORING
###############################################################################

# List CloudWatch log groups
aws logs describe-log-groups

# List log streams
aws logs describe-log-streams \
    --log-group-name LOG_GROUP_NAME

# Get log events
aws logs get-log-events \
    --log-group-name LOG_GROUP_NAME \
    --log-stream-name LOG_STREAM_NAME

# Search log events
aws logs filter-log-events \
    --log-group-name LOG_GROUP_NAME \
    --filter-pattern "ERROR"

# Search for access denied messages
aws logs filter-log-events \
    --log-group-name LOG_GROUP_NAME \
    --filter-pattern "AccessDenied"

# List CloudWatch alarms
aws cloudwatch describe-alarms

# List metrics
aws cloudwatch list-metrics

# Get metric statistics
aws cloudwatch get-metric-statistics \
    --namespace AWS/EC2 \
    --metric-name CPUUtilization \
    --dimensions Name=InstanceId,Value=$INSTANCE_ID \
    --start-time 2026-01-01T00:00:00Z \
    --end-time 2026-01-02T00:00:00Z \
    --period 3600 \
    --statistics Average


###############################################################################
# 25. CLOUD FORMATION
###############################################################################

# List CloudFormation stacks
aws cloudformation list-stacks

# List active stacks
aws cloudformation list-stacks \
    --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE

# Describe stack
aws cloudformation describe-stacks \
    --stack-name STACK_NAME

# List stack resources
aws cloudformation list-stack-resources \
    --stack-name STACK_NAME

# Describe individual stack resource
aws cloudformation describe-stack-resource \
    --stack-name STACK_NAME \
    --logical-resource-id RESOURCE_ID

# Get stack template
aws cloudformation get-template \
    --stack-name STACK_NAME

# List stack events
aws cloudformation describe-stack-events \
    --stack-name STACK_NAME

# List change sets
aws cloudformation list-change-sets \
    --stack-name STACK_NAME


###############################################################################
# 26. AWS RDS - DATABASE ENUMERATION
###############################################################################

# List database instances
aws rds describe-db-instances

# List database clusters
aws rds describe-db-clusters

# Describe a particular database
aws rds describe-db-instances \
    --db-instance-identifier DB_INSTANCE

# List database snapshots
aws rds describe-db-snapshots

# List database subnet groups
aws rds describe-db-subnet-groups

# List database security groups
aws rds describe-db-security-groups

# List database parameter groups
aws rds describe-db-parameter-groups

# List database option groups
aws rds describe-option-groups

# List database proxies
aws rds describe-db-proxies

# List RDS events
aws rds describe-events

# Inspect publicly accessible database settings
aws rds describe-db-instances \
    --query 'DBInstances[].[DBInstanceIdentifier,PubliclyAccessible,Endpoint.Address,Engine]'


###############################################################################
# 27. AWS DYNAMODB
###############################################################################

# List DynamoDB tables
aws dynamodb list-tables

# Describe a table
aws dynamodb describe-table --table-name TABLE_NAME

# List table names
aws dynamodb list-tables \
    --query 'TableNames[]'

# List global tables
aws dynamodb list-global-tables

# List backups
aws dynamodb list-backups

# List exports
aws dynamodb list-exports

# List streams
aws dynamodb list-streams \
    --table-name TABLE_NAME

# Inspect table policy
aws dynamodb get-resource-policy \
    --resource-arn TABLE_ARN

# Scan a table in an authorized lab
# Be careful: scanning can retrieve a large amount of data.
aws dynamodb scan --table-name TABLE_NAME

# Query a table using its primary key
aws dynamodb query \
    --table-name TABLE_NAME \
    --key-condition-expression "id = :id" \
    --expression-attribute-values '{":id":{"S":"VALUE"}}'


###############################################################################
# 28. AWS COGNITO
###############################################################################

# List Cognito user pools
aws cognito-idp list-user-pools --max-results 60

# Describe user pool
aws cognito-idp describe-user-pool \
    --user-pool-id USER_POOL_ID

# List users
aws cognito-idp list-users \
    --user-pool-id USER_POOL_ID

# List user pool clients
aws cognito-idp list-user-pool-clients \
    --user-pool-id USER_POOL_ID \
    --max-results 60

# Describe user pool client
aws cognito-idp describe-user-pool-client \
    --user-pool-id USER_POOL_ID \
    --client-id CLIENT_ID

# List identity pools
aws cognito-identity list-identity-pools \
    --max-results 60

# Describe identity pool
aws cognito-identity describe-identity-pool \
    --identity-pool-id IDENTITY_POOL_ID

# List identity pool roles
aws cognito-identity get-identity-pool-roles \
    --identity-pool-id IDENTITY_POOL_ID

# Inspect user pool domain configuration
aws cognito-idp describe-user-pool \
    --user-pool-id USER_POOL_ID


###############################################################################
# 29. AWS ORGANIZATIONS AND CROSS-ACCOUNT ENUMERATION
###############################################################################

# Describe organization
aws organizations describe-organization

# List accounts
aws organizations list-accounts

# List organizational units
aws organizations list-organizational-units-for-parent \
    --parent-id r-xxxxxxxx

# List roots
aws organizations list-roots

# List policies
aws organizations list-policies --filter SERVICE_CONTROL_POLICY

# List policies attached to a target
aws organizations list-policies-for-target \
    --target-id ACCOUNT_ID \
    --filter SERVICE_CONTROL_POLICY

# List SCPs attached to a root
aws organizations list-policies-for-target \
    --target-id ROOT_ID \
    --filter SERVICE_CONTROL_POLICY

# Describe a policy
aws organizations describe-policy \
    --policy-id POLICY_ID

# List accounts in an organization
aws organizations list-accounts \
    --query 'Accounts[].[Id,Name,Status]' \
    --output table


###############################################################################
# 30. AWS NETWORKING AND LOAD BALANCERS
###############################################################################

# List load balancers
aws elbv2 describe-load-balancers

# List target groups
aws elbv2 describe-target-groups

# List listeners
aws elbv2 describe-listeners \
    --load-balancer-arn LOAD_BALANCER_ARN

# List listener rules
aws elbv2 describe-rules \
    --listener-arn LISTENER_ARN

# Describe target health
aws elbv2 describe-target-health \
    --target-group-arn TARGET_GROUP_ARN

# List classic load balancers
aws elb describe-load-balancers

# List Route53 hosted zones
aws route53 list-hosted-zones

# List DNS records
aws route53 list-resource-record-sets \
    --hosted-zone-id HOSTED_ZONE_ID

# List VPC endpoints
aws ec2 describe-vpc-endpoints

# List VPC flow logs
aws ec2 describe-flow-logs

# List Network Firewall firewalls
aws network-firewall list-firewalls


###############################################################################
# 31. AWS CODE SERVICES AND CI/CD
###############################################################################

# List CodeCommit repositories
aws codecommit list-repositories

# Get repository details
aws codecommit get-repository \
    --repository-name REPOSITORY_NAME

# List CodeBuild projects
aws codebuild list-projects

# Describe CodeBuild projects
aws codebuild batch-get-projects \
    --names PROJECT_NAME

# List CodePipeline pipelines
aws codepipeline list-pipelines

# Get pipeline details
aws codepipeline get-pipeline \
    --name PIPELINE_NAME

# List pipeline executions
aws codepipeline list-pipeline-executions \
    --pipeline-name PIPELINE_NAME

# List CodeDeploy applications
aws deploy list-applications

# List CodeDeploy deployment groups
aws deploy list-deployment-groups \
    --application-name APPLICATION_NAME

# List CodeArtifact domains
aws codeartifact list-domains

# List CodeArtifact repositories
aws codeartifact list-repositories


###############################################################################
# 32. AWS WAF AND SECURITY SERVICES
###############################################################################

# List WAFv2 web ACLs
aws wafv2 list-web-acls --scope REGIONAL

# List CloudFront WAF ACLs
aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1

# Describe WAF web ACL
aws wafv2 get-web-acl \
    --name WEB_ACL_NAME \
    --scope REGIONAL \
    --id WEB_ACL_ID

# List GuardDuty detectors
aws guardduty list-detectors

# List GuardDuty findings
aws guardduty list-findings \
    --detector-id DETECTOR_ID

# Get GuardDuty findings
aws guardduty get-findings \
    --detector-id DETECTOR_ID \
    --finding-ids FINDING_ID

# List Security Hub findings
aws securityhub get-findings

# Describe Security Hub standards
aws securityhub get-enabled-standards

# List Inspector findings
aws inspector2 list-findings

# List Macie classifications
aws macie2 list-classification-jobs

# Get Macie account configuration
aws macie2 get-macie-session


###############################################################################
# 33. PACU - AWS EXPLOITATION FRAMEWORK
###############################################################################

# Pacu is an AWS exploitation framework used in authorized cloud assessments.
# https://github.com/RhinoSecurityLabs/pacu

# Launch Pacu
pacu

# Display available commands and modules
help

# Set the AWS keys interactively
set_keys

# Import AWS keys
import_keys

# Display current AWS session information
whoami

# List available Pacu modules
list

# Search modules
search iam

# Search S3-related modules
search s3

# Search EC2-related modules
search ec2

# Search Lambda modules
search lambda

# Enumerate IAM users, roles, groups and policies
run iam__enum_users_roles_policies_groups

# Enumerate IAM permissions
run iam__enum_permissions

# Scan IAM privilege escalation paths
run iam__privesc_scan

# Enumerate S3 buckets
run s3__enum

# Enumerate EC2 resources
run ec2__enum

# Enumerate Lambda resources
run lambda__enum

# Enumerate CloudTrail
run cloudtrail__enum

# Enumerate account information
run aws__enum_account

# Enumerate available regions
run aws__enum_account

# Display gathered Pacu data
data

# Display current session
sessions

# Save current session
save_session

# Exit Pacu
exit


###############################################################################
# 34. SCOUTSUITE - AWS SECURITY AUDITING
###############################################################################

# ScoutSuite performs multi-service cloud security assessments.
# https://github.com/nccgroup/ScoutSuite

# Install ScoutSuite
python3 -m pip install scoutsuite

# Check help
scout --help

# Run AWS assessment using default credentials
scout aws

# Run AWS assessment using a named profile
scout aws --profile lab

# Run assessment for a particular region
scout aws --profile lab --regions us-east-1

# Run assessment across selected regions
scout aws --profile lab --regions us-east-1 us-west-2

# Display all available arguments
scout aws --help

# ScoutSuite produces an HTML report.
# Open the generated report in a browser.


###############################################################################
# 35. PROWLER - CLOUD SECURITY AUDITING
###############################################################################

# Prowler is a cloud security assessment tool.
# https://github.com/prowler-cloud/prowler

# Install Prowler
python3 -m pip install prowler

# Display help
prowler --help

# Run AWS assessment
prowler aws

# Run assessment using a named profile
prowler aws --profile lab

# Run assessment for a particular region
prowler aws --region us-east-1

# Run a specific service assessment
prowler aws --services s3

# Assess IAM
prowler aws --services iam

# Assess EC2
prowler aws --services ec2

# Assess Lambda
prowler aws --services lambda

# Assess CloudTrail
prowler aws --services cloudtrail

# List available compliance frameworks and checks
prowler aws --list-compliance

# Generate JSON output
prowler aws --output-formats json

# Generate HTML output
prowler aws --output-formats html

# Display all options
prowler aws --help


###############################################################################
# 36. CLOUDFOX - AWS ENUMERATION
###############################################################################

# CloudFox is an AWS penetration testing enumeration tool.
# https://github.com/BishopFox/cloudfox

# Display help
cloudfox --help

# Display AWS command help
cloudfox aws --help

# Run broad AWS enumeration
cloudfox aws --profile lab all-checks

# Enumerate IAM information
cloudfox aws --profile lab iam

# Enumerate S3
cloudfox aws --profile lab s3

# Enumerate EC2
cloudfox aws --profile lab instances

# Enumerate Lambda
cloudfox aws --profile lab lambda

# Enumerate ECS
cloudfox aws --profile lab ecs

# Enumerate EKS
cloudfox aws --profile lab eks

# Enumerate secrets
cloudfox aws --profile lab secrets

# Enumerate CloudTrail
cloudfox aws --profile lab cloudtrail

# Enumerate public resources
cloudfox aws --profile lab public

# Show all available modules
cloudfox aws --help

# IMPORTANT:
# Module names can vary between CloudFox releases.
# Always verify with the installed version's help output.


###############################################################################
# 37. PMAPPER - IAM PRIVILEGE ESCALATION MAPPING
###############################################################################

# Principal Mapper maps AWS IAM permissions and privilege relationships.
# https://github.com/nccgroup/PMapper

# Install PMapper
python3 -m pip install principalmapper

# Display help
pmapper --help

# Set AWS profile
export AWS_PROFILE=lab

# Generate IAM account data graph
pmapper graph create

# Display graph information
pmapper graph

# Query effective permissions of an IAM principal
pmapper query "who can do iam:CreatePolicyVersion"

# Find principals capable of assuming a role
pmapper query "who can do sts:AssumeRole"

# Check whether a principal is effectively an administrator
pmapper query "who can do *"

# Display graph commands
pmapper graph --help

# Display query commands
pmapper query --help


###############################################################################
# 38. CLOUDSPLOITING / CLOUDSPLOITING-RELATED IAM ANALYSIS
###############################################################################

# Cloudsplaining analyzes IAM policies for security risks.
# https://github.com/salesforce/cloudsplaining

# Install Cloudsplaining
python3 -m pip install cloudsplaining

# Display help
cloudsplaining --help

# Download IAM account authorization details
aws iam get-account-authorization-details \
    --output json > iam-details.json

# Analyze downloaded IAM authorization details
cloudsplaining scan --input-file iam-details.json

# Display scan options
cloudsplaining scan --help

# Analyze a single policy document
# Save the policy as policy.json first.
cloudsplaining scan --input-file policy.json


###############################################################################
# 39. PARLIAMENT - IAM POLICY ANALYSIS
###############################################################################

# Parliament identifies suspicious or dangerous IAM policy configurations.
# https://github.com/duo-labs/parliament

# Install Parliament
python3 -m pip install parliament

# Display help
parliament --help

# Analyze an IAM policy
parliament --file policy.json

# Analyze a policy with verbose output
parliament --file policy.json --verbose

# Analyze policy JSON from an exported file
parliament --file iam-policy.json


###############################################################################
# 40. ENUMERATE-IAM
###############################################################################

# Enumerate-IAM helps assess AWS IAM permissions and discover possible
# privilege escalation paths.
# https://github.com/andresriancho/enumerate-iam

# Clone repository
git clone https://github.com/andresriancho/enumerate-iam.git

# Enter repository
cd enumerate-iam

# Display available options
python3 enumerate-iam.py --help

# IMPORTANT:
# Use the exact authentication and command syntax shown by the installed
# version's --help output. Avoid placing credentials in shell history.


###############################################################################
# 41. S3SCANNER AND BUCKET ENUMERATION TOOLS
###############################################################################

# S3Scanner searches for exposed S3 buckets.
# https://github.com/sa7mon/S3Scanner

# Clone repository
git clone https://github.com/sa7mon/S3Scanner.git

# Enter directory
cd S3Scanner

# Install dependencies
python3 -m pip install -r requirements.txt

# Display help
python3 s3scanner.py --help

# IMPORTANT:
# Scanner interfaces can change between versions.
# Use the installed help output for exact scan syntax.
# Only scan buckets and domains within your authorized lab scope.


###############################################################################
# 42. AWS RESOURCE ENUMERATION WITH BOTO3
###############################################################################

# Boto3 is the official AWS SDK for Python.
# It is useful when AWS CLI commands are insufficient or automation is needed.

# Install boto3
python3 -m pip install boto3

# Open Python interpreter
python3

# Import boto3
import boto3

# Create an AWS session
session = boto3.Session(profile_name="lab", region_name="us-east-1")

# Get STS identity
sts = session.client("sts")
print(sts.get_caller_identity())

# Enumerate S3 buckets
s3 = session.client("s3")
print(s3.list_buckets())

# Enumerate IAM users
iam = session.client("iam")
print(iam.list_users())

# Enumerate IAM roles
print(iam.list_roles())

# Enumerate EC2 instances
ec2 = session.client("ec2")
print(ec2.describe_instances())

# Enumerate Lambda functions
lambda_client = session.client("lambda")
print(lambda_client.list_functions())

# Enumerate Secrets Manager secrets
secrets = session.client("secretsmanager")
print(secrets.list_secrets())

# Exit Python
exit()


###############################################################################
# 43. AWS HTTP / DNS / NETWORK INVESTIGATION
###############################################################################

# Check whether an AWS service endpoint is reachable
curl -I https://s3.amazonaws.com

# Inspect an S3 bucket website endpoint in an authorized lab
curl -I http://BUCKET_NAME.s3-website-us-east-1.amazonaws.com

# Check an S3 virtual-hosted-style endpoint
curl -I https://BUCKET_NAME.s3.us-east-1.amazonaws.com

# Resolve an AWS service hostname
dig s3.amazonaws.com

# Check DNS records
dig example.com ANY

# Perform reverse DNS lookup
dig -x IP_ADDRESS

# Inspect HTTP response headers
curl -sSI https://TARGET_URL

# Inspect HTTP methods
curl -i -X OPTIONS https://TARGET_URL

# Retrieve response body
curl -s https://TARGET_URL

# Check TLS certificate information
openssl s_client -connect TARGET_URL:443 -servername TARGET_URL

# Check an HTTP endpoint using Nmap
nmap -sV -p 80,443 TARGET_IP

# Identify common AWS service endpoints
# s3.amazonaws.com
# sts.amazonaws.com
# iam.amazonaws.com
# ec2.amazonaws.com
# lambda.amazonaws.com
# secretsmanager.amazonaws.com
# dynamodb.amazonaws.com


###############################################################################
# 44. AWS CREDENTIAL AND CONFIGURATION DISCOVERY
###############################################################################

# Find common AWS configuration directories
ls -la ~/.aws/

# Inspect AWS configuration file
cat ~/.aws/config

# Inspect AWS credentials file
# Never paste real secrets into shared terminal output.
cat ~/.aws/credentials

# Search a lab directory for AWS configuration files
find . -type f \
    \( -name "credentials" -o -name "config" \) 2>/dev/null

# Search a lab directory for possible AWS configuration references
grep -RniE 'aws_access_key_id|aws_secret_access_key|AWS_PROFILE|AWS_REGION' \
    . 2>/dev/null

# Search for common AWS-related files
find . -type f \
    \( -iname "*.tf" -o -iname "*.tfvars" \
       -o -iname "*.yaml" -o -iname "*.yml" \
       -o -iname "*.json" -o -iname "*.env" \) 2>/dev/null

# Search environment variables for AWS configuration names
env | grep -Ei 'AWS_|AMAZON'

# Inspect Docker configuration for cloud-related settings
docker inspect CONTAINER_ID

# Search shell history for AWS CLI commands
grep -i 'aws ' ~/.bash_history 2>/dev/null


###############################################################################
# 45. TERRAFORM SECURITY ENUMERATION
###############################################################################

# Terraform is commonly encountered in cloud CTFs.
# https://developer.hashicorp.com/terraform

# Check Terraform version
terraform version

# Display Terraform help
terraform --help

# Initialize Terraform configuration
terraform init

# Validate Terraform configuration
terraform validate

# Format Terraform configuration
terraform fmt -recursive

# Show Terraform plan
terraform plan

# Show Terraform state
terraform show

# List resources in Terraform state
terraform state list

# Inspect a particular Terraform resource
terraform state show RESOURCE_ADDRESS

# Display Terraform outputs
terraform output

# Display sensitive output values only in authorized local labs
terraform output -json

# Search Terraform files for dangerous IAM configurations
grep -RniE 'Action.*\*|Resource.*\*|iam:PassRole|AdministratorAccess' \
    . --include="*.tf"

# Search Terraform for exposed secrets
grep -RniE 'access_key|secret_key|password|token' \
    . --include="*.tf" --include="*.tfvars"

# Run Checkov
checkov -d .

# Run Checkov against Terraform
checkov -d . --framework terraform

# Run Checkov against CloudFormation
checkov -d . --framework cloudformation

# Run tfsec
tfsec .

# Run Trivy configuration scan
trivy config .

# Run KICS
kics scan -p .

# IMPORTANT:
# Terraform state files may contain sensitive values.
# Treat terraform.tfstate as a confidential file.


###############################################################################
# 46. SECRET SCANNING AND SOURCE CODE ENUMERATION
###############################################################################

# Install Gitleaks
# https://github.com/gitleaks/gitleaks

# Scan current directory
gitleaks detect --source . --verbose

# Scan Git repository history
gitleaks git .

# Scan a particular directory
gitleaks detect --source ./project

# Install TruffleHog
# https://github.com/trufflesecurity/trufflehog

# Scan local filesystem
trufflehog filesystem .

# Scan Git repository
trufflehog git file://.

# Scan GitHub repository (authorized repository)
trufflehog github --repo=REPOSITORY_URL

# Search for AWS-related strings
grep -RniE 'AKIA|ASIA|aws_access_key_id|aws_secret_access_key' \
    . 2>/dev/null

# NOTE:
# AKIA and ASIA are common AWS access key ID prefixes.
# Their presence alone does not prove that a credential is valid.


###############################################################################
# 47. CLOUD SECURITY POSTURE AND COMPLIANCE TOOLS
###############################################################################

# Prowler - AWS security assessment
prowler aws

# ScoutSuite - AWS configuration assessment
scout aws

# CloudFox - AWS enumeration
cloudfox aws --profile lab all-checks

# Pacu - AWS security testing framework
pacu

# PMapper - IAM privilege graph
pmapper graph create

# CloudSplaining - IAM policy analysis
cloudsplaining --help

# Parliament - IAM policy analysis
parliament --help

# Checkov - Infrastructure as Code security
checkov -d .

# tfsec - Terraform security analysis
tfsec .

# Trivy - Infrastructure and container scanning
trivy config .

# Gitleaks - Secret discovery
gitleaks detect --source .

# TruffleHog - Secret discovery
trufflehog filesystem .

# KICS - Infrastructure as Code scanning
kics scan -p .


###############################################################################
# 48. AWS CLI OUTPUT FORMATTING AND FILTERING
###############################################################################

# JSON output
aws iam list-users --output json

# Table output
aws iam list-users --output table

# Text output
aws iam list-users --output text

# YAML output (supported AWS CLI versions)
aws iam list-users --output yaml

# Query usernames using JMESPath
aws iam list-users --query 'Users[].UserName'

# Filter running EC2 instances
aws ec2 describe-instances \
    --query 'Reservations[].Instances[?State.Name==`running`]'

# Get instance IDs
aws ec2 describe-instances \
    --query 'Reservations[].Instances[].InstanceId' \
    --output text

# Filter S3 buckets
aws s3api list-buckets \
    --query 'Buckets[?CreationDate!=null].[Name,CreationDate]'

# Filter IAM roles
aws iam list-roles \
    --query 'Roles[?RoleName!=null].[RoleName,Arn]'

# Save results to JSON
aws iam list-users --output json > users.json

# Save EC2 enumeration results
aws ec2 describe-instances --output json > ec2.json

# Save IAM enumeration results
aws iam get-account-authorization-details \
    --output json > iam-authorization.json

# Pretty-print JSON
cat users.json | jq .

# Extract IAM usernames
jq -r '.Users[].UserName' users.json

# Extract EC2 instance IDs
jq -r '.Reservations[].Instances[].InstanceId' ec2.json

# Search JSON for interesting strings
jq '.. | strings | select(test("admin|secret|password"; "i"))' \
    iam-authorization.json


###############################################################################
# 49. COMMON AWS PERMISSION ERRORS
###############################################################################

# Check current identity when an operation fails
aws sts get-caller-identity

# Enable debug output for a failed AWS command
aws --debug s3 ls

# Check whether a particular action is allowed
aws iam simulate-principal-policy \
    --policy-source-arn USER_OR_ROLE_ARN \
    --action-names s3:ListBucket

# Common errors to recognize:
#
# AccessDenied
#   Current identity lacks required permission or is blocked by another policy.
#
# UnauthorizedOperation
#   EC2 operation is not authorized.
#
# InvalidClientTokenId
#   Access key or session credentials are invalid.
#
# ExpiredToken
#   Temporary session credentials have expired.
#
# NoSuchBucket
#   Bucket does not exist or the name is incorrect.
#
# NoSuchKey
#   Requested S3 object does not exist.
#
# InvalidAccessKeyId
#   Access key ID is not recognized.
#
# AuthFailure
#   Authentication or authorization failure.
#
# OptInRequired
#   Account may not have enabled the requested region.
#
# ResourceNotFoundException
#   Requested resource does not exist.
#
# IMPORTANT:
# AccessDenied does not automatically mean a resource is private.
# Check the identity, resource policy, region, account, and applicable
# organization or endpoint restrictions.


###############################################################################
# 50. AWS SERVICE ENUMERATION QUICK REFERENCE
###############################################################################

# IAM
aws iam list-users
aws iam list-roles
aws iam list-groups
aws iam list-policies

# S3
aws s3 ls
aws s3api list-buckets

# EC2
aws ec2 describe-instances
aws ec2 describe-security-groups
aws ec2 describe-vpcs

# Lambda
aws lambda list-functions

# API Gateway
aws apigateway get-rest-apis
aws apigatewayv2 get-apis

# Secrets Manager
aws secretsmanager list-secrets

# SSM
aws ssm describe-parameters
aws ssm describe-instance-information

# KMS
aws kms list-keys
aws kms list-aliases

# ECR
aws ecr describe-repositories

# ECS
aws ecs list-clusters

# EKS
aws eks list-clusters

# CloudTrail
aws cloudtrail describe-trails
aws cloudtrail lookup-events

# CloudWatch
aws logs describe-log-groups

# RDS
aws rds describe-db-instances

# DynamoDB
aws dynamodb list-tables

# Cognito
aws cognito-idp list-user-pools --max-results 60

# Organizations
aws organizations list-accounts

# Route53
aws route53 list-hosted-zones

# CloudFormation
aws cloudformation list-stacks


###############################################################################
# 51. CLOUD CTF ENUMERATION WORKFLOW
###############################################################################

# STEP 1: Identify current identity
aws sts get-caller-identity

# STEP 2: Identify account and region
aws iam list-account-aliases
aws ec2 describe-regions

# STEP 3: Enumerate IAM
aws iam list-users
aws iam list-groups
aws iam list-roles
aws iam list-policies --scope Local

# STEP 4: Inspect IAM permissions
aws iam get-account-authorization-details

# STEP 5: Enumerate S3
aws s3 ls

# STEP 6: Enumerate EC2 and networking
aws ec2 describe-instances
aws ec2 describe-security-groups
aws ec2 describe-vpcs
aws ec2 describe-subnets

# STEP 7: Enumerate Lambda
aws lambda list-functions

# STEP 8: Enumerate secrets and parameters
aws secretsmanager list-secrets
aws ssm describe-parameters

# STEP 9: Enumerate containers
aws ecr describe-repositories
aws ecs list-clusters
aws eks list-clusters

# STEP 10: Investigate logging and monitoring
aws cloudtrail describe-trails
aws logs describe-log-groups

# STEP 11: Investigate IAM privilege escalation paths
# Use PMapper, Pacu and IAM policy analysis tools.

# STEP 12: Investigate exposed resources
# Check S3 policies, Lambda permissions, API Gateway,
# EC2 security groups, public snapshots and resource policies.

# STEP 13: Document findings
# Record resource ARN, identity, permissions, evidence,
# impact and remediation.


###############################################################################
# 52. USEFUL DOCUMENTATION
###############################################################################

# AWS CLI documentation
# https://docs.aws.amazon.com/cli/latest/

# AWS CLI command reference
# https://docs.aws.amazon.com/cli/latest/reference/

# AWS IAM documentation
# https://docs.aws.amazon.com/IAM/latest/UserGuide/

# AWS S3 documentation
# https://docs.aws.amazon.com/AmazonS3/latest/userguide/

# AWS EC2 documentation
# https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/

# AWS Lambda documentation
# https://docs.aws.amazon.com/lambda/latest/dg/

# AWS STS documentation
# https://docs.aws.amazon.com/STS/latest/APIReference/

# AWS Security Best Practices
# https://docs.aws.amazon.com/security/

# MITRE ATT&CK Cloud Matrix
# https://attack.mitre.org/matrices/enterprise/cloud/

# Pacu
# https://github.com/RhinoSecurityLabs/pacu

# ScoutSuite
# https://github.com/nccgroup/ScoutSuite

# Prowler
# https://github.com/prowler-cloud/prowler

# CloudFox
# https://github.com/BishopFox/cloudfox

# PMapper
# https://github.com/nccgroup/PMapper

# CloudSplaining
# https://github.com/salesforce/cloudsplaining

# Parliament
# https://github.com/duo-labs/parliament

# S3Scanner
# https://github.com/sa7mon/S3Scanner

###############################################################################
# END OF AWS CLOUD CTF CHEAT SHEET
###############################################################################


# AWS EKS Runtime Module

Terraform module for deploying a production-ready Amazon EKS cluster with managed node groups, VPC CNI addon, and OIDC provider for IRSA (IAM Roles for Service Accounts).

## Features

- **EKS Cluster** with configurable Kubernetes version (default: 1.31)
- **Managed Node Group** with auto-scaling capabilities
- **VPC CNI Addon** (v1.20.4-eksbuild.1) for native AWS VPC networking
- **OIDC Provider** for IAM Roles for Service Accounts (IRSA)
- **KMS Encryption** for Kubernetes secrets
- **CloudWatch Logging** for all control plane components
- **SSM Session Manager** for secure node access without SSH
- **Optional SSH Access** via EC2 key pair (SSM recommended)

## Prerequisites

- VPC with private subnets
- (Optional) EC2 key pair for SSH access to nodes
- (Optional) Security group for SSH access to nodes

**Note:** SSH access is optional. The module includes SSM (AWS Systems Manager Session Manager) permissions by default, which is the recommended way to access nodes securely without managing SSH keys.

## Usage

```hcl
module "eks" {
  source = "app.terraform.io/your-org/eks-runtime/aws"
  
  cluster_name       = "gaming-cluster"
  private_subnet_ids = ["subnet-12345", "subnet-67890"]
  
  eks_cluster_version = "1.31"
  
  node_group_desired_size = 3
  node_group_min_size     = 2
  node_group_max_size     = 5
  node_group_instance_types = ["t3.medium"]  # Cost-efficient option
  
  # Optional: SSH access (not recommended, use SSM instead)
  # eks_remote_access_ec2_keypair_name      = "my-key-pair"
  # eks_remote_access_security_group_id     = "sg-12345678"
  
  node_group_tags = {
    Environment = "production"
    Project     = "gaming"
  }
}
```

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| cluster_name | The name of the EKS cluster | `string` | n/a | yes |
| private_subnet_ids | List of private subnet IDs for the EKS cluster | `list(string)` | n/a | yes |
| eks_remote_access_ec2_keypair_name | Name of the EC2 key pair for SSH access to EKS nodes. If not provided, SSH access is disabled (use SSM instead) | `string` | `null` | no |
| eks_remote_access_security_group_id | Security group ID for SSH access to EKS nodes. Only required if eks_remote_access_ec2_keypair_name is provided | `string` | `null` | no |
| endpoint_public_access | Indicates whether the EKS cluster endpoint is publicly accessible | `bool` | `true` | no |
| endpoint_private_access | Indicates whether the EKS cluster endpoint is privately accessible | `bool` | `true` | no |
| eks_cluster_version | The version of the EKS cluster | `string` | `"1.31"` | no |
| node_group_desired_size | Desired number of nodes in the EKS node group | `number` | `2` | no |
| node_group_max_size | Maximum number of nodes in the EKS node group | `number` | `5` | no |
| node_group_min_size | Minimum number of nodes in the EKS node group | `number` | `2` | no |
| node_group_instance_types | List of instance types for the EKS node group. AWS defaults to ["t3.medium"] if not specified | `list(string)` | `null` | no |
| node_group_max_unavailable | Maximum number of nodes that can be unavailable during an update | `number` | `1` | no |
| node_group_tags | Additional tags for the EKS node group | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| eks_cluster_name | Name of the EKS cluster |
| eks_node_group_name | Name of the EKS node group |
| eks_cluster_api_endpoint | API endpoint for the EKS cluster |
| eks_cluster_role_name | The name of the IAM role for the EKS cluster |
| eks_node_group_role_name | The name of the IAM role for the EKS node group |
| eks_cluster_security_group_id | The ID of the automatically created security group for the EKS cluster |
| oidc_provider_url | The IAM valid OIDC URL for the EKS cluster (without https://) |
| oidc_provider_arn | The ARN of the IAM OIDC provider for the EKS cluster |

## Architecture

This module creates:

1. **EKS Cluster** in private subnets with both public and private endpoint access
2. **Managed Node Group** with t3.medium instances (configurable)
3. **IAM Roles** for cluster and node group with required AWS managed policies
4. **OIDC Provider** for enabling IRSA for workloads
5. **KMS Key** for encrypting Kubernetes secrets at rest
6. **VPC CNI Addon** for pod networking using AWS VPC IPs
7. **CloudWatch Log Group** with 7-day retention for control plane logs
8. **SSM Permissions** for secure node access via AWS Systems Manager Session Manager

## Node Access

**Recommended:** Use AWS Systems Manager Session Manager to access nodes:
```bash
# List EKS nodes
aws ec2 describe-instances \
  --filters "Name=tag:eks:cluster-name,Values=<cluster-name>" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text

# Start SSM session
aws ssm start-session --target <instance-id>
```

**Alternative:** SSH access can be enabled by providing `eks_remote_access_ec2_keypair_name` and `eks_remote_access_security_group_id`, but this requires additional network configuration for private subnets.

## IRSA (IAM Roles for Service Accounts)

The module creates an OIDC provider that enables workloads to assume IAM roles. Use the `oidc_provider_arn` and `oidc_provider_url` outputs to create IAM roles for your Kubernetes service accounts.

Example IAM role for a service account:

```hcl
resource "aws_iam_role" "app_role" {
  name = "eks-app-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = module.eks.oidc_provider_arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "${module.eks.oidc_provider_url}:sub" = "system:serviceaccount:default:my-service-account"
          "${module.eks.oidc_provider_url}:aud" = "sts.amazonaws.com"
        }
      }
    }]
  })
}
```

## Notes

- **VPC CNI Addon** is included and will be installed automatically when the cluster is created
- **Control Plane Logs** include: api, audit, authenticator, controllerManager, and scheduler
- **Secrets Encryption** uses a customer-managed KMS key with automatic 10-day deletion
- **Node Group** uses managed scaling and update configuration
- For Helm charts and additional cluster configuration, use a separate Terraform workspace/apply after the cluster is ready

## Requirements

| Name | Version |
|------|---------|
| terraform | No minimum version required |
| aws | ~> 6.17.0 |

## License

Apache 2.0 Licensed. See LICENSE for full details.

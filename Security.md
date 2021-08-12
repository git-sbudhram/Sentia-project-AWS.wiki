The entire project will be running in a VPC that has a single Internet gateway into the VPC and one VPG for the management team to see the AWS Quicksight reports. Quicksight and DocumentDB will be running in private subnets where everything else will be running in the VPCs public subnet.

IAM roles will be used for everything so that access keys won't be used (best practice).
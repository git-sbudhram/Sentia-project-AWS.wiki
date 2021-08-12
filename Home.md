Welcome to the Sentia-project-AWS wiki!

This project uses AWS Cloudformation to provide AWS resources

# Architecture Overview: 

![](https://github.com/git-sbudhram/Sentia-project-AWS/blob/images/Diagram.png?raw=true)

![Environment](https://github.com/git-sbudhram/Sentia-project-AWS/blob/images/Env%20Diagram.png?raw=true)

## Topics 

* Environments and infrastructure 
* Modules
     - Elastic Beanstalk for the node.js application
     - DocumentDB for storage
     - sFTP + S3 for document storage
     - Cron Server (Lambda)
     - Logging
       - Account made specifically for logging
       - Cloudwatch
       - Quicksight service + VPG access
     - Security
       - Networking / VPC
       - IAM Users
     - CI/CD
       - Codestar
     - Alerts / monitoring
     - Disaster Recovery
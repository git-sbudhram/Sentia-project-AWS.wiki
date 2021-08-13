## Infrastructure diagram

Modules:

* Internet gateway so that the customer can connect to the application
* Codestar (Elastic Beanstalk) that hosts the NodeJS application
* sFTP connection to a S3 bucket for document storage 
* DocumentDB for document storage
* Cloudwatch to log everything
* Time based events connected to Lambda functions for hourly or daily cron jobs
* S3 bucket that catches all logs from Cloudwatch
* Athena to process all logs caught in the S3 bucket from Cloudwatch
* AWS Quicksight to visualize all processed data by Athena, creating dashboards for the management team
* VPG into AWS Quicksight for the management team

![](https://github.com/git-sbudhram/Sentia-project-AWS/blob/main/Diagram%20(updated).png?raw=true)
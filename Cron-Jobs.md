The client was using a Cron server, mostly for Python and Bash scripts, relevant to a small amount of jobs that need to be executed a few times per day (no more than once per hour).

We will be using Cloudwatch's Time Based Events to trigger Lambda functions, this is also a fully managed serverless service by AWS.
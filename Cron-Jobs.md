From the assignment:
> They also maintain a cron server, mostly Bash and Python scripts, relevant to a small amount of jobs that need to be executed a few times per day (no more than once per hour). All the above services are hosted on several virtual machines.

We will be using Cloudwatch's Time Based Events to trigger Lambda functions, this is also a fully managed serverless service by AWS.
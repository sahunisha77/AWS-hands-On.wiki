
Step 1: Install and Configure AWS CLI

Install AWS CLI:

sudo apt install awscli # For Debian/Ubuntu
sudo yum install aws-cli # For RHEL/CentOS
Copy
Verify Installation:

aws --version
Copy
Configure AWS CLI: Run the following command and provide your AWS credentials: aws configure Enter your Access Key ID, Secret Access Key, default region (e.g., us-east-1), and output format (e.g., json).

Step 2: Upload a File to S3

Use the aws s3 cp command to upload a file:

aws s3 cp /path/to/local/file.txt s3://your-bucket-name/
Copy
Replace /path/to/local/file.txt with the file's path.

Replace your-bucket-name with your S3 bucket name.

Step 3: Upload Multiple Files

To upload all files in a directory, use the --recursive flag:

aws s3 cp /path/to/local/directory s3://your-bucket-name/ --recursive
Copy
Step 4: Verify Upload

List the contents of your S3 bucket to confirm the upload:

aws s3 ls s3://your-bucket-name/
Copy
Best Practices

Use --acl public-read if you want the uploaded files to be publicly accessible.

Enable server-side encryption for secure uploads:

aws s3 cp /path/to/file.txt s3://your-bucket-name/ --sse AES256
Copy
Automate uploads using cron jobs for periodic backups.


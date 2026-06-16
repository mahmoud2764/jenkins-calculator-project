Jenkins CI/CD Pipeline for Calculator Application Deployment
Overview

This project demonstrates the implementation of a Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins, GitHub, and AWS EC2.

The objective was to automate the process of fetching source code from a GitHub repository and deploying it to an AWS EC2 instance. Jenkins was used as the automation server to perform the deployment tasks.

Project Architecture

GitHub Repository → Jenkins Server → AWS EC2 Instance → Calculator Application

Technologies Used
Jenkins
GitHub
AWS EC2 (Ubuntu)
Git
Linux Shell Scripting
Project Workflow
Step 1: Source Code Management

The Calculator application source code was stored in a GitHub repository.

Step 2: Jenkins Integration

A Jenkins job was configured to connect with the GitHub repository and pull the latest source code.

Step 3: Build and Deployment Process

After fetching the source code, Jenkins executed deployment commands to transfer the application files to the AWS EC2 instance.

Step 4: Verification

The deployed application was verified on the EC2 server to ensure successful deployment.

Jenkins Pipeline Stages
Clone Repository

Jenkins cloned the Calculator application repository from GitHub.

git clone https://github.com/your-username/calculator-app.git
Deploy Application

Application files were copied to the deployment directory on the EC2 instance.

cp -r * /var/www/html/
Verify Deployment

Deployment success was confirmed by checking the application files on the server.

ls -la /var/www/html
Screenshots
Jenkins Dashboard

Add screenshot here.

Jenkins Job Configuration

Add screenshot here.

Build Console Output

Add screenshot here.

Successful Deployment on EC2

Add screenshot here.

Calculator Application Running

Add screenshot here.

Challenges Faced
Configuring Jenkins to access the GitHub repository.
Managing permissions on the EC2 instance.
Verifying successful deployment through Jenkins console logs.
Results
Automated code retrieval from GitHub.
Reduced manual deployment effort.
Successful deployment of the Calculator application to AWS EC2.
Improved understanding of CI/CD concepts and DevOps practices.
Learning Outcomes
Jenkins installation and configuration.
GitHub integration with Jenkins.
AWS EC2 deployment process.
CI/CD pipeline creation.
Automation of application deployment workflows.
Author

Mahmoud Ebnezeer
DevOps Engineer

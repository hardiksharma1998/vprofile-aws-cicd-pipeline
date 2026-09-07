\# AWS CI/CD Pipeline — Vprofile App Deployment



Automated CI/CD pipeline built entirely on AWS-managed services to fetch, build, and deploy a Java web application to AWS Elastic Beanstalk, connected to an Amazon RDS backend.



> \*\*Source code credit:\*\* Application source code used in this project is from \[hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project). This repository documents the AWS infrastructure and CI/CD pipeline I built around it.



\## Project Overview



The goal was to replace a traditional Jenkins-based CI/CD setup with a fully AWS-native, serverless pipeline — no build server to provision or maintain, pay only for build time used.



\*\*Flow:\*\*



```

Bitbucket (source) → AWS CodePipeline → AWS CodeBuild → AWS Elastic Beanstalk → Amazon RDS

```



1\. Source code migrated from GitHub to Bitbucket

2\. AWS CodePipeline detects new commits on the Bitbucket repository

3\. CodePipeline triggers AWS CodeBuild, which fetches the code and builds it into a deployable artifact

4\. CodePipeline deploys the artifact to AWS Elastic Beanstalk

5\. The application connects to an Amazon RDS (MySQL) instance for data persistence



\## Tech Stack



\- \*\*Source control:\*\* Bitbucket

\- \*\*CI/CD orchestration:\*\* AWS CodePipeline

\- \*\*Build service:\*\* AWS CodeBuild (Ubuntu standard image, Corretto 17 / JDK 17)

\- \*\*Application hosting:\*\* AWS Elastic Beanstalk (Tomcat 10, Amazon Linux 2023, load-balanced, 2 instances)

\- \*\*Database:\*\* Amazon RDS (MySQL 8.0.35)

\- \*\*Artifact storage:\*\* Amazon S3

\- \*\*Logging:\*\* Amazon CloudWatch Logs

\- \*\*Build tool:\*\* Maven 3.9

\- \*\*Application framework:\*\* Spring MVC, Spring Security, Spring Data JPA (Java)



\## Infrastructure Setup



\### Elastic Beanstalk

\- Platform: Tomcat 10 with Corretto 21

\- Load-balanced environment, minimum 2 / maximum 4 instances (t2.micro, free-tier eligible)

\- Root volume set to \*\*GP3\*\* instead of the container default, to force use of a Launch Template instead of the deprecated Launch Configuration

\- Session stickiness enabled on the load balancer — the app has no token-based auth, so a session must stay pinned to one instance

\- Rolling deployments configured at 50% (one instance updated at a time, since only 2 instances are running)



\### Amazon RDS

\- MySQL 8.0.35, free-tier (T2/T3 micro), 20 GB General Purpose storage

\- Not publicly accessible — a dedicated security group only allows inbound traffic on port 3306 from the Beanstalk instances' security group

\- Database name: `accounts`, initialized by running the app's `db\_backup.sql` dump against it



\### AWS CodeBuild

\- Source provider: Bitbucket, connected via a Bitbucket App connection (OAuth-based, avoids exposing username/password credentials)

\- Build environment: Ubuntu standard image, AWS-managed, on-demand (pay-as-you-go) compute

\- Artifacts pushed to a dedicated S3 bucket

\- Build logs streamed to CloudWatch Logs for visibility, since there's no persistent build server console to watch in real time



\### AWS CodePipeline

\- Source stage: Bitbucket (branch: `aws-ci`) — triggers on every commit

\- Build stage: AWS CodeBuild project above

\- Deploy stage: AWS Elastic Beanstalk environment



\## buildspec.yml



See \[`buildspec.yml`](./buildspec.yml) in this repo. Key points:



\- `install` phase pulls in Corretto 17 (JDK 17) via CodeBuild's built-in runtime-versions support

\- `pre\_build` phase installs Maven 3.9 manually (not available as a runtime-version), then uses `sed` to inject the RDS database URL, username, and password into `application.properties` before the build runs

\- `build` phase runs `mvn install` to compile and package the app

\- `artifacts` section picks up the built WAR directory (`target/vprofile-v2`) and hands it off to CodePipeline for deployment



> Credentials are shown as placeholders (`<DB\_PASSWORD>`, `<DB\_USERNAME>`, `<RDS\_ENDPOINT>`) in this repo. Real values were substituted directly in the AWS CodeBuild console for this proof-of-concept — see \*\*Security Notes\*\* below for the production-correct approach.



\## Issues Faced \& Fixed



\- \*\*`sed: -e expression #1, char X: unterminated 's' command`\*\* — one of the `sed` replacement commands in the buildspec was missing a trailing forward slash, which broke the search/replace syntax. Diagnosed by reading the CodeBuild pre-build logs (via "Tail Logs") and comparing against `sed`'s `s/search/replace/` structure.

\- \*\*CodePipeline deploy stage failing silently against Beanstalk\*\* — the auto-generated CodePipeline service role does not include Elastic Beanstalk permissions by default. Fixed by attaching the `AdministratorAccess-AWSElasticBeanstalk` managed policy to the pipeline's IAM role.

\- \*\*RDS connectivity from Beanstalk instances\*\* — required explicitly allowing inbound MySQL (port 3306) traffic on the RDS security group from the Beanstalk EC2 security group; verified connectivity manually via SSH + MySQL client before wiring up the pipeline.



\## Security Notes



For this proof-of-concept, database credentials were injected directly into the buildspec via `sed`, entered manually in the CodeBuild console. This is \*\*not production-grade practice\*\*. A production setup should instead:



\- Store credentials in \*\*AWS Systems Manager Parameter Store\*\* or \*\*AWS Secrets Manager\*\*

\- Reference them in `buildspec.yml` under the `env.parameter-store` (or `secrets-manager`) section, so no plaintext credentials ever appear in the build configuration or logs

\- Restrict the CodeBuild service role to only the specific parameters/secrets it needs (least privilege)



\## Screenshots



\_(add screenshots here if available)\_



\- `screenshots/codepipeline-success.png` — successful pipeline run

\- `screenshots/beanstalk-deployed.png` — Beanstalk environment healthy

\- `screenshots/app-login.png` — deployed app, confirming RDS connectivity



\## What This Demonstrates



\- Setting up and connecting multiple AWS managed services (CodePipeline, CodeBuild, Elastic Beanstalk, RDS, S3, CloudWatch, IAM) into a working automated deployment pipeline

\- Debugging real build/deploy failures using CloudWatch logs and IAM policy inspection

\- Understanding of both the "happy path" setup and production-hardening considerations (secrets management, least-privilege IAM)


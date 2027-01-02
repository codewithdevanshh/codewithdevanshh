# Devansh Mishra

**Cloud Engineering · DevOps · Site Reliability Engineering · Platform Engineering**

I'm a Project Engineer at Wipro. I work on software delivery and reliability for enterprise applications running on AWS.

[Portfolio](https://devanshbuilds.vercel.app/en) · [LinkedIn](https://www.linkedin.com/in/devanshhmishra/) · [GitHub](https://github.com/codewithdevanshh) · [Email](mailto:codewithdevanshh@gmail.com)

## Engineering focus

Cloud software delivery · Observability · Incident response · Service recovery

## Technical capabilities

| Context | Tools and work |
| --- | --- |
| At Wipro since March 2025 | AWS (EC2, S3), Linux, SQL, Git and Azure Repos. I run Jenkins CI/CD workflows, validate Spring Boot releases and investigate issues with Splunk and AppDynamics. |
| Independent and collaborative projects | Python for reliability experiments, Docker and Kubernetes for isolated tests, Terraform for infrastructure as code (mock-provider tests), and Prometheus and Grafana for observability. GitHub Actions for automated release checks. |

## Selected engineering projects

The first three projects have private source repositories. Their public demos and engineering notes are open to visitors.

**[ResilienceLab — Cloud-Native Reliability Engineering Lab](https://resilience-lab-site.vercel.app/)** · [SLOs and error budgets](https://resilience-lab-site.vercel.app/#slo) · [Recovery and rollback](https://resilience-lab-site.vercel.app/#recovery) · [Release checks](https://resilience-lab-site.vercel.app/#gates)  
The Python-based lab measures service degradation and recovery through controlled dependency failures. The public investigation workspace presents archived experiments, SLO and error-budget calculations, release comparisons and evidence-backed Kubernetes recovery and rollback results. These are isolated lab measurements, not live production telemetry.

**[Lunelle — E-commerce & Inventory Reliability Platform](https://lunelleskincare.vercel.app/home)**  
Each size has its own SKU so staff can adjust stock independently. On a development branch, isolated PostgreSQL tests confirmed that concurrent retries deducted stock only once. Production CI checks the Supabase schema and tests guest browsing on the live site.

**[CrimeAlert — Secure Incident Management Platform](https://crimealert-platform.vercel.app/)** · [Interactive caseboard](https://crimealert-platform.vercel.app/demo) · [Engineering evidence](https://crimealert-platform.vercel.app/engineering)  
The demo tracks ownership and status changes across fictional incidents. PostgreSQL row-level security limits access, transactional updates preserve audit history and evidence files use private storage. Isolated CI verifies role boundaries, scans the Docker image and tests Kubernetes rollback.

This independent lab credits Shatrughan-alt’s original CrimeAlertO concept. My work covers delivery, database access controls and tests. It is unaffiliated with emergency services.

**[Spring Boot REST API](https://github.com/codewithdevanshh/spring-boot-blog-api)**  
The [local walkthrough](https://github.com/codewithdevanshh/spring-boot-blog-api#run-locally) shows how to start the Java API with MySQL and check how it handles invalid posts and missing records.

**[Engineering Portfolio](https://devanshbuilds.vercel.app/en)** · [Build and browser checks](https://github.com/codewithdevanshh/devansh-portfolio/actions/runs/53107135712)  
GitHub Actions builds the site and tests routes and keyboard navigation in Chromium. Vercel hosts the [project case studies](https://devanshbuilds.vercel.app/en/projects).

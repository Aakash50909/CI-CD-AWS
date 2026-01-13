# OrderNest CI/CD Backend (AWS Implementation)

This repository contains the backend service for **OrderNest**, deployed using a robust, infrastructure-heavy CI/CD pipeline on AWS. It serves as the "Infrastructure as a Service" (IaaS) counterpart in a comparative study against GitHub Pages.

## 📁 Repository Structure
* `src/`: Core Java application logic.
* `Dockerfile`: Containerization configuration for consistent environment deployment.
* `buildspec.yml`: Build instructions for AWS CodeBuild.
* `pom.xml`: Maven dependencies and project configuration.

##  The AWS Stack
* **Source:** GitHub
* **Build:** AWS CodeBuild (compiles Java, runs tests, and builds Docker images).
* **Deploy:** AWS CodeDeploy / Elastic Beanstalk (running on EC2).
* **Orchestration:** AWS CodePipeline.

---

## ⚖️ Comparison: AWS vs. GitHub Pages

| Feature | AWS Implementation (IaaS) | GitHub Pages (PaaS) |
| :--- | :--- | :--- |
| **Logic Support** | Full Backend support (Java, Python, DB). | Static content only (HTML/JS). |
| **Customization** | Full control over OS, Docker, and environment. | Zero server-side control. |
| **Scalability** | High (Auto-scaling groups, Load balancers). | Limited to CDN traffic handling. |
| **Complexity** | High (Requires IAM, VPC, and Pipeline config). | Low (Zero-config or simple Yaml). |
| **Cost** | Pay-as-you-go (can be expensive). | Free for public repositories. |

**Conclusion:** This repo is used when the application requires server-side processing, database persistence, and fine-grained control over the deployment lifecycle.

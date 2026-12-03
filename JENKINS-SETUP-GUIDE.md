# ShopSphere – Jenkins CI/CD Setup Guide

This document explains the Jenkins configuration and integrations used for the ShopSphere Three-Tier DevSecOps project. It complements `INSTALLATION-GUIDE.md` and focuses on Jenkins configuration rather than installing the application infrastructure.

## 1. Overview

Jenkins automates the ShopSphere CI/CD workflow, including:

- Source code checkout from GitHub
- Code quality analysis using SonarQube
- Docker image building
- Container vulnerability scanning using Trivy
- Pushing Docker images to Docker Hub
- Updating Helm image tags in GitHub
- Triggering deployment reconciliation through Argo CD

## 2. Jenkins Job Configuration

Create a Jenkins Pipeline job named:

`ShopSphere-DevSecOps-Pipeline`

Configure the job as follows:

| Setting | Configuration |
|---|---|
| Job Type | Pipeline |
| Pipeline Definition | Pipeline script |
| Pipeline Syntax | Declarative Pipeline |
| Build Trigger | Generic Webhook Trigger |

The pipeline script is entered directly in the Jenkins job configuration.

Navigate to:

**Jenkins Dashboard → ShopSphere-DevSecOps-Pipeline → Configure → Pipeline**

Select `Pipeline script` and paste the Declarative Pipeline code into the Script field.

The GitHub repository URL and branch are specified in the Checkout stage of the pipeline script, not as separate Jenkins job configuration settings.

## 3. Configure JDK 21

Jenkins uses Java to run its services and support Java-based tools such as SonarScanner.

Configure JDK 21 under:

**Manage Jenkins → Tools → JDK installations**

Set the installation name to match the name referenced by your pipeline, if a JDK tool installation is used.

Use Java 21 for the project environment.

Verify the Java installation on the Jenkins server:

```bash
java -version
```

## 4. Configure Git

Git is required for checking out the ShopSphere source code and pushing updated Helm configuration files.

Verify Git:

```bash
git --version
```

If Git is not installed, install it on the Jenkins server:

```bash
sudo apt update
sudo apt install git -y
```

Jenkins uses Git in the Checkout stage to clone the ShopSphere repository.

## 5. Configure SonarQube

SonarQube is integrated with Jenkins to perform static code analysis.

### 5.1 Configure SonarQube Server

Navigate to:

**Manage Jenkins → System → SonarQube servers**

Enable the SonarQube installation configuration and enter:

| Setting | Value |
|---|---|
| Name | `SonarQube-Server` |
| Server URL | `http://YOUR-SONARQUBE-HOST:9000` |
| Server Authentication Token | `sonarqube-token` |

Replace the example URL with your SonarQube server URL.

### 5.2 Create SonarQube Token

In SonarQube:

1. Log in to SonarQube.
2. Open your account's security settings.
3. Generate a user token.
4. Copy the token securely.

In Jenkins, create a credential:

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

Configure:

| Setting | Value |
|---|---|
| Kind | Secret text |
| Secret | Your SonarQube token |
| ID | `sonarqube-token` |
| Description | SonarQube authentication token |

Do not store the token directly in the pipeline script or GitHub repository.

### 5.3 Configure SonarScanner

Navigate to:

**Manage Jenkins → Tools → SonarQube Scanner installations**

Add the scanner:

| Setting | Value |
|---|---|
| Name | `SonarScanner` |
| Install automatically | As configured in Jenkins |

The installation name must match the name referenced in the pipeline.

### 5.4 SonarQube Project Configuration

The ShopSphere project uses the following configuration:

| Setting | Value |
|---|---|
| Project Key | `shopsphere` |
| Project Name | `ShopSphere` |
| Sources | `application` |
| Exclusions | `**/node_modules/**, **/dist/**` |

The Jenkins pipeline invokes SonarScanner to analyze the application source code and publish the analysis results to SonarQube.

## 6. Configure Jenkins Credentials

Jenkins credentials are used to authenticate with Docker Hub and GitHub.

### 6.1 Docker Hub Credentials

Create a Docker Hub access token from your Docker Hub account.

Navigate to:

**Jenkins → Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

Configure:

| Setting | Value |
|---|---|
| Kind | Username with password |
| Username | `irfanahmadbhat` |
| Password | Docker Hub access token |
| ID | `dockerhub-creds` |
| Description | Docker Hub credentials |

The pipeline uses these credentials to log in to Docker Hub and push the ShopSphere images.

### 6.2 GitHub Credentials

Create a GitHub Personal Access Token with the repository permissions required to update and push the Helm configuration.

Add the credential in Jenkins:

| Setting | Value |
|---|---|
| Kind | Username with password |
| Username | Your GitHub username |
| Password | GitHub Personal Access Token |
| ID | `github-credentials` |
| Description | GitHub repository credentials |

The pipeline uses this credential to push updated Helm image tags to the GitHub repository.

Keep both access tokens private. Never commit them to GitHub.

## 7. Configure GitHub Webhook

GitHub Webhooks allow GitHub to notify Jenkins when a push event occurs in the repository.

### 7.1 Configure the Jenkins Job

Open:

**Jenkins Dashboard → ShopSphere-DevSecOps-Pipeline → Configure → Build Triggers**

Enable:

`Generic Webhook Trigger`

Configure a unique webhook token in the plugin settings.

Keep the token private. Do not reuse your Docker Hub, GitHub, or SonarQube credentials.

### 7.2 Configure GitHub Webhook

Open the ShopSphere GitHub repository.

Navigate to:

**Settings → Webhooks → Add webhook**

Configure the webhook:

| Setting | Value |
|---|---|
| Payload URL | `https://YOUR-JENKINS-HOST/generic-webhook-trigger/invoke?token=YOUR_WEBHOOK_TOKEN` |
| Content type | `application/json` |
| Secret | Leave blank unless signature verification is separately configured |
| SSL verification | Enable SSL verification |
| Events | Just the push event |

Replace the example Jenkins host and webhook token with your actual values.

Jenkins must be reachable by GitHub over HTTPS for GitHub to deliver webhook events.

The webhook triggers the Jenkins job when GitHub sends a push event. The pipeline still performs its own Git checkout using the repository URL and branch specified in its Checkout stage.

## 8. Configure Docker Permissions

The Jenkins service user needs permission to access the Docker daemon to build and push container images.

Add Jenkins to the Docker group:

```bash
sudo usermod -aG docker jenkins
```

Restart Jenkins:

```bash
sudo systemctl restart jenkins
```

Verify Docker access for the Jenkins service user as part of the server configuration.

Note: Membership in the Docker group grants highly privileged access to the host.

## 9. Configure Application Environment Variables

The ShopSphere application uses PostgreSQL credentials.

For local Docker Compose deployment, environment variables are configured in the project's `.env` file.

Example:

```env
DB_PASSWORD=YOUR_STRONG_DATABASE_PASSWORD
```

The `.env` file must not be committed to GitHub.

Add it to `.gitignore`:

```gitignore
.env
```

## 10. Configure Kubernetes Database Secret

Kubernetes does not automatically read the project's `.env` file. The database password must be available through a Kubernetes Secret.

ShopSphere uses the following Secret:

| Setting | Value |
|---|---|
| Secret Name | `shopsphere-db-secret` |
| Namespace | `shopsphere` |
| Key | `DB_PASSWORD` |

Example Secret manifest:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: shopsphere-db-secret
  namespace: shopsphere
type: Opaque
stringData:
  DB_PASSWORD: "YOUR_STRONG_DATABASE_PASSWORD"
```

Apply the Secret:

```bash
kubectl apply -f shopsphere-db-secret.yaml
```

Verify that the Secret exists without displaying its password:

```bash
kubectl describe secret shopsphere-db-secret -n shopsphere
```

Keep the Secret manifest out of GitHub by adding it to `.gitignore`:

```gitignore
shopsphere-db-secret.yaml
```

The Kubernetes Secret is created separately in the cluster. Argo CD does not obtain the database password automatically from the local `.env` file.

## 11. Jenkins CI/CD Pipeline Stages

The ShopSphere Jenkins pipeline contains the following stages:

| Stage | Description |
|---|---|
| Checkout | Clones the ShopSphere source code from GitHub |
| Check Commit and Set Image Tag | Checks the commit and prepares the Docker image tag |
| SonarQube Scan | Performs static code analysis |
| Build Docker Images | Builds the frontend and microservice images |
| Trivy Security Scan | Scans Docker images for HIGH and CRITICAL vulnerabilities |
| Push Images to Docker Hub | Pushes the built images to Docker Hub |
| Update Helm Values and Push to GitHub | Updates image tags in Helm values and pushes the changes to GitHub |

### Docker Image Naming

The pipeline builds and pushes these application images:

```text
irfanahmadbhat/shopsphere-frontend
irfanahmadbhat/shopsphere-catalog
irfanahmadbhat/shopsphere-order
irfanahmadbhat/shopsphere-payment
```

The image tag is generated dynamically using the Jenkins build number:

```text
build-${BUILD_NUMBER}
```

### Git Commit Generated by Pipeline

After updating the Helm values file, Jenkins creates a commit similar to:

```text
Update ShopSphere images to build-N [skip ci]
```

The `[skip ci]` marker is used to prevent the GitOps-only Helm update commit from triggering another full CI pipeline run.

## 12. Argo CD Integration

Argo CD continuously monitors the configured GitHub repository and Helm chart path.

The ShopSphere Argo CD application uses:

| Setting | Value |
|---|---|
| Application Name | `shopsphere` |
| Repository | ShopSphere GitHub repository |
| Branch | `main` |
| Path | `helm/shopsphere` |
| Destination Namespace | `shopsphere` |
| Sync Policy | Automated |
| Self Heal | Enabled |
| Prune | Enabled |

When Jenkins updates the image tags in `helm/shopsphere/values.yaml` and pushes the changes to GitHub, Argo CD detects the updated configuration and reconciles the Kubernetes deployment.

This implements the GitOps deployment workflow.

## 13. Verify Deployment

Check the Argo CD application:

```bash
kubectl get applications -n argocd
```

Check the ShopSphere pods:

```bash
kubectl get pods -n shopsphere
```

Check the Kubernetes services:

```bash
kubectl get svc -n shopsphere
```

Check the deployed images:

```bash
kubectl get deployments -n shopsphere \
  -o=jsonpath='{range .items[*]}{.metadata.name}{" : "}{.spec.template.spec.containers[*].image}{"\n"}{end}'
```

Confirm that the Argo CD application reports:

- **Synced**
- **Healthy**

## 14. Related Documentation

- `README.md` – Project overview, architecture, and features.
- `INSTALLATION-GUIDE.md` – Infrastructure installation and application deployment.
- `JENKINS-SETUP-GUIDE.md` – Jenkins configuration and CI/CD integrations.

## 15. Project Repository

GitHub Repository:

https://github.com/Irfan-devops1/ShopSphere-Three-Tier-DevSecOps-Project

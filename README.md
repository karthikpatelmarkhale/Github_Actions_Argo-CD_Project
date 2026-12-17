# Github_Actions_Argo-CD_Project

##  Project Overview

This project demonstrates an end-to-end CI/CD pipeline using **GitHub Actions, Docker, Docker Hub, AWS EKS, and Argo CD**.

Whenever a developer pushes code to the GitHub repository, GitHub Actions automatically builds the Java application using Maven, creates a Docker image, pushes it to Docker Hub, and updates the Kubernetes deployment manifest.

Argo CD monitors the GitHub repository and automatically deploys the latest application version to the AWS EKS cluster using GitOps.

## 🏗️ Architecture

**CI/CD Pipeline Flow:**

Developer → GitHub → GitHub Actions → Maven Build → Docker Build → Docker Hub → Update Kubernetes Manifest → Argo CD → AWS EKS → Application Deployment

### Technologies Used

| Technology | Purpose |
|---|---|
| AWS EKS | Managed Kubernetes cluster |
| GitHub | Source code management |
| GitHub Actions | CI/CD automation |
| Maven | Java application build |
| Docker | Containerization |
| Docker Hub | Docker image repository |
| Argo CD | GitOps continuous delivery |
| Kubernetes | Container orchestration |
| YAML | Kubernetes configuration |

## 📁 Project Directory Structure

```text
argocd_github_actions_project/
│
├── .github/
│   └── workflows/
│       └── cicd.yml
│
├── src/
│   └── main/
│       └── webapp/
│           └── index.jsp
│
├── Deployment Files/
│   └── Deployment.yaml
│
├── Docker File
├── pom.xml
└── README.md
```

## 1. Prerequisites

Before starting this project, make sure you have:

- AWS account.
- AWS EKS cluster.
- kubectl installed.
- eksctl installed.
- Argo CD installed in the EKS cluster.
- Docker Hub account.
- GitHub repository.
- Java and Maven application.
- Docker installed on your build machine.

## 2. AWS EKS Cluster Setup

Install kubectl:

```bash
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.19.6/2021-01-05/bin/linux/amd64/kubectl

chmod +x kubectl

sudo mv kubectl /usr/local/bin/

kubectl version --client
```

Install eksctl:

```bash
curl --silent --location \
"https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
| tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin
```

Verify:

```bash
eksctl version
kubectl get nodes
```

## 3. Argo CD Installation

Create the Argo CD namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd -f \
https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Expose Argo CD using a LoadBalancer:

```bash
kubectl patch svc argocd-server \
-n argocd \
-p '{"spec":{"type":"LoadBalancer"}}'
```

Get the LoadBalancer DNS:

```bash
kubectl get svc argocd-server -n argocd
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d

echo
```

Access the Argo CD UI using the LoadBalancer DNS over HTTPS.

**Security:** Change the initial admin password after the first login. Restrict access to the Argo CD LoadBalancer.

## 4. Configure GitHub Secrets

Navigate to:

**GitHub Repository → Settings → Secrets and variables → Actions → New repository secret**

Add the following secrets:

| Secret Name | Description |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token |
| `ARGOCD_SERVER` | Argo CD LoadBalancer DNS |
| `ARGOCD_PASSWORD` | Argo CD admin password |

Never store passwords, tokens, or other sensitive credentials directly in your GitHub repository.

## 5. Enable GitHub Actions Write Permissions

Navigate to:

**Repository → Settings → Actions → General → Workflow permissions**

Select:

**Read and write permissions**

Click Save.

This permission allows GitHub Actions to update and commit the Kubernetes deployment manifest back to the repository.

## 6. GitHub Actions CI/CD Pipeline

Create the workflow file:

```text
.github/workflows/cicd.yml
```

The pipeline performs the following tasks:

1. Checkout source code from GitHub.
2. Build the Java application using Maven.
3. Build the Docker image.
4. Authenticate with Docker Hub.
5. Push the Docker image to Docker Hub.
6. Update the image tag in the Kubernetes deployment manifest.
7. Commit and push the updated manifest to GitHub.
8. Log in to Argo CD.
9. Sync the application with the EKS cluster.

Workflow reference:

https://github.com/karthikpatelmarkhale/Github_Actions_Argo-CD_Project/blob/main/.github/workflows/cicd.yaml

## 7. Configure Argo CD Application

Open the Argo CD web interface.

Click **+ New App** and configure:

| Configuration | Value |
|---|---|
| Application Name | `karthikpatel' |
| Project | `default` |
| Repository URL | `https://github.com/karthikpatelmarkhale/Github_Actions_Argo-CD_Project.git` |
| Revision | `main` |
| Path | `deploymentfiles` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `mkp` |

Enable automatic synchronization if you want Argo CD to deploy changes automatically when the Git repository is updated.

Click Create.

## 8. Pipeline Execution Flow

### Step 1: Developer pushes code

```bash
git add .
git commit -m "Updated application"
git push origin main
```

### Step 2: GitHub Actions starts

GitHub Actions automatically triggers the CI/CD workflow.

### Step 3: Maven Build

```bash
mvn clean package
```

Maven downloads dependencies, compiles the source code, and generates the application artifact.

### Step 4: Docker Image Creation

```bash
docker build -t karthikpatelmarkhale/webapp:1 .
```

### Step 5: Push Image to Docker Hub

```bash
docker login
docker push karthikpatelmarkhale/webapp:1
```

In the actual workflow, Docker Hub credentials should be supplied using GitHub Secrets.

### Step 6: Update Kubernetes Deployment

GitHub Actions replaces the existing Docker image tag with the latest GitHub Actions run number.

Example:

```yaml
containers:
  - name: webapp
    image: karthikpatelmarkhale/webapp:28
    ports:
      - containerPort: 8080
```

The updated deployment manifest is committed and pushed back to GitHub.

### Step 7: Argo CD Deployment

Argo CD detects the updated manifest in GitHub and synchronizes the changes with the EKS cluster.

Kubernetes pulls the latest Docker image and creates the updated application pods.

## 9. Kubernetes Verification

Check deployments:

```bash
kubectl get deployments -A
```

Check pods:

```bash
kubectl get pods -A
```

Check services:

```bash
kubectl get svc -A
```

Check the application status:

```bash
argocd app list
```

Check application details:

```bash
argocd app get my-app
```

## 10. Access the Application

Get the LoadBalancer DNS:

```bash
kubectl get svc -n default
```

Copy the EXTERNAL-IP of the application LoadBalancer and open it in your browser:

```text
http://YOUR-LOADBALANCER-DNS/
```

If your application uses JSP, make sure the Docker image contains a Java runtime and a JSP-compatible servlet container such as Apache Tomcat.

## 11. Troubleshooting

| Issue | Possible Solution |
|---|---|
| GitHub Actions permission denied | Enable Read and write permissions |
| Docker push unauthorized | Verify Docker Hub username and access token |
| ImagePullBackOff | Verify image name, tag, and registry access |
| Argo CD login failure | Check server DNS, password, and LoadBalancer access |
| Application OutOfSync | Check Git manifest changes and Argo CD synchronization |
| Pods not running | Check pod events and container logs |
| Service not accessible | Check LoadBalancer status, security groups, and target port |

Useful commands:

```bash
kubectl describe pod POD_NAME -n mkp

kubectl logs POD_NAME -n mkp

kubectl get events -n mkp --sort-by=.metadata.creationTimestamp

argocd app get karthikpatel
```

## 12. Final Project Outcome

After completing this project:

- Automated Java application builds using Maven.
- Created Docker images and pushed them to Docker Hub.
- Automated Kubernetes manifest updates using GitHub Actions.
- Implemented GitOps-based continuous delivery using Argo CD.
- Deployed the application on AWS EKS.
- Verified application deployment through Kubernetes LoadBalancer.

## 🎯 Key Learning Outcomes

- CI/CD pipeline implementation using GitHub Actions.
- Docker image creation and registry management.
- Kubernetes Deployment and Service configuration.
- AWS EKS cluster management.
- GitOps implementation using Argo CD.
- Automated application deployment and version updates.



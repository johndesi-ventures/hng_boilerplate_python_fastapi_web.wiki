Welcome to the hng_boilerplate_python_fastapi_web wiki!


# Setting Up Self-Hosted GitHub Actions Runners on Kubernetes

## Overview

This task involves setting up self-hosted GitHub Actions runners on a Kubernetes cluster using the GitHub Actions Runner Controller. The self-hosted runners will be deployed within the Kubernetes cluster, allowing scalable and manageable CI/CD pipelines. This documentation outlines the steps to complete the task, including setup, configuration, testing, and validation.

### Objectives:
- Set up GitHub Actions Runner Controller on a Kubernetes cluster.
- Deploy self-hosted runners within the cluster.
- Configure the runners to process workflows from your GitHub organization.
- Ensure the runners can scale based on workload demands.
- Document the entire setup and provide examples of workflows using the self-hosted runners.

## Prerequisites

Before you begin, ensure you have the following:

- **GitHub Organization**: Create a GitHub organization to host your repositories.
- **Kubernetes Cluster**: You can use Minikube, GKE, EKS, AKS, or any other Kubernetes provider. Ensure the cluster is accessible and operational.
- **kubectl**: Ensure you have kubectl installed and configured to interact with your Kubernetes cluster.
- **Helm**: Install Helm for easier deployment of the GitHub Actions Runner Controller.

## Step 1: Set Up a GitHub Organization and Fork a Repository

1. **Create a GitHub Organization**:
   - Go to GitHub and create a new organization. This will be where you host your repositories and manage your self-hosted runners.

2. **Fork a Repository**:
   - Fork one of the HNG boilerplate repositories to your organization. This repository will be used to test and validate your self-hosted runners.

## Step 2: Set Up the Kubernetes Cluster

If you’re using Minikube:

1. **Install Minikube**:
   - Follow the instructions to install Minikube from the [Minikube documentation](https://minikube.sigs.k8s.io/docs/start/).

2. **Start Minikube**:
   - Run the following command to start your Minikube cluster:
     ```bash
     minikube start --cpus=4 --memory=8192
     ```

3. **Verify the Cluster**:
   - Ensure that the cluster is running by checking the node status:
     ```bash
     kubectl get nodes
     ```

## Step 3: Install GitHub Actions Runner Controller

The GitHub Actions Runner Controller manages the lifecycle of your self-hosted runners on Kubernetes. Here’s how to install it:

1. **Create a Namespace**:
   - Create a dedicated namespace for the controller:
     ```bash
     kubectl create namespace github-actions
     ```

2. **Install the Controller via Helm**:
   - Add the Helm repository for the Actions Runner Controller:
     ```bash
     helm repo add actions-runner-controller https://actions-runner-controller.github.io/actions-runner-controller
     ```

   - Update your Helm repositories:
     ```bash
     helm repo update
     ```

   - Install the GitHub Actions Runner Controller:
     ```bash
     helm install actions-runner-controller actions-runner-controller/actions-runner-controller -n github-actions
     ```

3. **Verify Installation**:
   - Ensure that the controller pods are running:
     ```bash
     kubectl get pods -n github-actions
     ```

## Step 4: Configure GitHub Actions Runner Controller

### 4.1 Create a GitHub Personal Access Token (PAT)

For organization-wide management, create a PAT with the necessary permissions:

1. **Create a PAT**:
   - Go to GitHub settings, under **Developer settings** > **Personal access tokens**.
   - Generate a new token with the following scopes:
     - `repo`
     - `workflow`
     - `admin:org`
     - `admin:repo_hook`
     - `read:org`

2. **Store the PAT in Kubernetes**:
   - Create a Kubernetes secret to store the PAT:
     ```bash
     kubectl create secret generic github-pat-secret --from-literal=github_pat=<your_pat_here> -n github-actions
     ```

### 4.2 Generate a Runner Registration Token

1. **Retrieve a Runner Token**:
   - Go to your GitHub organization, navigate to `Settings` > `Actions` > `Runners`, and generate a new runner token.

2. **Store the Token in Kubernetes**:
   - Create a secret to store the runner token:
     ```bash
     kubectl create secret generic github-token --from-literal=runner_token=<your_runner_token> -n github-actions
     ```

## Step 5: Deploy Self-Hosted Runners

1. **Create Runner Deployment YAML**:
   - Create a Kubernetes manifest to deploy the runner pods. Save the following YAML to a file (e.g., `runner-deployment.yaml`):

   ```yaml
   apiVersion: actions.summerwind.dev/v1alpha1
   kind: RunnerDeployment
   metadata:
     name: minikube-runners
     namespace: github-actions
   spec:
     replicas: 2  # Number of runner pods
     template:
       spec:
         organization: your-org  # Replace with your organization name
         group: default
         labels:
           - self-hosted
           - minikube
         env: []
         serviceAccountName: github-runner
         runnerConfig:
           secret:
             name: github-token  # Reference to the runner token secret
   ```

2. **Deploy the Runners**:
   - Apply the manifest to your Kubernetes cluster:
     ```bash
     kubectl apply -f runner-deployment.yaml
     ```

3. **Verify Runner Registration**:
   - Go back to your GitHub organization and verify that the runners are registered under `Settings` > `Actions` > `Runners`.

## Step 6: Testing and Validation

### 6.1 Create GitHub Actions Workflow

1. **Create a Workflow File**:
   - In your forked repository, create a new file at `.github/workflows/test-runner.yml` with the following content:

   ```yaml
   name: Test Minikube Runner

   on: [push]

   jobs:
     build:
       runs-on: [self-hosted, minikube]  # Specify the self-hosted runner
       steps:
         - name: Checkout code
           uses: actions/checkout@v2
         - name: Run a script
           run: echo "Hello from Minikube!"
   ```

2. **Push Changes**:
   - Commit and push the workflow file to trigger the GitHub Actions workflow.

### 6.2 Monitor Workflow Execution

1. **Check Workflow Status**:
   - Go to the `Actions` tab in your repository and monitor the workflow execution. The workflow should run on your Minikube-hosted self-hosted runner.

2. **Debug Issues**:
   - If the workflow fails, check the logs and ensure that the runner pods are running correctly in your Kubernetes cluster:
     ```bash
     kubectl logs -n github-actions <runner-pod-name>
     ```

### 6.3 Validate Runner Scaling

1. **Test Scaling**:
   - Trigger multiple workflows simultaneously to test the scaling behavior. Ensure that your runner pods scale up and down based on the workload.

2. **Auto-Scaling**:
   - Configure the GitHub Actions Runner Controller to automatically scale the number of runner pods based on job queues if needed.

## Step 7: Documentation

1. **Document the Setup Process**:
   - Provide detailed documentation of the entire setup process, including:
     - Steps followed
     - Configuration details (e.g., YAML files, secrets)
     - Any issues encountered and their resolutions

2. **Workflow Examples**:
   - Include example GitHub Actions workflows that demonstrate the usage of self-hosted runners.

3. **Verification**:
   - Provide screenshots or logs showing successful workflow executions using the self-hosted runners.

## Deliverables

- **Kubernetes Manifests**: Provide all YAML files used to deploy the GitHub Actions Runner Controller and the runners.
- **Documentation**: Submit a detailed report covering the entire setup process, including any issues faced and their resolutions.
- **Workflow Examples**: Provide sample workflows that utilize the self-hosted runners.
- **Verification Logs/Screenshots**: Include evidence of successful workflow runs.

## Conclusion

By following the steps outlined in this documentation, you will successfully set up self-hosted GitHub Actions runners on a Kubernetes cluster, enabling scalable and manageable CI/CD pipelines. This setup not only demonstrates your proficiency with Kubernetes and CI/CD tools but also prepares you for more advanced DevOps tasks in your internship program.


Install minikube

Install Kubectl

Install helm

create a namespace 

kubectl create namespace actions-runner-system

Install the Github Actions controller

You can use the Helm chart for installation or apply the provided YAML directly

using helm:

helm repo add actions-runner-controller https://actions-runner-controller.github.io/actions-runner-controller/
helm repo update
helm install actions-runner-controller actions-runner-controller/actions-runner-controller --namespace actions-runner-system

Using YAML Manifests 

check documentation for that

Configure the runner

Create a deployment configuration for the GitHub Actions runners in the arc-runners namespace. 

`apiVersion: actions.summerwind.dev/v1alpha1`
`kind: Runner`
`metadata:`
  `name: my-runner`
  `namespace: arc-runners`
`spec:`
  `repository: johndesi-ventures/hng_boilerplate_python_fastapi_web`






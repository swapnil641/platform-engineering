pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    parameters {
        string(
            name: 'REPOSITORY_NAME',
            defaultValue: '',
            description: 'New GitHub repository name'
        )

        text(
            name: 'DESCRIPTION',
            defaultValue: '',
            description: 'Repository description'
        )

        choice(
            name: 'VISIBILITY',
            choices: ['Private', 'Public'],
            description: 'Repository visibility'
        )

        booleanParam(
            name: 'ADD_README',
            defaultValue: true,
            description: 'Generate a README file'
        )

        choice(
            name: 'GITIGNORE',
            choices: ['None', 'Terraform', 'Python', 'Java', 'Node'],
            description: 'Gitignore template'
        )

        choice(
            name: 'TOOL',
            choices: ['Terraform', 'Ansible', 'Docker', 'Kubernetes', 'Helm', 'All'],
            description: 'Choose project structure'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['Dev', 'Staging', 'Production'],
            description: 'Choose environment'
        )

        choice(
            name: 'GIT_PROVIDER',
            choices: ['GitHub', 'GitLab', 'Bitbucket'],
            description: 'Choose Git provider'
        )
    }

    environment {
        GITHUB_OWNER = 'swapnil641'
    }

    stages {

        stage('Validate Parameters') {
            steps {
                script {
                    def repo = params.REPOSITORY_NAME.trim()

                    if (!repo) {
                        error('Repository name cannot be empty')
                    }

                    if (!(repo ==~ /[A-Za-z0-9._-]+/)) {
                        error('Invalid repository name')
                    }

                    if (repo.length() > 100) {
                        error('Repository name is too long')
                    }

                    env.REPO_NAME = repo
                    env.PROJECT_TOOL = params.TOOL
                    env.PROJECT_ENVIRONMENT = params.ENVIRONMENT
                    env.PROJECT_NAME = repo
                    env.ADD_README = params.ADD_README.toString()
                }

                echo "Repository: ${env.REPO_NAME}"
                echo "Tool: ${env.PROJECT_TOOL}"
                echo "Environment: ${env.PROJECT_ENVIRONMENT}"
                echo "README: ${env.ADD_README}"
                echo "Visibility: ${params.VISIBILITY}"
            }
        }

        stage('Create GitHub Repository') {
            steps {
                script {
                    def payload = [
                        name        : env.REPO_NAME,
                        description : params.DESCRIPTION.trim(),
                        private     : params.VISIBILITY == 'Private',
                        auto_init   : true
                    ]

                    if (params.GITIGNORE != 'None') {
                        payload.gitignore_template = params.GITIGNORE
                    }

                    writeFile(
                        file: 'github-payload.json',
                        text: groovy.json.JsonOutput.toJson(payload)
                    )

                    withCredentials([
                        string(
                            credentialsId: 'github-release-token',
                            variable: 'GITHUB_TOKEN'
                        )
                    ]) {
                        sh '''
                            set +x

                            HTTP_CODE=$(curl --silent --show-error \
                                --request POST \
                                --url https://api.github.com/user/repos \
                                --header "Authorization: Bearer $GITHUB_TOKEN" \
                                --header "Accept: application/vnd.github+json" \
                                --header "X-GitHub-Api-Version: 2022-11-28" \
                                --header "Content-Type: application/json" \
                                --data @github-payload.json \
                                --output github-response.json \
                                --write-out "%{http_code}")

                            echo "GitHub API HTTP Status: $HTTP_CODE"

                            if [ "$HTTP_CODE" != "201" ]; then
                                echo "Repository creation failed:"
                                python3 -m json.tool github-response.json || cat github-response.json
                                exit 1
                            fi
                        '''
                    }

                    env.REPOSITORY_URL = sh(
                        script: """python3 -c 'import json; print(json.load(open("github-response.json"))["html_url"])'""",
                        returnStdout: true
                    ).trim()

                    echo "Repository created: ${env.REPOSITORY_URL}"
                }
            }
        }

        stage('Generate Project Structure') {
            steps {
                script {
                    writeFile file: 'generate_scaffold.py', text: '''
import os
from pathlib import Path

tool = os.environ["PROJECT_TOOL"]
environment = os.environ["PROJECT_ENVIRONMENT"]
project_name = os.environ["PROJECT_NAME"]
include_readme = os.environ["ADD_README"] == "true"

files = {}

def add(path, content):
    files[path] = content.strip() + "\\n"

def make_readme(path, title, description):
    add(
        f"{path}/README.md",
        f"# {title}\\n\\n{description}\\n\\nAdd your project files and configuration here."
    )

# ---------------- TERRAFORM ----------------

def terraform():
    add("terraform/README.md", """
# Terraform Infrastructure

Infrastructure as Code project.

## Structure
- modules: reusable infrastructure modules
- environments: environment-specific configurations

Initialize and review your Terraform configuration before deployment.
""")

    add("terraform/versions.tf", """
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
""")

    add("terraform/providers.tf", """
provider "aws" {
  region = var.aws_region
}
""")

    add("terraform/variables.tf", """
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "ap-south-1"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}
""")

    add("terraform/main.tf", """
module "vpc" {
  source      = "./modules/vpc"
  environment = var.environment
}
""")

    add("terraform/outputs.tf", """
output "environment" {
  value = var.environment
}
""")

    add("terraform/.gitignore", """
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
""")

    modules = {
        "vpc": "VPC infrastructure module",
        "ec2": "EC2 compute module",
        "iam": "IAM roles and policies module",
        "eks": "EKS Kubernetes cluster module"
    }

    for name, description in modules.items():
        base = f"terraform/modules/{name}"

        make_readme(base, name.upper(), description)

        add(f"{base}/main.tf", """
# Add infrastructure resources here.
""")

        add(f"{base}/variables.tf", """
variable "environment" {
  type    = string
  default = "dev"
}
""")

        add(f"{base}/outputs.tf", """
# Add module outputs here.
""")

    for env in ["dev", "staging", "production"]:
        base = f"terraform/environments/{env}"

        make_readme(
            base,
            env.capitalize(),
            f"Terraform configuration for {env}."
        )

        add(f"{base}/terraform.tfvars", f"""
environment = "{env}"
aws_region  = "ap-south-1"
""")

        add(f"{base}/main.tf", """
module "infrastructure" {
  source      = "../../modules/vpc"
  environment = var.environment
}
""")

        add(f"{base}/variables.tf", """
variable "environment" {
  type = string
}
""")

# ---------------- ANSIBLE ----------------

def ansible():
    add("ansible/ansible.cfg", """
[defaults]
inventory = inventory/dev
roles_path = roles
host_key_checking = False
retry_files_enabled = False
""")

    add("ansible/inventory/dev", """
[webservers]
# Add development server addresses here.
""")

    add("ansible/inventory/production", """
[webservers]
# Add production server addresses here.
""")

    add("ansible/playbooks/site.yml", """
---
- name: Configure web servers
  hosts: webservers
  become: true
  roles:
    - common
    - nginx
""")

    roles = ["common", "docker", "users", "nginx", "app"]

    for role in roles:
        base = f"ansible/roles/{role}"

        add(f"{base}/tasks/main.yml", f"""
---
- name: Configure {role}
  ansible.builtin.debug:
    msg: "Configure {role} role here"
""")

        make_readme(base, role, f"Ansible role: {role}")

    add("ansible/README.md", """
# Ansible Provisioning

Run the development playbook:

    ansible-playbook -i inventory/dev playbooks/site.yml
""")

# ---------------- DOCKER ----------------

def docker():
    add("docker/Dockerfile", """
FROM nginx:alpine

COPY html/ /usr/share/nginx/html/

EXPOSE 80
""")

    add("docker/docker-compose.yml", """
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    restart: unless-stopped
""")

    add("docker/.dockerignore", """
.git
.gitignore
*.log
.env
""")

    add("docker/html/index.html", """
<!DOCTYPE html>
<html>
<head>
    <title>Docker Project</title>
</head>
<body>
    <h1>Docker project is running!</h1>
</body>
</html>
""")

    add("docker/README.md", """
# Docker Project

Build:

    docker build -t my-app ./docker

Run:

    docker compose -f docker/docker-compose.yml up -d
""")

# ---------------- KUBERNETES ----------------

def kubernetes():
    add("kubernetes/namespaces/app.yaml", """
apiVersion: v1
kind: Namespace
metadata:
  name: application
""")

    add("kubernetes/deployments/app.yaml", """
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
  namespace: application
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-app
  template:
    metadata:
      labels:
        app: nginx-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
""")

    add("kubernetes/services/app.yaml", """
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: application
spec:
  selector:
    app: nginx-app
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
""")

    add("kubernetes/configmaps/app-config.yaml", """
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: application
data:
  APP_ENV: development
""")

    add("kubernetes/secrets/README.md", """
# Kubernetes Secrets

Do not commit real credentials or secret values.

Use an approved secret-management solution.
""")

    add("kubernetes/ingress/app.yaml", """
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: application
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
""")

    add("kubernetes/README.md", """
# Kubernetes Manifests

Apply the manifests:

    kubectl apply -f kubernetes/namespaces/
    kubectl apply -f kubernetes/configmaps/
    kubectl apply -f kubernetes/deployments/
    kubectl apply -f kubernetes/services/
""")

# ---------------- HELM ----------------

def helm():
    base = "helm/application"

    add(f"{base}/Chart.yaml", """
apiVersion: v2
name: application
description: Application Helm chart
type: application
version: 0.1.0
appVersion: "1.0.0"
""")

    add(f"{base}/values.yaml", """
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
""")

    add(f"{base}/templates/deployment.yaml", """
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
""")

    add(f"{base}/templates/service.yaml", """
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
""")

    add("helm/README.md", """
# Helm

Install:

    helm install my-app ./helm/application

Check:

    helm list
""")

# ---------------- JENKINS ----------------

def jenkins():
    add("jenkins/README.md", """
# Jenkins Pipelines

Store reusable Jenkins pipeline definitions here.
""")

    add("jenkins/pipelines/README.md", """
# Pipeline Library

Add reusable pipeline examples and shared automation here.
""")

# ---------------- COMMON FILES ----------------

def common():
    add("docs/architecture.md", """
# Architecture

Document the project architecture here.
""")

    add("docs/deployment-guide.md", """
# Deployment Guide

Document deployment steps here.
""")

    add("docs/installation.md", """
# Installation

Document installation steps here.
""")

    add("scripts/README.md", """
# Scripts

Add helper scripts here.
""")

# ---------------- SELECT TOOL ----------------

if tool in ("Terraform", "All"):
    terraform()

if tool in ("Ansible", "All"):
    ansible()

if tool in ("Docker", "All"):
    docker()

if tool in ("Kubernetes", "All"):
    kubernetes()

if tool in ("Helm", "All"):
    helm()

if tool == "All":
    jenkins()
    common()

# ---------------- ROOT README ----------------

if include_readme:
    add("README.md", f"""
# {project_name}

Generated DevOps project structure.

Selected tool: {tool}
Environment: {environment}

## Getting Started

Review the generated configuration and customize it before deployment.
""")

# ---------------- WRITE FILES ----------------

root = Path("generated")
root.mkdir(exist_ok=True)

for filename, content in files.items():
    destination = root / filename
    destination.parent.mkdir(parents=True, exist_ok=True)
    destination.write_text(content)

print(f"Generated {len(files)} files for {tool}")

for filename in sorted(files):
    print(f"Created: {filename}")
'''

                    sh 'python3 -m py_compile generate_scaffold.py'

                    sh 'python3 generate_scaffold.py'
                }
            }
        }

        stage('Push Project Files to GitHub') {
            steps {
                script {
                    withCredentials([
                        string(
                            credentialsId: 'github-release-token',
                            variable: 'GITHUB_TOKEN'
                        )
                    ]) {
                        sh '''
                            set -eu
                            set +x

                            cat > git-askpass.sh <<'EOF'
#!/bin/sh
case "$1" in
    *Username*) echo "x-access-token" ;;
    *Password*) printf '%s\\n' "$GITHUB_TOKEN" ;;
esac
EOF

                            chmod 700 git-askpass.sh

                            export GIT_ASKPASS="$PWD/git-askpass.sh"
                            export GIT_TERMINAL_PROMPT=0

                            git clone \
                                "https://github.com/${GITHUB_OWNER}/${REPO_NAME}.git" \
                                repository

                            cp -a generated/. repository/

                            if [ "$ADD_README" != "true" ]; then
                                rm -f repository/README.md
                            fi

                            cd repository

                            git config user.name "Jenkins Automation"
                            git config user.email "jenkins@users.noreply.github.com"

                            git add -A

                            if ! git diff --cached --quiet; then
                                git commit -m "Generate ${PROJECT_TOOL} project structure"
                                git push origin HEAD:main
                            else
                                echo "No generated files to commit."
                            fi
                        '''
                    }
                }
            }
        }

        stage('Show Final Repository') {
            steps {
                echo '========== PROJECT CREATED =========='
                echo "Repository: ${env.REPOSITORY_URL}"
                echo "Tool: ${env.PROJECT_TOOL}"
                echo "Environment: ${env.PROJECT_ENVIRONMENT}"
                echo "Visibility: ${params.VISIBILITY}"
                echo '======================================'
            }
        }
    }

    post {
        success {
            echo 'Repository and project structure created successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            deleteDir()
        }
    }
}

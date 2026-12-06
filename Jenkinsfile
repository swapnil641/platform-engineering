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
            description: 'Enter the new GitHub repository name'
        )

        text(
            name: 'DESCRIPTION',
            defaultValue: '',
            description: 'Describe the repository'
        )

        choice(
            name: 'VISIBILITY',
            choices: ['Private', 'Public'],
            description: 'Choose repository visibility'
        )

        booleanParam(
            name: 'ADD_README',
            defaultValue: true,
            description: 'Initialize repository with README'
        )

        choice(
            name: 'GITIGNORE',
            choices: ['None', 'Terraform', 'Python', 'Java', 'Node'],
            description: 'Choose .gitignore template'
        )

        choice(
            name: 'TOOL',
            choices: ['Terraform', 'Ansible', 'Docker', 'Kubernetes', 'Helm', 'All'],
            description: 'Select DevOps tool'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['Dev', 'Staging', 'Production'],
            description: 'Select environment'
        )
    }

    stages {
        stage('Validate Parameters') {
            steps {
                script {
                    def repoName = params.REPOSITORY_NAME.trim()

                    if (!repoName) {
                        error('Repository name cannot be empty')
                    }

                    if (!(repoName ==~ /[A-Za-z0-9._-]+/)) {
                        error('Repository name contains invalid characters')
                    }

                    if (repoName.length() > 100) {
                        error('Repository name must be 100 characters or fewer')
                    }

                    env.REPO_NAME = repoName
                }

                echo "Repository: ${env.REPO_NAME}"
                echo "Visibility: ${params.VISIBILITY}"
                echo "README: ${params.ADD_README}"
                echo "Gitignore: ${params.GITIGNORE}"
                echo "Tool: ${params.TOOL}"
                echo "Environment: ${params.ENVIRONMENT}"
            }
        }

        stage('Create GitHub Repository') {
            steps {
                script {
                    def payload = [
                        name         : env.REPO_NAME,
                        description  : params.DESCRIPTION.trim(),
                        private      : params.VISIBILITY == 'Private',
                        auto_init    : params.ADD_README
                    ]

                    if (params.GITIGNORE != 'None') {
                        payload.gitignore_template = params.GITIGNORE
                    }

                    def payloadJson = groovy.json.JsonOutput.toJson(payload)

                    writeFile(
                        file: 'github-payload.json',
                        text: payloadJson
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
                                echo "GitHub API repository creation failed:"
                                python3 -m json.tool github-response.json || cat github-response.json
                                exit 1
                            fi
                        '''
                    }

                    def repositoryUrl = sh(
                        script: """python3 -c 'import json; print(json.load(open("github-response.json")).get("html_url", ""))'""",
                        returnStdout: true
                    ).trim()

                    if (!repositoryUrl) {
                        error('GitHub response did not contain a repository URL')
                    }

                    env.REPOSITORY_URL = repositoryUrl

                    echo 'GitHub repository created successfully!'
                    echo "Repository URL: ${env.REPOSITORY_URL}"
                }
            }
        }

        stage('Show Configuration') {
            steps {
                echo '========== REPOSITORY CONFIGURATION =========='
                echo "Repository : ${env.REPO_NAME}"
                echo "URL        : ${env.REPOSITORY_URL}"
                echo "Visibility : ${params.VISIBILITY}"
                echo "README     : ${params.ADD_README}"
                echo "Gitignore  : ${params.GITIGNORE}"
                echo "Tool       : ${params.TOOL}"
                echo "Environment: ${params.ENVIRONMENT}"
                echo '==============================================='
            }
        }
    }

    post {
        success {
            echo 'Platform Engineering repository creation completed successfully!'
        }

        failure {
            echo 'Repository creation pipeline failed. Check the Console Output.'
        }

        always {
            deleteDir()
        }
    }
}

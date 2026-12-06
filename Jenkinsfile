pipeline {
    agent any

    parameters {
        string(
            name: 'REPOSITORY_NAME',
            defaultValue: '',
            description: 'Enter the new GitHub repository name'
        )

        text(
            name: 'DESCRIPTION',
            defaultValue: '',
            description: 'Enter repository description'
        )

        choice(
            name: 'VISIBILITY',
            choices: ['Public', 'Private'],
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
            description: 'Select technology'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['Dev', 'Staging', 'Production'],
            description: 'Select deployment environment'
        )
    }

    stages {
        stage('Validate Parameters') {
            steps {
                script {
                    def repoName = params.REPOSITORY_NAME?.trim()

                    if (!repoName) {
                        error('Repository name cannot be empty')
                    }

                    if (!(repoName ==~ /[A-Za-z0-9._-]+/)) {
                        error('Repository name contains invalid characters')
                    }

                    env.REPO_NAME = repoName
                }

                echo "Repository: ${env.REPO_NAME}"
                echo "Description: ${params.DESCRIPTION}"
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
                        name       : env.REPO_NAME,
                        description: params.DESCRIPTION,
                        private    : params.VISIBILITY == 'Private',
                        auto_init  : params.ADD_README
                    ]

                    if (params.GITIGNORE != 'None') {
                        payload.gitignore_template = params.GITIGNORE
                    }

                    writeJSON(
                        file: 'github-payload.json',
                        json: payload
                    )

                    withCredentials([
                        string(
                            credentialsId: 'github-release-token',
                            variable: 'GITHUB_TOKEN'
                        )
                    ]) {
                        sh '''
                            set +x

                            curl --fail-with-body --silent --show-error \
                                --request POST \
                                --url https://api.github.com/user/repos \
                                --header "Accept: application/vnd.github+json" \
                                --header "Authorization: Bearer $GITHUB_TOKEN" \
                                --header "X-GitHub-Api-Version: 2022-11-28" \
                                --header "Content-Type: application/json" \
                                --data @github-payload.json \
                                --output github-response.json
                        '''
                    }

                    def result = readJSON(
                        file: 'github-response.json'
                    )

                    if (!result.html_url) {
                        error('GitHub repository creation could not be confirmed')
                    }

                    echo 'GitHub repository created successfully!'
                    echo "Repository URL: ${result.html_url}"
                }
            }
        }

        stage('Show Configuration') {
            steps {
                echo "Selected Tool: ${params.TOOL}"
                echo "Environment: ${params.ENVIRONMENT}"
            }
        }
    }

    post {
        always {
            deleteDir()
        }
    }
}

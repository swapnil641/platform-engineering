pipeline {
    agent any

    parameters {
        choice(
            name: 'TOOL',
            choices: [
                'Terraform',
                'Ansible',
                'Docker',
                'Kubernetes',
                'Helm',
                'All'
            ],
            description: 'Select technology'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: [
                'Dev',
                'Staging',
                'Production'
            ],
            description: 'Select deployment environment'
        )
    }

    stages {
        stage('Show Configuration') {
            steps {
                echo "Selected Tool: ${params.TOOL}"
                echo "Environment: ${params.ENVIRONMENT}"
            }
        }
    }
}

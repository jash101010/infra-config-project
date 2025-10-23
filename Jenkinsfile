pipeline {
    agent any
    environment {
        GIT_REPO = 'https://github.com/jash101010/infra-automation.git'
    }
    stages {
        stage('Terraform Init and Apply') {
            steps {
                sh '''
                cd terraform
                terraform init
                terraform apply -auto-approve
                '''
            }
        }
        stage('Extract IPs') {
            steps {
                sh '''
                cd terraform
                terraform output -json > ../ansible/inventory.json
                '''
            }
        }
        stage('Run Ansible') {
            steps {
                sh '''
                cd ansible
                ansible-playbook -i inventory.json playbook.yml
                '''
            }
        }
    }
}

pipeline {
    agent any

    environment {
        ANSIBLE_INVENTORY = "ansible/inventory"
        ANSIBLE_PLAYBOOK = "ansible/playbook.yml"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'master', url: 'https://github.com/jash101010/infra-config-project.git'
            }
        }

        stage('Terraform Init & Apply') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    dir('terraform') {
                        sh '''
                        terraform init
                        terraform apply -auto-approve \
                          -var="aws_access_key=$AWS_ACCESS_KEY_ID" \
                          -var="aws_secret_key=$AWS_SECRET_ACCESS_KEY"
                        '''
                    }
                }
            }
        }

        stage('Generate Dynamic Inventory') {
            steps {
                script {
                    def ips = sh(
                        script: "cd terraform && terraform output -json instance_ips | jq -r '.value[]'",
                        returnStdout: true
                    ).trim().split("\n")

                    withCredentials([sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY')]) {
                        def inventoryContent = "[web]\n" + ips.collect {
                            "${it} ansible_user=ubuntu ansible_ssh_private_key_file=${SSH_KEY}"
                        }.join("\n")

                        writeFile file: "${ANSIBLE_INVENTORY}", text: inventoryContent
                    }
                }
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                sh "ansible-playbook -i ${ANSIBLE_INVENTORY} ${ANSIBLE_PLAYBOOK}"
            }
        }
    }
}

pipeline {
    // runs on the lab's agent, which uses the student's rootless Docker
    agent { label 'rootless-docker' }

    environment {
        DOCKERHUB_USER = 'benuka0617'
        // each build gets its own image tag, so any build can be redeployed or rolled back
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Check Docker') {
            steps {
                sh 'docker version'
                sh 'docker compose version'
            }
        }

        stage('Build') {
            steps {
                sh 'docker compose build backend frontend'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh 'echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker compose push backend frontend'
                }
            }
        }

        stage('Deploy to Azure (Ansible)') {
            steps {
                sh 'docker build -t ravens-ansible ansible'
                // secrets are mounted read-only into the Ansible container, never written to the workspace
                withCredentials([
                    file(credentialsId: 'ravens-env', variable: 'ENV_FILE'),
                    // uploaded as a Secret file: pasting keys into Jenkins corrupted them
                    file(credentialsId: 'azure-vm-key', variable: 'SSH_KEY')
                ]) {
                    sh '''
                        docker run --rm \
                            -v "$PWD":/work -w /work/ansible \
                            -v "$SSH_KEY":/run/ssh_key:ro \
                            -v "$ENV_FILE":/run/app.env:ro \
                            -e ANSIBLE_HOST_KEY_CHECKING=False \
                            -e DOCKERHUB_USER -e IMAGE_TAG \
                            ravens-ansible sh -c '
                                # keys pasted into Jenkins often lose the final newline or gain \\r, which ssh rejects
                                tr -d "\\r" < /run/ssh_key > /tmp/ssh_key && echo >> /tmp/ssh_key && chmod 600 /tmp/ssh_key
                                ansible-playbook -i inventory.ini deploy.yml \
                                    --private-key /tmp/ssh_key \
                                    -e env_file=/run/app.env \
                                    -e dockerhub_user="$DOCKERHUB_USER" \
                                    -e image_tag="$IMAGE_TAG"
                            '
                    '''
                }
            }
        }
    }

    post {
        always {
            // the lab PC is shared: don't leave Docker Hub credentials behind
            sh 'docker logout || true'
        }
    }
}

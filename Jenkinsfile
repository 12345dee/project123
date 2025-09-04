pipeline {
agent any
parameters { choice(name: 'ENV', choices: ['dev','prod'], description: 'Target environment') }
environment {
AWS_CRED = credentials('aws-creds')
DOCKER_CRED = credentials('dockerhub-creds')
REGISTRY = 'docker.io/yourdockerhuborg'
}
stages {
stage('Checkout') { steps { checkout scm } }


stage('Terraform Init & Apply') {
steps {
dir("terraform/environments/${params.ENV}") {
sh 'terraform init'
sh 'terraform plan -out=tfplan -input=false'
sh 'terraform apply -auto-approve tfplan'
}
}
}


stage('Build & Push Docker Images') {
steps {
script {
def services = ['auth','catalog','orders']
docker.withRegistry('', 'dockerhub-creds') {
for (s in services) {
dir("app/${s}") {
sh "docker build -t ${REGISTRY}/${s}:${env.BUILD_ID} ."
sh "docker push ${REGISTRY}/${s}:${env.BUILD_ID}"
}
}
}
}
}
}


stage('Deploy with Ansible') {
steps {
dir('ansible') {
sh "ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory/${params.ENV}.ini site.yml --extra-vars \"image_tag=${env.BUILD_ID} env=${params.ENV}\""
}
}
}
}
}

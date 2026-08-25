pipeline{
    agent any
    
    stages{
        
        stage('Checkout')
        {
            steps{
                checkout scm
            }
        }
        
        stage('Build War')
        {
            steps{
                sh "mvn clean package"
            }
        }
        
        stage('Build Docker Image')
        {
            steps{
                
             sh "docker build -t pmarkad/java-application:${BUILD_NUMBER} ."
            }
        }
        
        stage('Push Docker Image')
        {
            steps{
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                        )])
                        {
                            sh '''
                            
                            echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                            
                            docker push pmarkad/java-application:${BUILD_NUMBER}
                            
                            '''
                        }
            }
        }
        
        stage('Update deployment.yaml')
        {
            steps{
                
                  sh '''
                    sed -i \
                    "s|image:.*|image: pmarkad/java-application:${BUILD_NUMBER}|" \
                    deployment.yaml
                '''
            }
        }
        
        stage('Commit Deployment Change')
        {
            steps
            {
                 sh '''
                    git config user.name "Jenkins"
                    git config user.email "jenkins@local"

                    git add deployment.yaml

                    git commit \
                    -m "Update image to build ${BUILD_NUMBER} [skip ci]" || true

                    git push origin HEAD:main
                '''
            }
        }
}
}

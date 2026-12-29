pipeline {
    agent { label 'AGENT-1' }
    environment {
        appVersion = ''
        Accnt_ID = '306625066523'

    }
    stages {
        stage ('read version') {
            steps {
                script{
                    def packageJson = readJSON file: 'package.json'
                    appVersion = packageJson.version
                    echo "Version is: $appVersion"
                }
            }
        }
        stage('install dependencies' ) {
            steps {
                script{
                    sh """
                        npm install
                    """
                }
            }
        }
        stage('build image') {
            steps {
                script{
                 withAWS(region: 'us-east-1', credentials: 'aws-creds') {
                    sh """
                        aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${Accnt_ID}.dkr.ecr.us-east-1.amazonaws.com

                        docker build -t ${Accnt_ID}.dkr.ecr.us-east-1.amazonaws.com/expense/backend:${appVersion} .

                        docker push ${Accnt_ID}.dkr.ecr.us-east-1.amazonaws.com/expense/backend:${appVersion}
                    """
                 }
                }
            }
        }
    }
    post{
        always{
            echo 'i will doing ci now'
            deleteDir()
        }
        success{
            echo 'ci build completed successfully'
        }
        failure{
            echo 'ci build failed'
        }
    }
}
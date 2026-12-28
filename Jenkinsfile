pipeline {
    agent { label 'AGENT-1' }
    environment {
        appVersion = ''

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
        stage('Test2') {
            steps {
                script{
                    sh """
                        echo "Hello, this is test"
                    """
                }
            }
        }
        post{
            always{
                echo 'i will doing ci now'
            }
            success{
                echo 'ci build completed successfully'
            }
            failure{
                echo 'ci build failed'
            }
        }
    }
}
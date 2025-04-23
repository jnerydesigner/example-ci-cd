pipeline{
    agent any
    tools {
        nodejs 'NodeJS_22'
    }
    stages{
        stage('Checar a Versão do NodeJS') {
            steps {
                script {
                    def nodeVersion = sh(script: 'node -v', returnStdout: true).trim()
                    echo "Node.js version: ${nodeVersion}"
                }
            }
        }

        stage('Instalar as Dependencias'){
            steps{
                script{
                    sh 'npm install'
                }
            }
        }

        stage('Build da Aplicação'){
            steps{
                script{
                    sh 'npm run build'
                }
            }
        }
    }
    post{
        always{
            echo "========always========"
        }
        success{
            echo "========pipeline executed successfully ========"
        }
        failure{
            echo "========pipeline execution failed========"
        }
    }
}
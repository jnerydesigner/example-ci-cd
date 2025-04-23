pipeline{
    agent{
        label "node"
    }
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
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

        stage('Configurar ambiente') {
            steps {
                script {
                    sh 'echo $PATH' // Verifica o PATH
                    sh 'which node' // Verifica o caminho do node
                    sh 'which pm2' // Verifica o caminho do pm2
                    sh 'which npm' // Verifica o caminho do pm2
                }
            }
        }

        stage('Pm2 Deploy'){
            steps{
                script{
                    sh """
                        ssh deploy-server '
                            cd /var/lib/jenkins/workspace/ExampleCiCD

                            /var/lib/jenkins/tools/jenkins.plugins.nodejs.tools.NodeJSInstallation/NodeJS_22/bin/npm install

                            /var/lib/jenkins/tools/jenkins.plugins.nodejs.tools.NodeJSInstallation/NodeJS_22/bin/pm2 start ecosystem.config.cjs || /var/lib/jenkins/tools/jenkins.plugins.nodejs.tools.NodeJSInstallation/NodeJS_22/bin/pm2 restart ecosystem.config.cjs
                        '
                    """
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
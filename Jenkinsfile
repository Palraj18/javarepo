pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                // Use the 'git' step with a 'url' parameter
                git url: 'https://github.com/Palraj18/javarepo.git' 
            }
        }
        stage('Publish') {
            steps {
                // 'publishHTML' step takes a 'target' nested object
                publishHTML([
                    target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: false,
                        reportDir: '.',
                        reportFiles: 'hello.html',
                        reportName: 'Jenkins greeting report'
                    ]
                ])
            }
        }
    }
}

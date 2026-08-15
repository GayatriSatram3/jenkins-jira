pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo "Building application..."
            }
        }

        stage('Test') {
            steps {
                error("Tests Failed")
            }
        }

    }

    post {
        failure {
            withCredentials([usernamePassword(
                credentialsId: 'jira-creds',
                usernameVariable: 'JIRA_USER',
                passwordVariable: 'JIRA_TOKEN'
            )]) {

                bat '''
                curl -v -X POST ^
                -u "%JIRA_USER%:%JIRA_TOKEN%" ^
                -H "Accept: application/json" ^
                -H "Content-Type: application/json" ^
                https://satramgayatri.atlassian.net/rest/api/3/issue/DEV-1/transitions ^
                -d "{\\"transition\\":{\\"id\\":\\"21\\"}}"
                '''
            }
        }
    }
}
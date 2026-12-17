
pipeline {
    agent any

    environment {
        CI = 'true'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test -- --watchAll=false --runInBand'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Deploy to QA') {
            when {
                branch 'qa'
            }
            steps {
                sh '''
                    mkdir -p "$JENKINS_HOME/deployments/qa"
                    cp -r build/. "$JENKINS_HOME/deployments/qa/"
                    echo "QA deployment simulation completed"
                '''
            }
        }

        stage('Production Approval') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Approve deployment to production?',
                      ok: 'Approve'
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    mkdir -p "$JENKINS_HOME/deployments/production"
                    cp -r build/. "$JENKINS_HOME/deployments/production/"
                    echo "Production deployment simulation completed"
                '''
            }
        }
    }
}


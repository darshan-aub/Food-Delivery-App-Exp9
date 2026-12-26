pipeline {
    agent any

    environment {
        STAGING_DIR = "${JENKINS_HOME}/staging/Food-Delivery-App"
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                sh '''
                    test -f index.html
                    grep -q "Food Delivery Application" index.html
                    grep -q "Pizza" index.html
                    grep -q "Burger" index.html
                    echo "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                sh '''
                    rm -f food-delivery.zip
                    zip food-delivery.zip index.html
                '''
                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                sh '''
                    mkdir -p "$STAGING_DIR"
                    unzip -o food-delivery.zip -d "$STAGING_DIR"
                    echo "Deployment to staging successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                sh '''
                    test -f "$STAGING_DIR/index.html"
                    grep -q "Food Delivery Application" "$STAGING_DIR/index.html"
                    grep -q "Pizza" "$STAGING_DIR/index.html"
                    grep -q "Burger" "$STAGING_DIR/index.html"
                    echo "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed and verified in staging.'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
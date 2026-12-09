pipeline {
    agent any

    triggers {
        // Polls the GitHub repository every 5 minutes for new commits
        pollSCM('H/5 * * * *')
    }

    environment {
        STAGING_SERVER = 'ec2-user@https://example.com'
        PROD_SERVER    = 'ec2-user@https://example.com'
        APP_NAME       = 'demo-enterprise-app'
    }

    stages {
        stage('Stage 1: Build') {
            steps {
                echo "=== Stage 1: Build ==="
                echo "Tool Selected: Apache Maven"
                echo "Task: Compiling source code and packaging ${APP_NAME} into an executable JAR artifact (e.g., mvn clean package -DskipTests)."
            }
        }

        stage('Stage 2: Unit and Integration Tests') {
            steps {
                echo "=== Stage 2: Unit and Integration Tests ==="
                echo "Tools Selected: JUnit 5 (Unit Testing) & Testcontainers / RestAssured (Integration Testing)"
                echo "Task: Executing unit tests to verify isolated business logic (mvn test)."
                echo "Task: Spinning up ephemeral test dependencies and running integration tests to verify component interactions (mvn verify)."
            }
        }

        stage('Stage 3: Code Analysis') {
            steps {
                echo "=== Stage 3: Code Analysis ==="
                echo "Tool Selected: SonarQube"
                echo "Task: Running static code analysis to check for code smells, bugs, cognitive complexity, and adherence to coding standards (mvn sonar:sonar)."
            }
        }

        stage('Stage 4: Security Scan') {
            steps {
                echo "=== Stage 4: Security Scan ==="
                echo "Tool Selected: OWASP Dependency-Check & Trivy"
                echo "Task: Scanning third-party project dependencies against the National Vulnerability Database (NVD) for known CVEs."
                echo "Task: Scanning container/filesystem artifacts for misconfigurations and hardcoded secrets."
            }
        }

        stage('Stage 5: Deploy to Staging') {
            steps {
                echo "=== Stage 5: Deploy to Staging ==="
                echo "Target: AWS EC2 Staging Instance (${STAGING_SERVER})"
                echo "Task: Securely transferring packaged artifact via SCP/SSH and restarting the application service on the staging server."
            }
        }

        stage('Stage 6: Integration Tests on Staging') {
            steps {
                echo "=== Stage 6: Integration Tests on Staging ==="
                echo "Tools Selected: Postman (Newman CLI) & Selenium"
                echo "Task: Running end-to-end API and UI smoke/integration test suites against the live staging URL to validate production-like behavior."
            }
        }

        stage('Stage 7: Deploy to Production') {
            steps {
                echo "=== Stage 7: Deploy to Production ==="
                echo "Target: AWS EC2 Production Instance (${PROD_SERVER})"
                echo "Task: Promoting verified build artifact to production EC2 instance and performing a rolling deployment with health checks."
            }
        }
    }

    post {
        always {
            echo "Pipeline execution finished. Cleaning up temporary workspace files..."
        }
        success {
            echo "SUCCESS: ${APP_NAME} passed all 7 stages and is live in Production."
        }
        failure {
            echo "FAILURE: Pipeline halted. Check the stage logs above for errors."
        }
    }
}

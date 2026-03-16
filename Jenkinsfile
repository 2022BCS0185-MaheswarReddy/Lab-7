pipeline {
    agent any

    environment {
        // User's Docker image on Docker Hub
        IMAGE_NAME = "mahesh2022bcs0185/wine_predict_2022bcs0185:latest" 
        CONTAINER_NAME = "ml-inference-test-${BUILD_NUMBER}"
        // The port your FastAPI app runs on inside the container
        PORT = "8000" 
    }

    stages {
        stage('Pull Image') {
            steps {
                script {
                    echo "Pulling Docker image: ${IMAGE_NAME} from Docker Hub..."
                    sh "docker pull ${IMAGE_NAME}"
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    echo "Starting inference container on port ${PORT}..."
                    // Cleanup any leftover container with the same name just in case
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                    
                    // Run the container
                    sh "docker run -d --name ${CONTAINER_NAME} -p ${PORT}:${PORT} ${IMAGE_NAME}"
                }
            }
        }

        stage('Wait for Service Readiness') {
            steps {
                script {
                    echo "Waiting for API to be ready..."
                    // Wait until it responds (timeout after 30 seconds)
                    sh '''
                    for i in {1..10}; do
                        status=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:${PORT}/docs || true)
                        if [ "$status" = "200" ] || [ "$status" = "404" ] || [ "$status" = "307" ] || [ "$status" = "405" ]; then
                            echo "Service is UP!"
                            exit 0
                        fi
                        echo "Waiting for service... (attempt $i/10)"
                        sleep 3
                    done
                    echo "Service failed to start within the timeout"
                    exit 1
                    '''
                }
            }
        }

        stage('Send Valid Inference Request') {
            steps {
                script {
                    echo "Sending Valid Request..."
                    // Wine Quality Prediction Valid Input (11 features)
                    def payload = '{"features": [7.4, 0.7, 0.0, 1.9, 0.076, 11.0, 34.0, 0.9978, 3.51, 0.56, 9.4]}' 
                    
                    def response = sh(script: "curl -s -w '\\n%{http_code}' -X POST http://localhost:${PORT}/predict -H 'Content-Type: application/json' -d '${payload}'", returnStdout: true).trim()
                    
                    // Parse response body and status code
                    def lines = response.split('\n')
                    def body = lines[0]
                    def status = lines[1]
                    
                    echo "HTTP Status Code: ${status}"
                    echo "API Response Body: ${body}"
                    
                    // Verify HTTP status is successful (200)
                    if (status != "200") {
                        error("Valid request failed with HTTP Status: ${status}. Response: ${body}")
                    }
                    
                    // Verify prediction field exists
                    def isValid = sh(script: "echo '${body}' | jq -e 'has(\"prediction\")' > /dev/null || echo '${body}' | grep -i prediction > /dev/null", returnStatus: true)
                    
                    if (isValid != 0) {
                        error("Validation failed: 'prediction' field was not found in the response JSON: ${body}")
                    } else {
                        echo "Validation Passed: 'prediction' field exists."
                    }
                }
            }
        }

        stage('Send Invalid Request') {
            steps {
                script {
                    echo "Sending Invalid Request..."
                    // Invalid Test Input (Missing features or strings instead of floats)
                    def payload = '{"features": ["invalid", "data", "test"]}'
                    
                    def response = sh(script: "curl -s -w '\\n%{http_code}' -X POST http://localhost:${PORT}/predict -H 'Content-Type: application/json' -d '${payload}'", returnStdout: true).trim()
                    
                    def lines = response.split('\n')
                    def body = lines[0]
                    def status = lines[1]
                    
                    echo "HTTP Status Code: ${status}"
                    echo "API Error Response: ${body}"
                    
                    // The API should reject invalid data and return a non-200 code
                    if (status == "200") {
                        error("Expected API to fail/reject bad data, but got HTTP 200 OK. Error handling failed!")
                    } else {
                        echo "Successfully handled invalid request. API safely returned error status: ${status}"
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                echo "Cleaning up: Stopping and removing container..."
                sh "docker rm -f ${CONTAINER_NAME} || true"
            }
        }
        success {
            echo "✅ Pipeline Result: SUCCESS. All validation tests passed."
        }
        failure {
            echo "❌ Pipeline Result: FAILED. One or more validation steps failed."
        }
    }
}

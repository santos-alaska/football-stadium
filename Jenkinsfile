// pipeline {
//     agent any
//     tools {
//         jdk 'jdk17'
//         nodejs 'node23'
//     }
//     environment {
//         SCANNER_HOME = tool 'sonar-scanner'
//         DOCKER_IMAGE = 'nwachukwuchukwuka123/football-stadium:latest'
//         CONTAINER_NAME = 'football-stadium'
//     }
//     stages {
//         stage('Clean Workspace') {
//             steps {
//                 cleanWs()
//             }
//         }
//         stage('Checkout from Git') {
//             steps {
//                 git branch: 'main', url: 'https://github.com/santos-alaska/football-stadium.git'
//                 sh 'ls -la'
//             }
//         }
//         stage('SonarQube Analysis') {
//             steps {
//                 withSonarQubeEnv('sonar-server') {
//                     sh ''' 
//                     $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=football-stadium \
//                     -Dsonar.projectKey=football-stadium 
//                     '''
//                 }
//             }
//         }
//         stage('Quality Gate') {
//             steps {
//                 script {
//                     waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token'
//                 }
//             }
//         }
//         stage('Install Dependencies') {
//             steps {
//                 sh '''
//                 ls -la
//                 if [ -f package.json ]; then
//                     rm -rf node_modules package-lock.json  # Remove old dependencies
//                     npm install  # Install fresh dependencies
//                 else
//                     echo "Error: package.json not found in root!"
//                     exit 1
//                 fi
//                 '''
//             }
//         }
//         stage('Trivy FS Scan') {
//             steps {
//                 sh 'trivy fs . > trivyfs.txt'
//             }
//         }
//         stage('Docker Build & Push') {
//             steps {
//                 script {
//                     withDockerRegistry(credentialsId: 'docker') {
//                         sh """ 
//                         echo "Building Docker image..."
//                         # Building from the root directory (.)
//                         docker build --no-cache -t ${DOCKER_IMAGE} .

//                         echo "Pushing Docker image to registry..."
//                         docker push ${DOCKER_IMAGE}
//                         """
//                     }
//                 }
//             }
//         }
//         stage('Deploy to Container') {
//             steps {
//                 sh """ 
//                 echo "Stopping and removing old container..."
//                 docker stop ${CONTAINER_NAME} || true
//                 docker rm ${CONTAINER_NAME} || true

//                 echo "Running new container on port 3000..."
//                 # IMPORTANT: Our Dockerfile uses Nginx, which exposes port 80.
//                 # Here we map host port 3000 to container port 80.
//                 docker run -d --restart=always --name ${CONTAINER_NAME} -p 3000:80 ${DOCKER_IMAGE}

//                 echo "Checking running containers..."
//                 docker ps -a
//                 """
//             }
//         }
//     }
//     post {
//         always {
//             emailext attachLog: true,
//                 subject: "'${currentBuild.result}'",
//                 body: "Project: ${env.JOB_NAME}<br/>" +
//                       "Build Number: ${env.BUILD_NUMBER}<br/>" +
//                       "URL: ${env.BUILD_URL}<br/>",
//                 to: 'nwachukwuadinoyi@gmail.com',
//                 attachmentsPattern: 'trivyfs.txt,trivyimage.txt'
//         }
//     }
// }



// With k8s




pipeline {
    agent any
    tools {
        jdk 'jdk17'
        nodejs 'node23'
    }
    environment {
        SCANNER_HOME = tool 'sonar-scanner'
        DOCKER_IMAGE = 'nwachukwuchukwuka123/football-stadium:latest'
        EKS_CLUSTER_NAME = 'football-stadium'
        AWS_REGION = 'us-east-1'
    }
    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }
        stage('Checkout from Git') {
            steps {
                git branch: 'main', url: 'https://github.com/santos-alaska/football-stadium.git'
                sh 'ls -la'  // Verify files after checkout
            }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar-server') {
                    sh ''' 
                    $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectName=football-stadium \
                        -Dsonar.projectKey=football-stadium
                    '''
                }
            }
        }
        stage('Quality Gate') {
            steps {
                script {
                    waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token'
                }
            }
        }
        stage('Install Dependencies') {
            steps {
                sh '''
                ls -la  # Verify package.json exists
                if [ -f package.json ]; then
                    rm -rf node_modules package-lock.json  # Remove old dependencies
                    npm install  # Install fresh dependencies
                else
                    echo "Error: package.json not found in root!"
                    exit 1
                fi
                '''
            }
        }
        stage('Trivy FS Scan') {
            steps {
                sh 'trivy fs . > trivyfs.txt'
            }
        }
        stage('Docker Build & Push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker-creds') {
                        sh ''' 
                        echo "Building Docker image..."
                        docker build --no-cache -t $DOCKER_IMAGE .
                        echo "Pushing Docker image to Docker Hub..."
                        docker push $DOCKER_IMAGE
                        '''
                    }
                }
            }
        }
        stage('Deploy to EKS Cluster') {
            steps {
                script {
                    sh '''
                    echo "Verifying AWS credentials..."
                    aws sts get-caller-identity
                    echo "Configuring kubectl for EKS cluster..."
                    aws eks update-kubeconfig --name $EKS_CLUSTER_NAME --region $AWS_REGION
                    echo "Verifying kubeconfig..."
                    kubectl config view
                    echo "Deploying application to EKS..."
                    kubectl apply -f deployment.yml
                    kubectl apply -f service.yml
                    echo "Verifying deployment..."
                    kubectl get pods
                    kubectl get svc
                    '''
                }
            }
        }
    }
    post {
        always {
            emailext attachLog: true,
                subject: "'${currentBuild.result}'",
                body: "Project: ${env.JOB_NAME}<br/>" +
                      "Build Number: ${env.BUILD_NUMBER}<br/>" +
                      "URL: ${env.BUILD_URL}<br/>",
                to: 'nwachukwuadinoyi@gmail.com',
                attachmentsPattern: 'trivyfs.txt'
        }
    }
}
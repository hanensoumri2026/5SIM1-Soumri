// =============================================================================
//  Jenkinsfile – Pipeline CI/CD Projet DevOps (monorepo backend/ + frontend/)
//  Git -> Maven (clean / compile / test / package) -> SonarQube + Quality Gate
//     -> Docker build (backend + frontend Angular) -> Docker Hub push
//     -> Déploiement docker compose (Spring + MySQL + Angular)
//     -> Smoke test / monitoring -> Notification e-mail
//
//  Variables globales (définies dans Jenkins via CasC) :
//     DOCKER_IMAGE, SONAR_PROJECT_KEY, APP_PORT, FRONT_PORT, DB_*, EMAIL_TO, HOST_IP
//  Credentials : github-credentials, dockerhub-credentials, sonar-token
// =============================================================================
pipeline {
    agent any

    options {
        timestamps()
        ansiColor('xterm')
        timeout(time: 60, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
    }

    tools {
        maven 'M3'
        jdk   'JDK17'
    }

    environment {
        IMAGE_TAG      = "${env.BUILD_NUMBER}"
        DOCKER_IMAGE   = "${env.DOCKER_IMAGE}"
        FRONT_IMAGE    = "${env.DOCKER_IMAGE}-frontend"
        SONAR_KEY      = "${env.SONAR_PROJECT_KEY}"
        BACKEND_DIR    = "backend"
        FRONTEND_DIR   = "frontend"
        BUILD_FRONTEND = "true"          // passer à "false" pour ignorer l'Angular
    }

    stages {

        stage('Checkout Git') {
            steps {
                checkout scm
                script {
                    env.GIT_SHORT = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
                    currentBuild.displayName = "#${env.BUILD_NUMBER} - ${env.GIT_SHORT}"
                }
                sh 'git log -1 --pretty=format:"%h %an : %s"'
            }
        }

        stage('Maven Clean') {
            steps { dir(BACKEND_DIR) { sh 'mvn -B clean' } }
        }

        stage('Maven Compile') {
            steps { dir(BACKEND_DIR) { sh 'mvn -B compile' } }
        }

        stage('Tests unitaires (JUnit / JaCoCo)') {
            steps {
                dir(BACKEND_DIR) { sh 'mvn -B test -Dmaven.test.failure.ignore=true' }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: "${BACKEND_DIR}/target/surefire-reports/*.xml"
                    jacoco execPattern: "${BACKEND_DIR}/target/jacoco.exec",
                           classPattern: "${BACKEND_DIR}/target/classes",
                           sourcePattern: "${BACKEND_DIR}/src/main/java"
                }
            }
        }

        stage('Maven Package') {
            steps {
                dir(BACKEND_DIR) { sh 'mvn -B package -DskipTests' }
                archiveArtifacts artifacts: "${BACKEND_DIR}/target/*.jar", fingerprint: true
            }
        }

        stage('Analyse SonarQube') {
            steps {
                dir(BACKEND_DIR) {
                    withSonarQubeEnv('sonarqube') {
                        sh """
                            mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                                -Dsonar.projectKey=${SONAR_KEY} \
                                -Dsonar.projectName=${SONAR_KEY} \
                                -Dsonar.token=\$SONAR_AUTH_TOKEN \
                                -Dsonar.java.binaries=target/classes \
                                -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                withSonarQubeEnv('sonarqube') { script {
                    def status = 'NONE'
                    timeout(time: 5, unit: 'MINUTES') {
                        waitUntil(initialRecurrencePeriod: 10000) {
                            status = sh(returnStdout: true, script: '''
                                curl -s -u "$SONAR_AUTH_TOKEN:" "$SONAR_HOST_URL/api/qualitygates/project_status?projectKey=${SONAR_KEY}" \
                                  | sed -n 's/.*"status":"\([A-Z_]*\)".*/\1/p' | head -n1
                            ''').trim()
                            echo "Quality Gate status: ${status}"
                            return status in ['OK', 'ERROR', 'WARN']
                        }
                    }
                    if (status == 'ERROR') {
                        currentBuild.result = 'UNSTABLE'
                        echo '⚠️ Quality Gate en échec – build marqué UNSTABLE'
                    }
                } }
            }
        }

        stage('Docker Build – backend') {
            steps {
                sh """
                    docker build \
                        -f ${BACKEND_DIR}/Dockerfile \
                        -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        -t ${DOCKER_IMAGE}:latest \
                        ${BACKEND_DIR}
                """
            }
        }

        stage('Docker Build – frontend Angular') {
            when { environment name: 'BUILD_FRONTEND', value: 'true' }
            steps {
                sh """
                    docker build \
                        -t ${FRONT_IMAGE}:${IMAGE_TAG} \
                        -t ${FRONT_IMAGE}:latest \
                        ${FRONTEND_DIR}
                """
            }
        }

        stage('Docker Push (Docker Hub)') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest
                        if [ "${BUILD_FRONTEND}" = "true" ]; then
                          docker push ${FRONT_IMAGE}:${IMAGE_TAG}
                          docker push ${FRONT_IMAGE}:latest
                        fi
                        docker logout
                    '''
                }
            }
        }

        stage('Déploiement Docker Compose (Spring + MySQL + Angular)') {
            steps {
                sh '''
                    export IMAGE_TAG=${IMAGE_TAG}
                    PROFILE=""
                    [ "${BUILD_FRONTEND}" = "true" ] && PROFILE="--profile frontend"
                    docker compose $PROFILE pull --ignore-buildable 2>/dev/null || true
                    docker compose $PROFILE up -d --remove-orphans
                    docker compose $PROFILE ps
                '''
            }
        }

        stage('Smoke test & monitoring') {
            steps {
                sh '''
                    echo "Attente de l'application…"
                    for i in $(seq 1 36); do
                      if docker exec spring-app wget -qO- http://localhost:${APP_PORT}/actuator/health 2>/dev/null | grep -q '"UP"'; then
                        echo "✅ Backend UP"; break
                      fi
                      sleep 5
                    done
                    docker exec spring-app wget -qO- http://localhost:${APP_PORT}/actuator/health || (docker logs --tail 100 spring-app; exit 1)
                    echo; echo "Endpoint API :"
                    docker exec spring-app wget -qO- http://localhost:${APP_PORT}/entreprise/all | head -c 300 || true
                    echo; echo "Metrics Prometheus :"
                    docker exec spring-app wget -qO- http://localhost:${APP_PORT}/actuator/prometheus | head -n 5
                    curl -s -X POST http://prometheus:9090/-/reload || true
                '''
            }
        }

        stage('Nettoyage images') {
            steps { sh 'docker image prune -f --filter "until=72h" || true' }
        }
    }

    post {
        success {
            emailext(
                to: "${env.EMAIL_TO}",
                subject: "✅ [Jenkins] ${env.JOB_NAME} #${env.BUILD_NUMBER} - SUCCESS",
                mimeType: 'text/html',
                body: """
                    <h2 style="color:green">Build réussi ✅</h2>
                    <p><b>Job :</b> ${env.JOB_NAME}<br/>
                       <b>Build :</b> #${env.BUILD_NUMBER} (${env.GIT_SHORT})<br/>
                       <b>Images :</b> ${DOCKER_IMAGE}:${IMAGE_TAG}, ${FRONT_IMAGE}:${IMAGE_TAG}<br/>
                       <b>Backend :</b> <a href="http://${env.HOST_IP}:${env.APP_PORT}/actuator/health">http://${env.HOST_IP}:${env.APP_PORT}</a><br/>
                       <b>Frontend :</b> <a href="http://${env.HOST_IP}:${env.FRONT_PORT}">http://${env.HOST_IP}:${env.FRONT_PORT}</a><br/>
                       <b>SonarQube :</b> <a href="http://${env.HOST_IP}:9000/dashboard?id=${SONAR_KEY}">rapport</a><br/>
                       <b>Grafana :</b> <a href="http://${env.HOST_IP}:3000">dashboards</a></p>
                    <p><a href="${env.BUILD_URL}">Console Jenkins</a></p>
                """
            )
        }
        unstable {
            emailext(to: "${env.EMAIL_TO}",
                     subject: "⚠️ [Jenkins] ${env.JOB_NAME} #${env.BUILD_NUMBER} - UNSTABLE",
                     mimeType: 'text/html',
                     body: """<h2 style="color:orange">Build instable ⚠️</h2>
                              <p>Vérifier le Quality Gate SonarQube et les tests.</p>
                              <p><a href="${env.BUILD_URL}">Console Jenkins</a></p>""")
        }
        failure {
            emailext(to: "${env.EMAIL_TO}",
                     subject: "❌ [Jenkins] ${env.JOB_NAME} #${env.BUILD_NUMBER} - FAILED",
                     mimeType: 'text/html',
                     body: """<h2 style="color:red">Build échoué ❌</h2>
                              <p><a href="${env.BUILD_URL}console">Voir la console</a></p>
                              <pre>\${BUILD_LOG, maxLines=60, escapeHtml=true}</pre>""")
        }
        always {
            cleanWs(deleteDirs: true, notFailBuild: true,
                    patterns: [[pattern: 'backend/target/**', type: 'INCLUDE'],
                               [pattern: 'frontend/node_modules/**', type: 'INCLUDE']])
        }
    }
}

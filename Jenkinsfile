pipeline {
    agent any

    environment {
        IMAGE_NAME = "devsecops-vuln-app"
        CONTAINER_NAME = "devsecops-vuln-container"
        HOST_PORT = "5002"
        SONAR_URL = "http://sonarqube:9000"
        SONAR_PROJECT_KEY = "devsecops-flask-app"
    }

    stages {
        stage('Build') {
            steps {
                echo '=== Etapa Build: Construyendo imagen Docker y verificando sintaxis ==='
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
                sh "docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} python3 -m py_compile app.py test_app.py"
            }
        }

        stage('Test') {
            steps {
                echo '=== Etapa Test: Ejecutando pruebas unitarias con pytest ==='
                sh "docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} pytest -v"
            }
        }

        stage('Analyze') {
 	   steps {
      		 echo '=== Etapa Analyze: Análisis estático y de calidad con SonarQube ==='
       		 withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
           		 sh """
               			 docker run --rm --network devsecops-net \
                 			 --volumes-from jenkins \
              				 -w "${WORKSPACE}" \
                   			 -e SONAR_HOST_URL="${SONAR_URL}" \
                 			 -e SONAR_TOKEN="${SONAR_TOKEN}" \
                 			 sonarsource/sonar-scanner-cli \
                 			 -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                 			 -Dsonar.sources=. \
                 			 -Dsonar.scm.disabled=true
           		 """
       			 }
   		 }
	}

        stage('Deploy') {
	 steps {
	        echo '=== Etapa Deploy: Desplegando aplicación en red de prueba ==='
	        sh "docker rm -f ${CONTAINER_NAME} || true"
	        sh """
	            docker run -d \
	              --name ${CONTAINER_NAME} \
	              --network devsecops-net \
	              -p ${HOST_PORT}:5000 \
	              ${IMAGE_NAME}:latest
	        """
	        sh """
	            for i in \$(seq 1 15); do
	                if docker exec ${CONTAINER_NAME} python3 -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/hello?name=TEST').read().decode())"; then
	                    exit 0
	                fi
	                echo "Esperando que la app inicie... intento \$i"
	                sleep 1
	            done
	            docker logs ${CONTAINER_NAME}
	            exit 1
	        """
	    }
	}           
                
            
	stage('Security Test') {
            steps {
                echo '=== Etapa Security Test: OWASP Dependency-Check y OWASP ZAP ==='
                sh "mkdir -p ${WORKSPACE}/security-reports && chmod -R 777 ${WORKSPACE}/security-reports"
                withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]) {
                    sh """
                        docker run --rm \
                          --volumes-from jenkins \
                          owasp/dependency-check:latest \
                          --scan "${WORKSPACE}" \
                          --nvdApiKey "${NVD_API_KEY}" \
                          --format HTML \
                          --format JSON \
                          --out "${WORKSPACE}/security-reports" \
                          --project "DevSecOps-Flask-App" || true
                    """
                }
               
		sh """
                    docker run --rm --network devsecops-net \
                      --volumes-from jenkins \
                      -v /tmp/zap-wrk:/zap/wrk \
                      --entrypoint /bin/bash \
                      ghcr.io/zaproxy/zaproxy:stable \
                      -c "zap-baseline.py -t http://${CONTAINER_NAME}:5000/hello?name=TEST -r /zap/wrk/zap-report.html; cp /zap/wrk/zap-report.html \"${WORKSPACE}/security-reports/zap-report.html\" || true; chmod 666 \"${WORKSPACE}/security-reports/zap-report.html\" || true"
                """
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'security-reports/**', allowEmptyArchive: true
        }
        success {
            echo "Pipeline finalizado. App en http://localhost:${HOST_PORT}/hello?name=TEST y reportes en security-reports/"
        }
        failure {
            echo "Pipeline con fallos o alertas. Revisa el Console Output y los reportes."
        }
    }
}

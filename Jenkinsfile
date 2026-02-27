pipeline {
    agent any

    stages {
        stage('Cleanup') {
            steps {
                // Remove existing containers to avoid name conflict errors
                sh 'docker rm -f nginx-lb backend1 backend2 || true'
            }
        }

        stage('Deploy Backends') {
            steps {
                // Start two backend containers on the shared network
                sh 'docker run -d --name backend1 --network mynetwork backend-app'
                sh 'docker run -d --name backend2 --network mynetwork backend-app'
                
                // [cite: 82] Add a delay to let backends start before Nginx tries to find them
                sh 'sleep 5'
            }
        }

        stage('Deploy Nginx') {
            steps {
                //  Start Nginx on port 80 to avoid clashing with Jenkins on 8080
                sh 'docker run -d --name nginx-lb -p 80:80 --network mynetwork nginx'
                
                // [cite: 82] Add a delay after starting Nginx but before copying config
                sh 'sleep 2'
                
                // [cite: 80] Copy your custom configuration into the Nginx container
                // Note: Ensure the path 'CC_Lab-6/nginx/default.conf' matches your repo structure
                sh 'docker cp CC_Lab-6/nginx/default.conf nginx-lb:/etc/nginx/conf.d/default.conf'
                
                // Reload Nginx to apply the new load balancing configuration
                sh 'docker exec nginx-lb nginx -s reload'
            }
        }
    }

    post {
        success {
            echo 'Deployment successful! Visit http://localhost to test load balancing.'
        }
        failure {
            echo 'Pipeline failed. Check the Console Output for specific error details.'
        }
    }
}

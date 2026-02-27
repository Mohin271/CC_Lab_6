stage('Deploy Backends') {
    steps {
        sh 'docker run -d --name backend1 --network mynetwork backend-app'
        sh 'docker run -d --name backend2 --network mynetwork backend-app'
        // Wait 5 seconds to let backends start properly
        sh 'sleep 5' 
    }
}
stage('Deploy Nginx') {
    steps {
        // Run Nginx
        sh 'docker run -d --name nginx-lb -p 80:80 --network mynetwork nginx'
        // Wait 2 seconds for Nginx to initialize
        sh 'sleep 2'
        // Copy config and reload
        sh 'docker cp CC_LAB-6/nginx/default.conf nginx-lb:/etc/nginx/conf.d/default.conf'
        sh 'docker exec nginx-lb nginx -s reload'
    }
}

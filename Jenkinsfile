
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the website...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the website...'
                sh 'test -f index.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website to Apache...'
                sh 'sudo /usr/bin/cp index.html /var/www/html/index.html'
            }
        }
    }
}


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
                echo echo 'Deploying website to Apache...'
                sh 'sudo cp index.html /var/www/html/index.html'
                '
            }
        }
    }
}

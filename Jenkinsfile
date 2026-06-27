pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Compilando proyecto'
            }
        }

        stage('Test') {
            steps {
                sh './hello.sh'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Desplegando aplicación'
            }
        }

    }
}

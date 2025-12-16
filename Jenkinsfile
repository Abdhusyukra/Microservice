pipeline {
    agent any
    
    tools {
        // Harus sama dengan nama yang kita setting di langkah 3
        maven 'Maven3' 
        jdk 'JDK17'
    }

    stages {
        stage('Checkout') {
            steps {
                // Jenkins otomatis checkout code dari Git yang dikonfigurasi di Job
                echo 'Mengambil source code...'
            }
        }

        stage('Build & Test') {
            steps {
                echo 'Melakukan Build Maven...'
                // Build service 'buku' sebagai contoh test
                dir('buku') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
    }
}
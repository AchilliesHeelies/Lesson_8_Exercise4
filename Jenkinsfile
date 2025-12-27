pipeline {
    agent any
    
    stages {
        stage('Create File') {
            steps {
                echo 'Creating empty file...'
                sh 'touch empty_file.txt'
                sh 'ls -la'
            }
        }
        
        stage('Hello from Pipeline') {
            steps {
                echo 'Hello from Pipeline!'
            }
        }
    }
}

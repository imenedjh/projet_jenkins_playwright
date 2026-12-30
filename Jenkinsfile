pipeline {
    agent {
        docker {
            image 'mcr.microsoft.com/playwright:v1.66.1-noble'
            args'-u root --entrypoint='
        }
    }

    stages {
       
        stage('installer les dependances'){
            steps{
                sh "npm install"
            }
        }
         stage('verifier dependeance'){
            steps{
                sh "playwright --version"
            }
        }
        stage('lancer le test'){
            steps{
                echo "npx playwright test"
            }
        }
    }
}
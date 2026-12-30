pipeline {
    agent {
        docker {
            image 'playwright/chrome:playwright-1.56.1'
            args'-u root --entrypoint=' //ajouter toujours ça par defaut c'est dans la doc 
        }
    }

    stages {
        stage('verifier dependeance'){
            steps{
                sh "playwright --version"
            }
        }
        stage('installer les dependances'){
            steps{
                sh "npm install"
            }
        }
        stage('lancer le test'){
            steps{
                echo "npx playwright test"
            }
        }
    }
}
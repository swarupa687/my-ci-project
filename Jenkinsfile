pipeline {
    agent any

    triggers {
        githubPush()   // Auto-trigger on GitHub push
    }

    stages {
        stage('Build') {
            steps {
                echo "CI Pipeline Executed Successfully"
            }
        }
    }
}

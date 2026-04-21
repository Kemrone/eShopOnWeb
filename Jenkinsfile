pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        bat 'dotnet restore eShopOnWeb.sln'
        bat 'dotnet build eShopOnWeb.sln --no-restore'
      }
    }

    stage('Tests') {
      parallel {
        stage('Unit') {
          steps {
            bat 'dotnet test tests/UnitTests'
          }
        }

        stage('Integration') {
          steps {
            bat 'dotnet test tests/IntegrationTests'
          }
        }

        stage('Functional') {
          steps {
            bat 'dotnet test tests/FunctionalTests'
          }
        }

      }
    }

    stage('Deployment') {
      steps {
        bat 'dotnet publish eShopOnWeb.sln -o E:\\Projets\\Labo\\JenkinsTuto\\eShopOnWeb'
      }
    }

  }
}
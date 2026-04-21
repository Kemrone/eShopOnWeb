pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        bat 'dotnet restore eShopOnWeb.sln'
        bat 'dotnet build eShopOnWeb.sln --no-restore'
      }
    }

    stage('Unit') {
      steps {
        bat 'dotnet test tests/UnitTests'
        bat 'dotnet test tests/IntegrationTests'
        bat 'dotnet test tests/FunctionalTests'
      }
    }

    stage('Deployment') {
      steps {
        bat 'dotnet publish src\\Web\\Web.csproj -c Release -o E:\\Projets\\Labo\\JenkinsTuto\\eShopOnWeb\\Web'
      }
    }

  }
}
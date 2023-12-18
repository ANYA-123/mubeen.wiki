node('built-in')
{
    stage('ContinousDownload') 
    {
        git 'http://github.com/intelliqittrainings/maven.git'
    }
    stage('ContinousBuild') 
    {
        sh 'mvn package'
    }
    stage('ContinousDeployment') 
    {
        deploy adapters: [tomcat9(credentialsId: '8cf3162c-735b-4cdb-9e95-a7b6d6ab0cf9', path: '', url: 'http://172.31.0.245:8080')], contextPath: 'testapp', war: '**/*.war'
    }     
    stage('ContinousTesting')
    {
        git 'https://github.com/intelliqittrainings/FunctionalTesting.git'
        sh 'java -jar /home/ubuntu/.jenkins/workspace/ScriptedPipeline1/testing.jar'
    }
    stage('ContinousDelivery')
    {
        deploy adapters: [tomcat9(credentialsId: '8cf3162c-735b-4cdb-9e95-a7b6d6ab0cf9', path: '', url: 'http://172.31.2.239:8080')], contextPath: 'prodapp', war: '**/*.war'
        
    }    
    }
        
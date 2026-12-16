pipeline
{
  agent
  {
    label
    {
      label "built-in"
      customWorkspace "/mnt/vel-app"
    }
  }
  stages
  {
    stage("install httpd")
    {
      steps
      {
        echo "installing"
        sh "sudo yum install httpd -y"
      }
    }
    stage("start")
    {
      steps
      {
        sh "sudo service httpd start"
      }
    }
    stage("deploy")
    {
      steps
      {
        sh "sudo cp index.html /var/www/html"
        sh "sudo chmod -R 777 /var/www/html/index.html"
      }
    }
  }
}


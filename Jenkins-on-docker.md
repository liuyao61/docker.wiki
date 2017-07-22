# Steps on how to install Jenkins container on a Mac

1. Pull offical Jenkins docker container

    
    docker pull jenkins

2. Start jenkins container

    docker run -d -p 49001:8080 -v $PWD/jenkins:/var/jenkins_home:z -t --name=jenkins-master jenkins

_Note: -d start container in daemon mode to avoid jenkins log in standard out._
      _--name easy to remember your container's name_

### Jenkins_setup

### Install Jdk 8 
```
sudo apt-get install software-properties-common && \
sudo add-apt-repository ppa:webupd8team/java -y &&\
sudo apt update && \
sudo apt-get install openjdk-8-jdk -y
```


### * Ubuntu with root user:
```
  https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu:

   Step 1 — Installing Jenkins
    sudo wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -  && \
     sudo echo deb http://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list && \
    sudo apt-get update &&\
    sudo apt-get install jenkins -y

   Step 2 — Check  Jenkins status
     systemctl status jenkins

    
   Step3:   open the browser.
      http://hostname:8080
```

### * Centos or Redhat with root user:
1. https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Red+Hat+distributions
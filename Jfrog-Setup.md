### Install Jdk 8 
```
sudo apt-get install software-properties-common && \
sudo add-apt-repository ppa:webupd8team/java -y &&\
sudo apt update && \
sudo apt-get install openjdk-8-jdk -y
```
### Download Jfrog 
* wget https://bintray.com/jfrog/artifactory/download_file?file_path=jfrog-artifactory-oss-6.2.1.zip -o jfrog-artifactory-oss-6.2.1.zip

* ln -s artifactory-oss-6.2.1 jfrog
```
cd  /home/ubuntu/jfrog/bin
ubuntu@ip-172-31-5-173:~/jfrog/bin $ vi artifactory.default 
edit  file and reduce xmx value to 512m from 2g
```
* start artifacorty application : ./artifactory.sh
* Note : Add 8081 port to security group of cloud instance
* then start jenkins using : http://ap-south-1.compute.amazonaws.com:8081/artifactory

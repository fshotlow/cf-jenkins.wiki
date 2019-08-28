Install java, unzip, wget, and nano

```
yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel unzip wget nano
```

update localtime

```
mv /etc/localtime /etc/localtime.bak
ls -s /usr/share/zoneinfo/America/Chicago /etc/localtime
```

Set ssh-keygen for root. 

``ssh-keygen``

Install Jenkins

```
wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
yum install -y jenkins
systemctl start jenkins.service
```

goto browser `IP_address:8080`
Find jenkins inital password

``cat /var/lib/jenkins/secrets/initialAdminPassword``

Create admin user

Install plug-ins
- all GitHub plugins
- green balls
- blue ocean

Configure GitHub token

goto Install Ant
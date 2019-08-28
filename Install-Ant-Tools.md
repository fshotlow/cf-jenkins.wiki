add additional tools ant-contrib

```
wget https://sourceforge.net/projects/ant-contrib/files/ant-contrib/1.0b3/ant-contrib-1.0b3-bin.zip
unzip ant-contrib-1.0b3-bin.zip
```

move ant-contrib-1.0b3.jar to Jenkins tools

```
cp ant-contrib-1.0b3.jar /var/lib/jenkins/tools
chown -R jenkins:jenkins /var/lib/jenkins/tools
```

add JSCH jar

```
cd /opt/ant/lib
wget https://sourceforge.net/projects/jsch/files/jsch.jar/0.1.55/jsch-0.1.55.jar
```

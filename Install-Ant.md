```
wget http://mirror.cc.columbia.edu/pub/software/apache//ant/binaries/apache-ant-1.10.6-bin.zip
unzip apache-ant-1.10.6-bin.zip
mv apache-ant-1.10.6 /opt/
cd /opt/
ln -s /opt/apache-ant-1.10.6 ant

ls -s /opt/any/bin/ant /usr/bin/ant

```

add additional tools ant-contrib

```
wget https://sourceforge.net/projects/ant-contrib/files/ant-contrib/1.0b3/ant-contrib-1.0b3-bin.zip
unzip ant-contrib-1.0b3-bin.zip


cd /opt/ant/lib
wget https://sourceforge.net/projects/jsch/files/jsch.jar/0.1.55/jsch-0.1.55.jar
```
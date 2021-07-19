# Sonstiges

```
/etc/systemd/system/tomcat.service
```

```
systemctl daemon-reload 
systemctl status tomcat
systemctl start tomcat
systemctl stop tomcat
```

# Systemd Konfigurationsdatei

```
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

Environment=JAVA_HOME=/opt/devtools/java/jdk-12.0.1
Environment=CATALINA_PID=/opt/devtools/apache-tomcat/tomcat-prod/temp/tomcat.pid
Environment=CATALINA_HOME=/opt/devtools/apache-tomcat/tomcat-prod
Environment=CATALINA_BASE=/opt/devtools/apache-tomcat/tomcat-prod
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'
Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

ExecStart=/opt/devtools/apache-tomcat/tomcat-prod/bin/startup.sh
ExecStop=/opt/devtools/apache-tomcat/tomcat-prod/bin/shutdown.sh

User=tomcat
Group=tomcat
UMask=0007
RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```

# Deploy_to_EC2_server_from_Jenkins_Pipeline_CICD_Part3-

# Deploy_to_EC2_server_from_Jenkins_Pipeline_CICD_Part3

## Übersicht
Dieses Projekt implementiert eine **CI/CD-Pipeline für eine Java-Maven-Anwendung**, die:

- Die Maven-Projektversion automatisch inkrementiert  
- Das Maven-Artifact (`.jar`) baut  
- Ein Docker-Image erstellt und in Docker Hub pusht  
- Die Anwendung auf einem **EC2-Server** über Docker Compose deployed  
- Den Versionsupdate-Commit in GitLab dokumentiert  

Die Pipeline wird über **Jenkins** gesteuert und ist auf Wiederholbarkeit und Automatisierung ausgelegt.

(s. Jenkinsfile https://gitlab.com/coffeezon3/deploy_to_ec2_server_from_jenkins_pipeline_cicd_part3.git)

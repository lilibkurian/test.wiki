<p>yum install java-1.8*

#export JAVA_HOME=/usr/lib/jvm/
################# PATH for Java and Maven ###################
# User specific environment and startup programs
JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.191.b12-0.amzn2.x86_64/
M2_HOME=/opt/maven/apache-maven-3.6.0
M2=$M2_HOME/bin
PATH=$PATH:$JAVA_HOME:$M2_HOME:$M2:$HOME/bin

export PATH
#################################

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat/jenkins.repo
sudo rpm --import http://pkg.jenkins.io/redhat/jenkins.io.key

Reference link : https://pkg.jenkins.io/redhat/

# yum install jenkins
9,I
# services jenkins start

java --version
c34d3f8166934cd2817f30c4515dc90e

####### Maven ##########
cd /opt/maven/
wget http://mirrors.fibergrid.in/apache/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.tar.gz
tar -xvzf apache-maven-3.6.0-bin.tar.gz


############################################ Tomcat ############3
/opt/apache-tomcat-8.5.35/conf/tomcat-users.xml

  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <role rolename="manager-jmx"/>
  <role rolename="manager-status"/>
  <user username="admin" password="admin" roles="managet-gui, manager-script, manager-jmx, manager-status"/>
  <user username="deployer" password="deployer" roles="manager-script"/>
  <user username="tomcat" password="s3cret" roles="manager-gui"/>

########################################   Ansible ###############
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

yum install ansible -y

Configuration

1. Create a new user for ansible administrator & grant admin access to the user (Master and slave)
# useradd ansadmin
# passwd ansadmin
# visudo

2. Enable user login on all EC2 instances (Master & Slave)
# vi /etc/ssh/sshd_config
(PasswordAuthentication yes)

3. Login as a ansadmin user on the master and generate ssh key (Master)
# ssh-keygen

4. Copy keys to target servers(Master)
# ssh-copy-id <target-server>

5. Update target servers information on /etc/ansible/hosts file (Masster)
# echo "10.10.x.x" > /etc/ansible/hosts

Testing
run ansible command as a ansadmin user it should be successful (Master)
# ansible all -m ping


################################ SONARQube scanner ##########################################################
https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner

wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-3.2.0.1227-linux.zip


################################ Docker ####################################################################
install docker CE on CentoOS server instance. For RedHat only Docker EE available
1.Install required packages.

sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2
  
2.Use the following command to set up the stable repository.

sudo yum-config-manager \
   --add-repo \
   https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install docker-ce

sudo systemctl start docker

sudo docker run hello-world


--------------RedHat ------------------------------

RHEL/CentOS 6:
   # yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm
RHEL/CentOS 7:
   # yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

yum update
sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

--- Add Docker CE to yum repos 
sudo yum-config-manager \
   --add-repo \
   https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install -y http://mirror.centos.org/centos/7/extras/x86_64/Packages/container-selinux-2.55-1.el7.noarch.rpm

yum install docker-ce -y

</p>








# Provision RHEL VM

Login to google cloud and create a RHEL7 VM standard size

# Connect to VM from google cloudshell
`gcloud compute --project "<projectName>" ssh --zone "us-east1-b" "<instanceName>"`

# Install Vagrant

$sudo yum -y install https://releases.hashicorp.com/vagrant/2.2.3/vagrant_2.2.3_x86_64.rpm 

$sudo yum -y install ruby

$sudo yum -y install gcc 

$sudo vagrant plugin install vagrant-aws 

$sudo vagrant plugin install vagrant-google

$ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa

$sudo vagrant box add google.com https://github.com/mitchellh/vagrant-google/raw/master/google.box

# Create Vagrant file

# Start Vagrant

sudo vagrant up

# Login to VM

ssh -i "imsrv01.pem" ec2-user@ec2-34-221-179-241.us-west-2.compute.amazonaws.com








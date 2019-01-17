# Provision RHEL VM

Login to google cloud and create a RHEL7 VM standard size

# Install Vagrant

$sudo yum install https://releases.hashicorp.com/vagrant/2.2.0/vagrant_2.2.0_x86_64.rpm 

$sudo yum install ruby

$sudo yum install gcc 

$sudo vagrant plugin install vagrant-aws 

# Create Vagrant file

# Start Vagrant

sudo vagrant up

# Login to VM

ssh -i "imsrv01.pem" ec2-user@ec2-34-221-179-241.us-west-2.compute.amazonaws.com








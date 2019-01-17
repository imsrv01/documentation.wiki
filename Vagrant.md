# Provision RHEL VM

Login to google cloud and create a RHEL7 VM standard size

# Install Vagrant

$sudo yum install https://releases.hashicorp.com/vagrant/2.2.0/vagrant_2.2.0_x86_64.rpm 

$sudo yum install ruby

$sudo yum install gcc 

$sudo vagrant plugin install vagrant-aws 

# Create Vagrant file


# -*- mode: ruby -*-
# vi: set ft=ruby :

require 'vagrant-aws'

Vagrant.configure("2") do |config|
  config.vm.box = "dummy"

  config.vm.provider 'aws' do |aws, override|
    aws.access_key_id = "AKIAIQSCDGJNVV2UDDRQ"
    aws.secret_access_key = "o0zb7MLh3CIa7ZcuyhrYZvsuMDZBQk41UaMX8Vdg"
    aws.keypair_name = "imsrv01"

    aws.ami = "ami-036affea69a1101c9"
    aws.region = "us-west-2"
    aws.instance_type = "t2.micro"
    aws.security_groups = ["default"]

    override.ssh.username = "ec2-user"
    override.ssh.private_key_path = "/home/imsrv01/.ssh/imsrv01.pem"
  end
end







# launch-a-virtual-machine-VM-instance.
Understanding how cloud  virtual machine works.

1.log in to AWS console 
2.Search for EC2 instance 
3.Launch your instance 
4.fill in the folowwing information 
   Name of your instance 
   AMI= Ubuntu server 22.04 (free tier eligible )
   instance type = t2 micro
   key pair = create new key pair 
   network settings = allow SSH (PORT 22)
 5. Launch your instance 
 6. Go to EC2 -INSTANCES -RUNNING INSTANCES 
 7. Copy yuour public IPV4 address 
 
 CONNECT TO YOUR VIRTUAL MACHINE (VM) VIA SSH
1. Open your git
2. Run the following commands
    cd Downloads
chmod 400 (downloaded key pair)
ssh -i "aws-key.pem" ubuntu@<your-public-ip>   
ssh -i aws-key.pem ubuntu@3.92.150.101
Welcome to Ubuntu 22.04 LTS (GNU/Linux 5.x ...)


YOU HAVE FINALLYLAUNCHED YOUR VIRTUAL MACHINE AND CONNECTED TO YOUR INSTANCE VIA SSH


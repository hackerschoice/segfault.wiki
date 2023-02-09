These instructions are for administrators who like to provision a Segfault.net Server Centre (SSC) onto a newly created AWS instance. The step by step instructions turn a fresh (vanilla) AWS Instance into a Segfault.net Server Centre.  

This is how we deploy a SSC onto AWS.

Note: We use Route53 so that the user always connects to the nearest SSC. E.g. _segfault.net_ resolves to _us.segfault.net_ or _de.segfault.net_ depending on your physical location. You likely wont need this.

# 1. Create EBS volumes

Create 2 EBS volumes
1. 1TB, gp2, encrypted, name=sf
1. 1GB, gp2, encrypted, name=sf-config

# 2. Create an AWS instance

1. Launch a t3a.medium instance (Ubuntu, amd64).
1. Attach the 2 volumes (in order sf, sf-config).
1. Assign an Elastic IP to the instance.

# 3. Setup the instance

Log in to the instance.

Download the SSC source:
```shell
mkdir /home/ubuntu/src
cd /home/ubuntu/src
git clone https://github.com/hackerschoice/segfault.git
cd segfault
```

Format the volumes:
```shell
source provision/funcs_aws.sh
aws_fs_add /dev/nvme1n1 /sf
aws_fs_add /dev/nvme2n1 /sf/config
```

Continue reading [Installing the SSC](https://github.com/hackerschoice/segfault/wiki/Install-Segfault-Sever-Centre).




 

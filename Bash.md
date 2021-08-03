SSH from another server

    sudo ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -i "keypair.pem" ubuntu@ec2-13-212-20-142.ap-southeast-1.compute.amazonaws.com <<EOF
      sudo sed -i "/127.0.0.1:8069/a\\ server ${ip// /}:8069 weight=10;" /etc/nginx/sites-enabled/default
      sudo sed -i "/ip=(/a\\${ip// /}" /home/ubuntu/health_check.sh
      sudo service nginx reload
    EOF

Download and call api

    curl -H "Content-Type: application/json" -d '{"nama":"anjay"}' http://3.1.136.192:3000
    curl -O "https://data-publik.s3.ap-southeast-1.amazonaws.com/setup+odoo+sakinah/odoo.conf" -O "https://data-publik.s3.ap-southeast-1.amazonaws.com/setup+odoo+sakinah/keypair.pem" -O "https://data-publik.s3.ap-southeast-1.amazonaws.com/setup+odoo+sakinah/extra_addons.zip"

Another useful script

    sudo du -h -d 1
    sudo chmod 777 health_check.sh
    sudo chown -R odoo /mnt/odoo/odoo_data

    sudo sed -i "/ip=(/a\\${ip// /}" /home/ubuntu/health_check.sh
    tail -f /var/log/odoo/odoo-server.log
    yes yes | find sessions -mtime +2 -exec sudo rm {} \;
    sudo fio --randrepeat=1 --ioengine=libaio --direct=1 --gtod_reduce=1 --name=test --filename=test --bs=4k --iodepth=64 --size=2G --readwrite=randread
    (crontab -l && echo "* * * * * /home/ubuntu/health_check.sh > /home/ubuntu/health_check.log 2>&1") | crontab -


# For AWS

AWS Cloudwatch Agent (This will be replaced by prometheus)

    wget https://s3.amazonaws.com/amazoncloudwatch-agent/debian/amd64/latest/amazon-cloudwatch-agent.deb
    sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
    curl -O "https://data-publik.s3.ap-southeast-1.amazonaws.com/setup+odoo+sakinah/amazon-cloudwatch-agent.json"
    sudo cp amazon-cloudwatch-agent.json /opt/aws/amazon-cloudwatch-agent/etc
    sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch- 
    agent/etc/amazon-cloudwatch-agent.json
    sudo cp amazon-cloudwatch-agent.json /opt/aws/amazon-cloudwatch-agent/etc
    sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch- 
    agent/etc/amazon-cloudwatch-agent.json

AWS EFS

    sudo apt-get update
    sudo apt-get -y install git binutils
    git clone https://github.com/aws/efs-utils
    cd efs-utils
    ./build-deb.sh
    sudo apt-get -y install ./build/amazon-efs-utils*deb
    sudo mkdir -p /mnt/odoo
    sudo mount -t efs fs-4e17bf0e:/ /mnt/odoo
    sudo chown -R odoo /mnt/odoo/odoo_data
    sudo sed -i "\$a fs-4e17bf0e:/ /mnt/odoo efs _netdev,noresvport 0 0" /etc/fstab
    cd /
    umount /efs
    sudo bash -c "echo 15000 > /sys/class/bdi/0:$(stat -c '%d' efs)/read_ahead_kb"

AWS EBS

    sudo resize2fs /dev/nvme0n1p1
    sudo growpart /dev/nvme0n1 1
    lsblk
    df -hT

***

QZ-Tray

    chmod +x qz-tray-community-2.1.3.run
    sudo ./qz-tray-community-2.1.3.run* 
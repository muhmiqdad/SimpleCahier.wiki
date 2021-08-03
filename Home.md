    In this documentation I mention all the details to build this repo from the ground up
***

    sudo ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -i "keypair.pem" ubuntu@ec2-13-212-20-142.ap-southeast-1.compute.amazonaws.com <<EOF
        sudo sed -i "/127.0.0.1:8069/a\\ server ${ip// /}:8069 weight=10;" /etc/nginx/sites-enabled/default
        sudo sed -i "/ip=(/a\\${ip// /}" /home/ubuntu/health_check.sh
        sudo service nginx reload
        EOF

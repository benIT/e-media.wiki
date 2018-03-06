sudo apt-get update
sudo apt-get install -y openssh-sftp-server

adduser e-media

nano /etc/ssh/sshd_config

port 22
PermitRootLogin no
AllowUsers e-media
[...]
UsePAM yes
[...]
Match user e-media
        ChrootDirectory /home/debora95dftp/
        ForceCommand internal-sftp
        AllowTCPForwarding no


service ssh restart
chown root:e-media /home/e-media/
chmod -R g+w /home/e-media/
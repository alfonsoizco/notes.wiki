`sudo su
wget https://go.dev/dl/go1.17.3.linux-amd64.tar.gz
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.17.3.linux-amd64.tar.gz
echo -e "export PATH=\$PATH:/usr/local/go/bin" | tee -a /home/ec2-user/.bashrc`
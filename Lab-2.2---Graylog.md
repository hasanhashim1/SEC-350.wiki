First, we need to install Java to do that I used the following command:
1. sudo yum install java-11-openjdk-headless.x86_64
1. sudo yum install epel-release
1. sudo yum install pwgen

# MongoDB
To install Mongdb I used the following commands:
First I create a file called mongodb-org.repo. and I typed the following lines:
1. [mongodb-org-4.2]
1. name=MongoDB Repository
1. baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
1. gpgcheck=1
1. enabled=1
1. gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
* Now I ran the following command:
1. sudo yum install mongodb-org
1. sudo systemctl daemon-reload
1.sudo systemctl enable mongod.service
1. sudo systemctl start mongod.service


# Elasticsearch
To install elasticsearch I used the following command:
1. rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
1. Now I need to create a file called elasticsearch.repo in /etc/yum.repos.d/ and I added the following lines:
* [elasticsearch-7.x]
* name=Elasticsearch repository for 7.x packages
* baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
* gpgcheck=1
* gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
* enabled=1
* autorefresh=1
* type=rpm-md
1. Now we can install it but using: sudo yum install elasticsearch-oss
and make sure to moddfiy the /etc/elasticsearch/elasticearch.yml
1. uncomment the line action.auto_create_index: false
1. and follow this commands: sudo tee -a /etc/elasticsearch/elasticsearch.yml > 1. /dev/null <<EOT
1. cluster.name: graylog
1. action.auto_create_index: false
1. EO
Now we should start the services by using the following commands:
1. sudo systemctl daemon-reload
1. sudo systemctl enable elasticsearch.service
1. sudo systemctl restart elasticsearch.service

# GrayLog
Now we have everything ready to install graylog service:
1. sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
1. sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
1. sudo yum install graylog-server
1. Next we have to add a password to the fields password_secret and root_password_sha2. To add a password to the password_secret field run the commands:
1. SECRET=$(pwgen -s 96 1)
1. sudo -E sed -i -e 's/password_secret =.*/password_secret = '$SECRET'/' /etc/graylog/server/server.conf

* Now we need to add that password to root_password_sha2, I used the following commands:
1. PASSWORD=$(echo -n password | sha256sum | awk '{print }')
1. sudo -E sed -i -e 's/root_password_sha2 =.*/root_password_sha2 = '$PASSWORD'/' /etc/graylog/server/server.conf
* Now we need to add our IP address to http_bind_address in /etc/graylog/server/server.conf, just like following:
http_bind_address=172.16.50.5:9000
* Next we need to start the services by the following command:
1. sudo systemctl daemon-reload
1. sudo systemctl enable graylog-server.service
1. sudo systemctl start graylog-server.service

* Now we need to open port 9000 using the following commands:
1. sudo firewall-cmd --permanent --add-port=9000/tcp
1. sudo firewall-cmd --permanent --add-port=1514/udp
1. sudo firewall-cmd --reload

## On web01
we need to add the following in /etc/rsyslog.d/sec350.conf:

1. user.notice @172.16.50.5:1514
1. authpriv.* @172.16.50.5:1514

1. After that we need to restart the rsyslog by using: systemctl restart rsyslog

# On rw01
We need to proser to the IP address that set on Graylog:
1. http://172.16.50.5:9000
Next, we need to navigate to System>Input after that there were another drop-down menu then we need to pick Syslog UDP, and finally, we need to configure the following:
1. allow_override_date: true
1. bind_address: 0.0.0.0
1. expand_structured_data: false
1. force_rdns: false
1. number_worker_threads: 2
1. override_source: N/A
1. port: 1514
1. recv_buffer_size: 262144
1. store_full_message: true

* That's should do it!
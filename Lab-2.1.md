# how to turn on ssh and secure that ssh with rsa key-based authentication.
I used the following commands for that:
1. ssh-keygen -t RSA -C "sec350"
1. scp id_rsa.pub hasan@10.0.17.135:/home/hasan/.ssh/authorized_keys

I did that for both vyos and centos, I had some difficulties but in the end, I have done it correctly.
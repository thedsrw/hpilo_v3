A sufficiently old tech stack to be able to communicate with an HP iLO3.

See also <https://seveas.github.io/python-hpilo/index.html>

## check machine power state
```
$ docker run -t ghcr.io/thedsrw/hpilo_v3:latest  hpilo_cli -l Administrator -p <password> -j <ilo host> get_host_power_status
```

## ssh to the ilo
```
$ docker run --rm -it \
    ghcr.io/thedsrw/hpilo_v3:latest \
    ssh \
      -o KexAlgorithms=+diffie-hellman-group1-sha1 \
      -o HostKeyAlgorithms=+ssh-dss,ssh-rsa \
      -o PubkeyAcceptedKeyTypes=+ssh-dss,ssh-rsa \
      -o Ciphers=+aes128-cbc,3des-cbc,aes256-cbc \
      -o MACs=+hmac-sha1 \
      Administrator@<ilo host>

Administrator@<ilo host> password:
User:Administrator logged-in to 
iLO 3 Advanced 1.94 at Dec 06 2020
Server Name: hp
Server Power: On

</>hpiLO->
```

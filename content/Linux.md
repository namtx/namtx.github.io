##### Check disk usage

```bash
sudo du -d 1 -h
```

##### How to setup Basic Authentication for nginx?
https://www.digitalocean.com/community/tutorials/how-to-set-up-password-authentication-with-nginx-on-ubuntu-14-04

```
sudo sh -c "echo -n '==sammy==:' >> /etc/nginx/.htpasswd"
sudo sh -c "openssl passwd -apr1 >> /etc/nginx/.htpasswd"
sudo systemctl restart nginx.service
```

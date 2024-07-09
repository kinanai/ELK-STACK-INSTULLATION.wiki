# Install Nginx

Install by using this command.

```bash
sudo apt install nginx
```

## Run Nginx as reverse http proxy, to access Kibana on port 8888

Create a configuration file for Nginx.

```bash
sudo nano /etc/nginx/conf.d/kibana.conf
```

Add the following content inside the text editor:

```nginx
  upstream kibana {
    server 127.0.0.1:5601;
    keepalive 15;
  }

  server {
    listen 8888;
    location / {
      proxy_pass http://kibana;
      proxy_redirect off;
      proxy_buffering off;
      proxy_http_version 1.1;
      proxy_set_header Connection "Keep-Alive";
      proxy_set_header Proxy-Connection "Keep-Alive";
    }
  }
```

## Restart the services to recognize the new configuration

1. Restart Nginx by running:

```bash
sudo service nginx restart
```

2. Restart the Kibana service with the command:

```bash
sudo service kibana restart
```

## Check service status

```bash
sudo service nginx status
```

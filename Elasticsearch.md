# Install ELK 8.2.0

Update the list of available packages and their versions before starting.

```bash
sudo apt update
```

Download the Debian package for Elasticsearch v8.2.0.

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.2.0-amd64.deb
```

Download the hash package for Elasticsearch v8.2.0.

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.2.0-amd64.deb.sha512
```

Check the integrity.

```bash
shasum -a 512 -c elasticsearch-8.2.0-amd64.deb.sha512
```

Package install.

```bash
sudo dpkg -i elasticsearch-8.2.0-amd64.deb
```

Run elasticsearch service.

```bash
sudo service elasticsearch start
```

Check service status.

```bash
sudo service elasticsearch status
```

## Password

Resets the password of the ***elastic user*** to an auto-generated value and prints the new password in the console.

```bash
sudo bin/elasticsearch-reset-password -u elastic
```

## CA certificate

When you start Elasticsearch for the first time. A CA certificate is generated and stored on disk at:

```bash
/etc/elasticsearch/certs/http_ca.crt
```

The fingerprint of this certificate is also output to the terminal.

## FingerPrint

 To obtain the fingerprint of the security certificate running the following command.

```bash
 sudo openssl x509 -fingerprint -sha256 -in /etc/elasticsearch/certs/http_ca.crt|\
  grep Fingerprint|cut -d  '=' -f2| tr -d ':'|tr A-Z a-z
```

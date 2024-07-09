# Install Kibana 8.2.0

Download the Debian package for Kibana v8.2.0.

```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-8.2.0-amd64.deb
```

Check the integrity.

```bash
shasum -a 512 kibana-8.2.0-amd64.deb
```

Package install.

```bash
sudo dpkg -i kibana-8.2.0-amd64.deb
```

Generate an enrollment token for Kibana.

```bash
sudo bin/elasticsearch-create-enrollment-token -s kibana
```

## Run kibana service

```bash
sudo service kibana start
```

Check kibana status.

```bash
sudo service kibana status
```

## For verification code (restart kibana to generate a new code)

```bash
sudo service kibana restart
```

```bash
sudo bin/kibana-verification-code
```

# Install filebeat agent

Install by using this commands.

```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.2.3-amd64.deb
```

```bash
sudo dpkg -i filebeat-8.2.3-amd64.deb
```

## Connections to Elasticsearch and Kibana

Set the connection information in ***filebeat.yml***

```bash
sudo nano /etc/filebeat/filebeat.yml
```

```yaml
reload.enabled: true

setup.dashboards.enabled: true

setup.kibana:
  host: "localhost:5601"

output.elasticsearch:
  
  hosts: ["localhost:9200"]
  protocol: "https"

  username: "elastic"
  password: <password>

  ssl:
    enabled: true
    ca_trusted_fingerprint: "1098777b071432558833a9144d3447627b70866fdc5f914903c7d5c6663eda34"
```

## Enable and configure data collection modules

Collect log data with Filebeat by data collection modules.
To see the list of available modules, run:

```bash
sudo filebeat modules list
```

- Enables the nginx config in the ***/etc/filebeat/modules.d*** directory.

```bash
sudo filebeat modules enable nginx
```

Then check ***nginx.yml***:

```bash
sudo nano /etc/filebeat/modules.d/nginx.yml
```

```yaml
- module: nginx
  access:
    enabled: true
  error:
    enabled: true
  ingress_controller:
    enabled: true
```

- Enable audit modules:

```bash
sudo filebeat modules enable auditd
```

Then check ***auditd.yml***:

```bash
sudo nano /etc/filebeat/modules.d/auditd.yml
```

```yaml
- module: auditd
  log:
    enabled: true
```

- System module is already enabled so checking ***system.yml***:

```bash
sudo nano /etc/filebeat/modules.d/system.yml
```

```yaml
- module: system
  syslog:
    enabled: true

  auth:
    enabled: true
```

### Set up assets

Filebeat comes with predefined assets for parsing, indexing, and visualizing your data. To load these assets:

```bash
sudo filebeat setup -e
```

### Start Filebeat

```bash
sudo service filebeat start
```

### Check service status

```bash
sudo service filebeat status
```

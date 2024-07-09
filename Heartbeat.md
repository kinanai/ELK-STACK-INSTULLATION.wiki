# Install Heartbeat agent

Install by using this commands.

```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/heartbeat/heartbeat-8.2.3-amd64.deb
```

```bash
sudo dpkg -i heartbeat-8.2.3-amd64.deb
```

## Connections to Elasticsearch and Kibana

Set the connection information in ***heartbeat.yml***

```bash
sudo nano /etc/heartbeat/heartbeat.yml
```

```yaml
heartbeat.monitors:
- type: http
  enabled: true
  id: kibana-monitor
  name: Kibana Monitor
  urls: ["http://localhost:5601"]
  schedule: '@every 10s'
  
- type: http
  enabled: true
  id: elastic-monitor
  name: Elastic Monitor
  urls: ["https://localhost:9200"]
  schedule: '@every 10s'
  username: elastic
  password: o5zeTKmUGDpVnP8BOkiI
  ssl:
    enabled: true
    ca_trusted_fingerprint: "1098777b071432558833a9144d3447627b70866fdc5f914903c7d5c6663eda34"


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

### Set up assets

Heartbeat comes with predefined assets for parsing, indexing, and visualizing your data. To load these assets :

```bash
sudo heartbeat setup -e
```

### Start Heartbeat

```bash
sudo service heartbeat start
```

### Check service status

```bash
sudo service heartbeat-elastic status
```

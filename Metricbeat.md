# Install metircbeat agent

Install by using this commands.

```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-8.2.3-amd64.deb
```

```bash
sudo dpkg -i metricbeat-8.2.3-amd64.deb
```

## Connections to Elasticsearch and Kibana

Set the connection information in ***metricbeat.yml***

```bash
sudo nano /etc/metricbeat/metricbeat.yml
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

## Enable and configure metrics collection modules

Metricbeat uses modules to collect metrics. Each module defines the basic logic for collecting data from a specific service. A module consists of metricsets that fetch and structure the data

To see the list of available modules, run:

```bash
sudo metricbeat modules list
```

Enables the nginx config in the ***/etc/metricbeat/modules.d*** directory.

```bash
sudo metricbeat modules enable nginx
```

Then check ***nginx.yml***

```bash
sudo nano /etc/metricbeat/modules.d/nginx.yml
```

```yaml
- module: nginx

  metricsets:
    - stubstatus
  period: 10s
  hosts: ["http://localhost:8888"]
```

If you accept the default configuration without enabling additional modules, Metricbeat collects system metrics only.

### Set up assets

Metricbeat comes with predefined assets for parsing, indexing, and visualizing your data. To load these assets:

```bash
sudo metricbeat setup -e
```

### Start Metricbeat

```bash
sudo service metricbeat start
```

### Check service status

```bash
sudo service metricbeat status
```

# Release notes - v0.3.0 - March 2, 2017

## What's new

* new framework to write and manage workers. Workers are used to pull inventory information, to preprocess the events, store them and filter them.
* integration of [logstash](https://www.elastic.co/products/logstash) as a source of events.
* `nagios` contrib app to generate `Zentral` events from nagios event handlers.
* the `jss` contrib app has been renamed to `jamf`

## Backward incompatible changes affecting deployments

### rename the jss app to jamf app

In the `apps` section of `base.json`, change `zentral.contrib.jss` to `zentral.contrib.jamf`.

You can add `zentral.contrib.nagios` if you need it.


### new workers service & prometheus service discovery

All the workers are launched from the same `django` command: `runworkers`. We introduced a service discovery system to allow `prometheus` to find the different workers.

1. Add the `/home/zentral/conf/prometheus_sd/` folder with `zentral` as the owner. This is where the `runworkers` command will output the `prometheus` configuration for each worker.

2. Remove the old services.

    ```bash
    sudo systemctl disable zentral_store_worker \
                           zentral_processor_worker \
                           zentral_inventory_worker
    ```

3. Create the new service file `/etc/systemd/system/zentral_workers.service`:

    ```ini
    [Unit]
    Description=Zentral Workers
    
    [Service]    
    User=zentral
    Environment="ZENTRAL_CONF_DIR=/home/zentral/conf"
    WorkingDirectory=/home/zentral/app/releases/current
    ExecStart=/home/zentral/app/venv/bin/python server/manage.py runworkers --prometheus-sd-file /home/zentral/conf/prometheus_sd/workers.yml --prometheus-base-port 8100
    
    [Install]
    WantedBy=default.target
    ```

4. Enable and start the new service

    ```bash
    sudo systemctl enable zentral_workers && sudo sudo systemctl start zentral_workers
    ```

    The `/home/zentral/conf/prometheus_sd/workers.yml` configuration should be present now.


5. Update the `/opt/prometheus/prometheus.yml` configuration.

    ```yaml
    global:
      scrape_interval: 15s
      evaluation_interval: 15s
      scrape_timeout: 10s

    scrape_configs:
      - job_name: 'prometheus'
        metrics_path: '/prometheus/metrics'
        static_configs:
          - targets: ['localhost:9090']

      - job_name: 'zentral_inventory'
        metrics_path: '/inventory/prometheus_metrics/'
        bearer_token: 'YOUR_BEARER_TOKEN'
        scrape_interval: 60s
        static_configs:
          - targets: ['localhost:8000']

      - job_name: 'zentral_workers'
        file_sd_configs:
          - files:
            - '/home/zentral/conf/prometheus_sd/workers.yml'
    ```
    
6. restart prometheus

    ```bash
    sudo systemctl restart prometheus
    ```

## logstash

1. Install logstash

    ```bash
    sudo apt install logstash
    ```
    
2. Copy the jamf beat configuration
    
    ```bash
    sudo cp /home/zentral/app/releases/current/conf/logstash/docker/logstash/jamf_beat.cfg \
            /etc/logstash/conf.d/
    ```
    
3. Configure the certificate and key in `/etc/logstash/conf.d/jamf_beat.cfg`

4. Enable and start logstash

    ```bash
    /bin/systemctl daemon-reload && /bin/systemctl enable logstash.service && /bin/systemctl start logstash
    ```
# Internet Pi

[![CI](https://github.com/sgibson91/internet-pi/actions/workflows/ci.yml/badge.svg)](https://github.com/sgibson91/internet-pi/actions/workflows/ci.yml)

**A Raspberry Pi Configuration for Internet connectivity**

I have had a couple Pis doing random Internet-related duties for years. It's finally time to formalize their configs and make all the DNS/ad-blocking/monitoring stuff encapsulated into one Ansible project.

So that's what this is.

## Features

**Internet Monitoring**: Installs Prometheus and Grafana, along with a few Docker containers to monitor your Internet connection with Speedtest.net speedtests and HTTP tests so you can see uptime, ping stats, and speedtest results over time.

![Internet Monitoring Dashboard in Grafana](images/internet-monitoring.png)

**Pi-hole**: Installs the Pi-hole Docker configuration so you can use Pi-hole for network-wide ad-blocking and local DNS. Make sure to update your network router config to direct all DNS queries through your Raspberry Pi if you want to use Pi-hole effectively!

![Pi-hole on the Internet Pi](images/pi-hole.png)

**Tailscale** (optional): Installs [Tailscale](https://tailscale.com/) from its apt repository so you can reach your Pi securely from anywhere on your tailnet. Disabled by default, and only supported on Debian-family systems (including Raspberry Pi OS and Ubuntu).

**IMPORTANT NOTE**: If you use the included Internet monitoring, it will download a decently-large amount of data through your Internet connection on a daily basis. Don't use it, or tune the `internet-monitoring` setup to not run the speedtests as often, if you have a metered connection!

## Recommended Pi and OS

You should use a Raspberry Pi 4 model B or better. The Pi 4 and later generations of Pi include a full gigabit network interface and enough I/O to reliably measure fast Internet connections.

Older Pis work, but have many limitations, like a slower CPU and sometimes very-slow NICs that limit the speed test capability to 100 Mbps or 300 Mbps on the Pi 3 model B+.

Other computers and VMs may run this configuration as well, but it is only regularly tested on a Raspberry Pi.

The configuration is tested against Raspberry Pi OS, both 64-bit and 32-bit, and runs great on that or a generic Debian installation.

It should also work with Ubuntu for Pi, or Arch Linux, but has not been tested on other operating systems.

On 32-bit systems, the Internet monitoring setup requires `libseccomp2` 2.4.4 or newer. Use Raspberry Pi OS Bullseye or newer; Debian Buster is end of life and the playbook will stop with an error if it finds an older `libseccomp2`.

## Setup

  1. [Install Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html). The easiest way (especially on Pi or a Debian system) is via Pip:
     1. (If on Pi/Debian): `sudo apt-get install -y python3-pip`
     2. (Everywhere): `pip3 install ansible`
     3. If you get an error like "externally-managed-environment", follow [this guide to fix it](https://www.jeffgeerling.com/blog/2023/how-solve-error-externally-managed-environment-when-installing-pip3), then run `pip3 install ansible` again.
     4. Make sure Ansible is in your PATH: `export PATH=$PATH:~/.local/bin` (and consider [adding it permanently](https://askubuntu.com/a/1113838)).
  2. Clone this repository: `git clone https://github.com/geerlingguy/internet-pi.git`, then enter the repository directory: `cd internet-pi`.
  3. Install requirements: `ansible-galaxy collection install -r requirements.yml` (if you see `ansible-galaxy: command not found`, restart your SSH session or reboot the Pi and try again)
  4. Make copies of the following files and customize them to your liking:
     - `example.inventory.ini` to `inventory.ini` (replace IP address with your Pi's IP, or comment that line and uncomment the `connection=local` line if you're running it on the Pi you're setting up).
     - `example.config.yml` to `config.yml`
  5. Run the playbook: `ansible-playbook main.yml`

> **If running locally on the Pi**: You may encounter an error like "Error while fetching server API version" or "connect: permission denied". If you do, please either reboot or log out and log back in, then run the playbook again. If you continue to receive a "permission denied while trying to connect to the Docker daemon socket" error, then you may need to first add your user to the `docker` user group: `sudo usermod -aG docker $USER`, as outlined in the [Docker documentation](https://docs.docker.com/engine/install/linux-postinstall/).

## Usage

### Pi-hole

Visit the Pi's IP address (e.g. http://192.168.1.10/admin) and use the `pihole_password` you configured in your `config.yml` file. An existing pi-hole installation can be left unaltered by disabling the setup of this project's installation in your `config.yml` (`pihole_enable: false`)

### Grafana

Visit the Pi's IP address with port 3030 (e.g. http://192.168.1.10:3030/), and log in with username `admin` and the password `monitoring_grafana_admin_password` you configured in your `config.yml`.

To find the dashboard, navigate to Dashboards, click Browse, then go to the Internet connection dashboard. If you star this dashboard, it will appear on the Grafana home page.

> Note: The `monitoring_grafana_admin_password` is only used the first time Grafana starts up; if you need to change it later, do it via Grafana's admin UI.

### Prometheus

A number of default Prometheus job configurations are included out of the box, but if you would like to add more to the `prometheus.yml` file, you can add a block of text that will be added to the end of the `scrape_configs` using the `prometheus_extra_scrape_configs` variable, for example:

```yaml
prometheus_extra_scrape_configs: |
  - job_name: 'customjob'
    scrape_interval: 5s
    static_configs:
      - targets: ['192.168.1.1:9100']
```

You can also add more targets to monitor via the node exporter dashboard, say if you have a number of servers or other Pis you want to monitor on this instance. Just add them to the list, after the `nodeexp:9100` entry for the main Pi:

```yaml
prometheus_node_exporter_targets:
  - 'nodeexp:9100'
  # Add more targets here
  - 'another-server.local:9100'
```

### Tailscale

Set `tailscale_enable: true` in your `config.yml`. To log in automatically, generate an [auth key](https://login.tailscale.com/admin/settings/keys) and set it as `tailscale_authkey`. Otherwise, leave it empty and run `sudo tailscale up` on the Pi after the playbook finishes.

```yaml
tailscale_enable: true
tailscale_authkey: 'tskey-auth-...'  # optional
tailscale_ssh: false                 # set true to enable Tailscale SSH
tailscale_extra_args: ''             # e.g. '--advertise-exit-node'
```

> Note: `tailscale_authkey` is stored in plain text in `config.yml`. Keep that file out of version control, or encrypt it with `ansible-vault`. The key is only used when the Pi is not already connected to a tailnet, so changing `tailscale_authkey`, `tailscale_ssh` or `tailscale_extra_args` later does not re-run `tailscale up`. Apply changes on the Pi with `sudo tailscale up` or `sudo tailscale set`.

#### Grafana as a Tailscale Service (optional)

Set `tailscale_grafana_service: true` (requires `monitoring_enable` and `tailscale_enable`) to publish Grafana at `https://<name>.<tailnet>.ts.net` using [Tailscale Services](https://tailscale.com/kb/1552/tailscale-services). The playbook defines the Service, runs `tailscale serve` to proxy it to Grafana on `127.0.0.1:3030`, and approves the Pi as a host.

```yaml
tailscale_grafana_service: true
tailscale_grafana_service_name: grafana          # becomes https://grafana.<tailnet>.ts.net
tailscale_api_key: 'tskey-api-...'               # API access token
tailscale_service_tags: ['tag:internet-pi']
```

Do these once in the [Tailscale admin console](https://login.tailscale.com/admin) first:

1. Declare the tag under `tagOwners` in the [access controls](https://login.tailscale.com/admin/acls/file), e.g. `"tag:internet-pi": ["autogroup:admin"]`.
2. Generate a reusable [auth key](https://login.tailscale.com/admin/settings/keys) with that tag and use it as `tailscale_authkey`. Services are hosted by tagged devices. If the Pi is already logged in, run `sudo tailscale up --advertise-tags=tag:internet-pi` on it instead.
3. Generate an API access token on the same page and use it as `tailscale_api_key`. This is a different credential from the auth key and cannot be tagged. Tokens expire after at most 90 days.
4. Add a grant to the `grants` section of your policy so your devices can reach the Service. Tailscale denies traffic by default, so without this the Service exists but nobody can connect. `dst` must match `tailscale_grafana_service_name`:

   ```json
   {
     "src": ["autogroup:member"],
     "dst": ["svc:grafana"],
     "ip":  ["443"]
   }
   ```
5. Enable MagicDNS and HTTPS certificates on the DNS page.

Tailscale Services is a newer Tailscale feature, so check that it is available for your tailnet and client version.

### PoE HAT fan

The official Raspberry Pi PoE and PoE+ HAT fans spin up at around 40°C by default. Set `poe_fan_enable: true` to write [quieter fan thresholds](https://www.jeffgeerling.com/blog/2021/taking-control-pi-poe-hats-overly-aggressive-fan/) to the Pi's boot config (`/boot/firmware/config.txt` on Bookworm, `/boot/config.txt` otherwise). Adjust the four step temperatures (in °C) with `poe_fan_temps`. A reboot is needed for the change to take effect. The playbook does this automatically as its last task when run against a remote Pi, only if the settings changed. When run locally on the Pi (`connection=local`), it won't reboot, so reboot the Pi yourself.

## Updating

### pi-hole

To upgrade Pi-hole to the latest version, run the following commands:

```bash
cd ~/pi-hole # 
docker compose pull             # pulls the latest images
docker compose up -d --no-deps  # restarts containers with newer images
docker system prune --all       # deletes unused images
```

### Configurations and internet-monitoring images

Upgrades for the other configurations are similar (go into the directory, and run the same `docker compose` commands. Make sure to `cd` into the `config_dir` that you use in your `config.yml` file.

Alternatively, you may update the initial `config.yml` in the the repo folder and re-run the main playbook: `ansible-playbook main.yml`. At some point in the future, a dedicated upgrade playbook may be added, but for now, upgrades may be performed manually as shown above.

## Backups

A guide for backing up the configurations and historical data will be posted here as part of [Issue #194: Create Backup guide](https://github.com/geerlingguy/internet-pi/issues/194).

## Uninstall

To remove `internet-pi` from your system, run the following commands (assuming the default install location of `~`, your home directory):

```bash
# Enter the internet-monitoring directory.
cd ~/internet-monitoring

# Shut down internet-monitoring containers and delete data volumes.
docker compose down -v

# Enter the pi-hole directory.
cd ~/pi-hole

# Shutdown pi-hole containers and delete data volumes.
docker compose down -v

# Delete all the unused container images, volumes, etc. from the system.
docker system prune -af
```

You can then delete the `internet-monitoring`, `pi-hole`, etc. folders and everything will be gone from your system.

If you enabled Tailscale, remove it too:

```bash
sudo tailscale down
sudo apt-get remove -y tailscale
sudo rm /etc/apt/sources.list.d/tailscale.sources
```

You can also delete the Pi from your [Tailscale admin console](https://login.tailscale.com/admin/machines).

## License

MIT

## Author

This project was created in 2021 by [Jeff Geerling](https://www.jeffgeerling.com/).

# Init

This directory contains init system examples, following the `golang-standards/project-layout` recommendation for `/init`.

## systemd

An example unit file is available at `init/systemd/ses-sidecar.service`.

### Install example

```bash
sudo groupadd --system ses-sidecar
sudo useradd --system --no-create-home --gid ses-sidecar --shell /usr/sbin/nologin ses-sidecar
sudo install -D -m 0644 init/systemd/ses-sidecar.service /etc/systemd/system/ses-sidecar.service
sudo mkdir -p /etc/ses-sidecar
sudo cp /path/to/your/ses-sidecar.env /etc/ses-sidecar/ses-sidecar.env
sudo systemctl daemon-reload
sudo systemctl enable --now ses-sidecar
```

### Minimal env file example

Create `/etc/ses-sidecar/ses-sidecar.env`:

```bash
ADDR=127.0.0.1:1025
AWS_REGION=eu-west-1
```

Credentials can come from the host IAM role, instance profile, or standard AWS credential sources.

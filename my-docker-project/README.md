# Docker Launchpad

A small static website served by Nginx in a Docker container.

## Run locally



From this directory, with Docker running:

```sh
docker build -t docker-launchpad .
docker run --rm -p 8080:80 docker-launchpad
```

Visit http://localhost:8080. Press Ctrl+C to stop the container.

## Deploy to EC2 with GitHub Actions

The root `.github/workflows/cicd.yml` workflow calls `build.yml` to build and test
the image, then transfers it as a GitHub Actions artifact to `deploy.yml`. On
pushes to `main` and manual runs on `main`, the deployment job loads the image
over SSH and replaces the `docker-launchpad` container on EC2. Pull requests
build and test but do not deploy. This workflow does not publish to a registry.
sudo usermod -aG docker ubuntu
Pull-request builds use a GitHub-hosted runner. Other builds use a Linux x64
self-hosted runner labeled `ec2`; register it with Docker access before running
the workflow. The deployment job still connects to EC2 over SSH.

Routing pull requests to a GitHub-hosted runner is not a security boundary: a
workflow modified by untrusted code could select the self-hosted runner. Use
self-hosted runners only with trusted workflows and repository access, and avoid
exposing a persistent privileged runner to untrusted pull requests.

### Prepare EC2

1. Use an x86_64 Linux instance with a reachable public IP or DNS name. For
   Amazon Linux 2023, connect to it and install Docker and curl:

   ```sh
   sudo dnf install -y docker curl
   sudo systemctl enable --now docker
   sudo -n docker info
   ```

   The last command must succeed without a password for the SSH user. Docker
   access through sudo is highly privileged; protect the SSH key accordingly.
2. Allow inbound HTTP on port 80 for your visitors. Allow SSH on port 22 only
   from approved runner egress addresses. GitHub-hosted runner addresses can
   change; arrange a maintained allowlist or controlled egress before deploying.
   Do not assume your personal IP allowlist also permits GitHub runners.
3. Ensure port 80 is available. If a container named `docker-launchpad` exists,
   deployment stops and removes it. Replacing it causes brief downtime; there is
   no automatic rollback.

### Configure repository secrets

In GitHub, open **Settings > Secrets and variables > Actions** and add:

| Secret | Value |
| --- | --- |
| `EC2_HOST` | The instance's public IPv4 address or DNS name, without a port. |
| `EC2_USER` | SSH username, such as `ec2-user` on Amazon Linux. |
| `EC2_SSH_KEY` | The complete private key authorized for that user. |
| `EC2_KNOWN_HOSTS` | A verified SSH known-hosts line for exactly the value of `EC2_HOST`. |

Obtain the host key through a trusted connection such as EC2 Instance Connect.
On the instance, run the following, replacing the placeholder with the exact
`EC2_HOST` value:

```sh
printf '%s ' 'YOUR_EC2_PUBLIC_IP_OR_DNS'
sudo cat /etc/ssh/ssh_host_ed25519_key.pub
```

Copy the resulting single line into `EC2_KNOWN_HOSTS`. Verify the key through a
trusted channel; do not disable SSH host-key checking. Never commit or share the
private key in the repository or workflow logs.

Push the workflows and project to `main`, then watch **Actions > CI/CD**. Once
deployment succeeds, visit `http://YOUR_EC2_PUBLIC_IP`. For production traffic,
configure HTTPS separately. The workflow retains image artifacts for one day.

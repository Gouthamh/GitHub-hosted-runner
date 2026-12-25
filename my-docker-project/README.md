# Docker Launchpad

A small static website served by Nginx in a Docker container.

## Run locally

From this directory, with Docker running:

```sh
docker build -t docker-launchpad .
docker run --rm -p 8080:80 docker-launchpad
```

Visit http://localhost:8080. Press Ctrl+C to stop the container.

## GitHub Actions

The workflows are in the repository root's `.github/workflows` directory and build
the site from `my-docker-project`. Push the repository with `main` as its default
branch. The CI workflow builds and tests the image on pull requests and pushes to `main`.
After a successful push build on `main`, the publish workflow pushes the image to
GitHub Container Registry as `ghcr.io/<owner>/<repository>:latest` and with the
commit SHA as a second tag. It can also be started manually from the Actions tab.

The workflow uses the built-in `GITHUB_TOKEN` with package write permission; no
additional secret is required. Check the repository's Actions permissions if publishing
is blocked. New container packages may be private by default; change the package
visibility or authenticate with GitHub to pull it. Publishing an image does not
deploy a running container.

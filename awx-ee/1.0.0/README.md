# AWX execution environment

This image provides Ansible Core 2.19.15, Ansible Runner, Receptor, Ansible
collections and Python libraries for cloud and database automation, AWS CLI,
and `kubectl`. It builds from the official Debian-based Python image.

Build and verify the image from the repository root:

```sh
docker buildx build --platform linux/amd64 --load --tag webratio/awx-ee:1.0.0 awx-ee/1.0.0
docker run --rm webratio/awx-ee:1.0.0 ansible-galaxy collection list
docker run --rm webratio/awx-ee:1.0.0 python3.11 -m pip check
```

Build and publish both Linux architectures:

```sh
docker buildx build --platform linux/amd64,linux/arm64 --provenance=false --tag webratio/awx-ee:1.0.0 --push awx-ee/1.0.0
```

In AWX, register `docker.io/webratio/awx-ee:1.0.0` as an execution environment
and select it in your job templates.

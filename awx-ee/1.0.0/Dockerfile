FROM public.ecr.aws/aws-cli/aws-cli:2.44.4 AS aws-cli
FROM quay.io/ansible/receptor:v1.6.11@sha256:dc09d5ebd12668eaaf230313d537704a6ccc674d328bf657c422b6baa22e9a05 AS receptor

FROM docker.io/library/python:3.11.18-slim-bookworm@sha256:239247b4474bd06f64928957080b8b3f0e6b889288c1d1c9cbe77ad489628254 AS python-base

# Azure's uAMQP dependency lacks an arm64 wheel and its vendored code requires CMake 3.x.
FROM python-base AS uamqp-wheel
ARG TARGETARCH
RUN set -eux; \
    mkdir /wheels; \
    if [ "$TARGETARCH" = arm64 ]; then \
      apt-get update; \
      apt-get install -y --no-install-recommends build-essential libcurl4-openssl-dev libssl-dev pkg-config uuid-dev; \
    fi
RUN set -eux; \
    if [ "$TARGETARCH" = arm64 ]; then \
      printf '%s\n' 'cmake<4' > /tmp/build-constraints.txt; \
      PIP_CONSTRAINT=/tmp/build-constraints.txt \
        python3.11 -m pip wheel --no-cache-dir --no-deps --wheel-dir /wheels uamqp==1.6.11; \
    fi

FROM python-base

ARG TARGETARCH
ARG KUBECTL_VERSION=v1.36.8

LABEL ansible-execution-environment=true
ENV PIP_DISABLE_PIP_VERSION_CHECK=1 PYTHONUNBUFFERED=1

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
      ca-certificates curl dumb-init git git-lfs gnupg openssh-client openssl rsync sshpass sudo unzip \
    && git lfs install --system \
    && rm -rf /var/lib/apt/lists/*

RUN python3.11 -m pip install --no-cache-dir 'ansible-core==2.19.15' 'ansible-runner==2.4.3'

COPY requirements.yml requirements.txt /tmp/awx-ee/
RUN ansible-galaxy collection install --requirements-file /tmp/awx-ee/requirements.yml \
      --collections-path /usr/share/ansible/collections

RUN --mount=type=bind,from=uamqp-wheel,source=/wheels,target=/wheels \
    set -eux; \
    if [ "$TARGETARCH" = arm64 ]; then \
      python3.11 -m pip install --no-cache-dir --no-deps /wheels/uamqp-*.whl; \
    fi; \
    python3.11 -m pip install --no-cache-dir \
      --requirement /tmp/awx-ee/requirements.txt \
      --requirement /usr/share/ansible/collections/ansible_collections/azure/azcollection/requirements.txt; \
    python3.11 -m pip check; \
    python3.11 -c 'from uamqp import c_uamqp'; \
    rm -rf /tmp/awx-ee

COPY --from=aws-cli /usr/local/aws-cli /usr/local/aws-cli
COPY --from=receptor /usr/bin/receptor /usr/bin/receptor
RUN set -eux; \
    ln -sf /usr/local/aws-cli/v2/current/bin/aws /usr/local/bin/aws; \
    url="https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl"; \
    curl --fail --silent --show-error --location "$url" --output /tmp/kubectl; \
    curl --fail --silent --show-error --location "$url.sha256" --output /tmp/kubectl.sha256; \
    echo "$(cat /tmp/kubectl.sha256)  /tmp/kubectl" | sha256sum --check --status; \
    install --mode=0755 /tmp/kubectl /usr/local/bin/kubectl; \
    rm /tmp/kubectl /tmp/kubectl.sha256; \
    aws --version; \
    kubectl version --client; \
    receptor --version; \
    install -d -m 0775 -o 1000 -g 0 /runner /var/run/receptor

WORKDIR /runner
ENTRYPOINT ["/usr/bin/dumb-init", "--"]
CMD ["bash"]

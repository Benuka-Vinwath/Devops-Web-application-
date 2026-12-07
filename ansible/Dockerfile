# Ansible runner for Jenkins: the lab agent has no sudo, so Ansible runs in a container
FROM python:3.12-slim
RUN apt-get update && apt-get install -y --no-install-recommends openssh-client \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir ansible-core

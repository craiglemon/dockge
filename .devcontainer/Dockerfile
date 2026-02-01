FROM node:22

# Create app directory
WORKDIR /workspace

# Create the directory your app writes to and give it to 'node'
RUN apt-get update && apt-get install -y --no-install-recommends \
        sudo python3 make g++ pkg-config libsqlite3-dev && \
    apt-get clean && \
    rm -rf \
        /tmp/* \
        /var/cache/apt/archives/* \
        /var/lib/apt/lists/* \
        /var/tmp/* && \
    mkdir -p /opt/stacks && chown -R node:node /opt/stacks && \
    mkdir -p /app/data && chown -R node:node /app/data && \
    mkdir -p /workspaces/dockge/node_modules && chown -R node:node /workspaces/dockge/node_modules

# Default command
CMD [ "bash" ]
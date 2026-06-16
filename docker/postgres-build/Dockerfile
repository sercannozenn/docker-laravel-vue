FROM postgres:16

RUN apt-get update && \
    apt-get install -y --no-install-recommends postgresql-16-postgis-3 && \
    rm -rf /var/lib/apt/lists/*

COPY init/ /docker-entrypoint-initdb.d/

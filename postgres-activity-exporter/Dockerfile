# Pinned upstream postgres_exporter v0.17.1 amd64 image.
FROM quay.io/prometheuscommunity/postgres-exporter@sha256:9fca39a4307092387b7de884bed4b62205cb88a6a5fdb423b9a70ea80b34efb3

COPY --chown=nobody:nobody mb-activity-queries.yaml /etc/postgres-exporter/mb-activity-queries.yaml

EXPOSE 9187

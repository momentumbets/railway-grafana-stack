# Pinned upstream postgres_exporter v0.17.1 amd64 image.
FROM quay.io/prometheuscommunity/postgres-exporter@sha256:9fca39a4307092387b7de884bed4b62205cb88a6a5fdb423b9a70ea80b34efb3

COPY --chown=nobody:nobody mb-activity-queries.yaml /etc/postgres-exporter/mb-activity-queries.yaml

EXPOSE 9187

# ENTRYPOINT is /bin/postgres_exporter in the upstream image. The DSN comes from the
# Railway service variable DATA_SOURCE_NAME (references Timescale.MB_PG_ACTIVITY_EXPORTER_PASSWORD).
CMD ["--extend.query-path=/etc/postgres-exporter/mb-activity-queries.yaml", \
     "--disable-default-metrics", \
     "--disable-settings-metrics", \
     "--no-collector.database", \
     "--no-collector.locks", \
     "--no-collector.replication", \
     "--no-collector.replication_slot", \
     "--no-collector.roles", \
     "--no-collector.stat_bgwriter", \
     "--no-collector.stat_database", \
     "--no-collector.stat_user_tables", \
     "--no-collector.statio_user_tables", \
     "--no-collector.wal", \
     "--web.listen-address=:9187"]

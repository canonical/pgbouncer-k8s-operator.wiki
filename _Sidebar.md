# PgBouncer K8s developer documentation
* **Event flow and hooks**
  * [`charm.py`][charm.py]
    * Event flowcharts
      * Charm startup
      * Config updates
      * Leader updates
    * Hook handler flowcharts
      * start
      * pgbouncer-pebble-ready
      * config-changed
      * update-status
* **Relations**
  * [`backend_database`][backend_database relation]
  * [`database`][database relation]
  * [`db` and `db-admin`][db and db-admin relations]
  * [`pgb-peers`][pgb-peers relation]



[charm.py]: https://github.com/canonical/pgbouncer-k8s-operator/wiki/charm.py
[backend_database relation]: https://github.com/canonical/pgbouncer-k8s-operator/wiki/backend_database-relation
[database relation]: https://github.com/canonical/pgbouncer-k8s-operator/wiki/database-relation
[db and db-admin relations]: https://github.com/canonical/pgbouncer-k8s-operator/wiki/db-and-db%E2%80%90admin-relations
[pgb-peers relation]: https://github.com/canonical/pgbouncer-k8s-operator/wiki/pgb%E2%80%90peers-relation
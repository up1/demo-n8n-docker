# Demo install n8n in queue mode
* UI
* Worker
* Webhook

## 1. Start Main UI
* UI
* PostgreSQL
* Redis
```
$docker  compose up -d ui
$docker  compose ps
NAME                             IMAGE         COMMAND                  SERVICE    CREATED          STATUS                    PORTS
install-n8n-scaling-postgres-1   postgres:18   "docker-entrypoint.s…"   postgres   13 seconds ago   Up 12 seconds (healthy)   5432/tcp
install-n8n-scaling-redis-1      redis:8       "docker-entrypoint.s…"   redis      13 seconds ago   Up 12 seconds (healthy)   6379/tcp
install-n8n-scaling-ui-1         n8nio/n8n     "tini -- /docker-ent…"   ui         13 seconds ago   Up 6 seconds (healthy)    0.0.0.0:5678->5678/tcp, [::]:5678->5678/tcp

```

## 2. Start Worker = 3
* Worker
```
$docker  compose up -d worker --scale worker=3
$docker  compose ps
NAME                             IMAGE         COMMAND                  SERVICE    CREATED          STATUS                    PORTS
install-n8n-scaling-worker-1     n8nio/n8n     "tini -- /docker-ent…"   worker     3 seconds ago    Up 2 seconds              5678/tcp
install-n8n-scaling-worker-2     n8nio/n8n     "tini -- /docker-ent…"   worker     3 seconds ago    Up 2 seconds              5678/tcp
install-n8n-scaling-worker-3     n8nio/n8n     "tini -- /docker-ent…"   worker     3 seconds ago    Up 2 seconds              5678/tcp
```
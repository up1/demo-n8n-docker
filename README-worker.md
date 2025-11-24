# Demo install n8n in queue mode
* UI
* Worker

## 1. Start Main UI
* UI
* PostgreSQL
* Redis
```
$docker  compose up -d main
$docker  compose ps
```

## 2. Start Worker = 3
* Worker
```
$docker  compose up -d worker --scale worker=3
$docker  compose ps
```
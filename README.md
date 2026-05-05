# Kafka KRaft Cluster — Docker Compose

Cluster Kafka 3 nœuds en mode KRaft (sans Zookeeper), avec monitoring complet.

## Structure

```
.
├── docker-compose.yml
├── .env                          # Secrets (ne pas commiter)
├── .gitignore
├── data/
│   ├── kafka1/                   # Volume broker 1
│   ├── kafka2/                   # Volume broker 2
│   └── kafka3/                   # Volume broker 3
└── monitoring/
    ├── prometheus/
    │   ├── prometheus.yml
    │   └── rules/
    │       └── kafka_alerts.yml
    └── grafana/
        └── provisioning/
            ├── datasources/
            │   └── prometheus.yml
            └── dashboards/
                └── dashboard.yml
```

## Démarrage

```bash
# 1. Copier et adapter les secrets
cp .env.example .env   # modifier les mots de passe !

# 2. Lancer le cluster
docker compose up -d

# 3. Vérifier l'état des brokers
docker compose ps
docker compose logs -f kafka1

# 4. Vérifier la santé du cluster
docker exec kafka1 kafka-broker-api-versions --bootstrap-server kafka1:29092
```

## Accès aux interfaces

| Service       | URL                        | Identifiants          |
|---------------|----------------------------|-----------------------|
| Kafka UI      | http://localhost:8082      | admin / .env          |
| Prometheus    | http://localhost:9090      | —                     |
| Grafana       | http://localhost:3000      | admin / .env          |
| kafka-exporter| http://localhost:9308/metrics | —                  |

## Connexion externe (depuis l'hôte)

```
bootstrap.servers=localhost:9092,localhost:9094,localhost:9096
```

## Connexion interne (entre conteneurs)

```
bootstrap.servers=kafka1:29092,kafka2:29092,kafka3:29092
```

## Grafana — Dashboard Kafka

Importer le dashboard communautaire Kafka Exporter :
1. Grafana → Dashboards → Import
2. ID : **7589** (Kafka Exporter Overview)
3. Sélectionner la datasource Prometheus

## Prochaines étapes — Production

### Sécurité (SASL/SCRAM)
Pour activer l'authentification SASL entre clients et brokers, voir
la section commentée dans `docker-compose.yml` et créer un fichier
`config/kafka_jaas.conf` :

```
KafkaServer {
  org.apache.kafka.common.security.scram.ScramLoginModule required
  username="admin"
  password="admin-secret";
};
```

### SSL/TLS
Générer des certificats avec `openssl` ou `keytool`, les monter
en volume, et changer le protocole de `PLAINTEXT` à `SSL`.

### Alertmanager
Décommenter la section `alertmanagers` dans `prometheus.yml` et
ajouter un service Alertmanager avec votre configuration de
notifications (Slack, PagerDuty, email…).

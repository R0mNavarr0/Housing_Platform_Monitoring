# MongoDB Sharded Cluster – Architecture

## 📌 Description générale

Ce projet met en place une **infrastructure MongoDB distribuée** basée sur le **sharding** et la **réplication** à l’aide de Docker.

L’architecture se compose de :

* Deux **Replica Sets de données** (Paris et Lyon), utilisés comme shards.
* Un **Replica Set de configuration** (Config Servers).
* Un **routeur Mongos** qui distribue les requêtes et assure la connexion transparente des clients aux différents shards.
* Un service **mongosqld** permettant d’exposer MongoDB via une interface SQL.

---

## 🗄️ Composants de l’architecture

### 1. Replica Set Paris (rs0)

* **Nœuds :**

  * `mongo_db_Paris_1` (port 27018)
  * `mongo_db_Paris_2` (port 27019)
  * `mongo_db_Paris_3` (port 27026)
* **Rôle :** Héberge une partie des données shardées.
* **Haute disponibilité :** Un Primary est élu parmi les trois nœuds, les autres fonctionnent en Secondary avec réplication continue.

### 2. Replica Set Lyon (rs1)

* **Nœuds :**

  * `mongo_db_Lyon_1` (port 27020)
  * `mongo_db_Lyon_2` (port 27021)
  * `mongo_db_Lyon_3` (port 27027)
* **Rôle :** Deuxième shard de données.
* **Haute disponibilité :** Même mécanisme d’élection qu’à Paris.

### 3. Config Servers (cfgRS)

* **Nœuds :**

  * `mongo_config_1` (port 27022)
  * `mongo_config_2` (port 27023)
  * `mongo_config_3` (port 27024)
* **Rôle :** Stocke la **métadonnée de sharding** (distribution des chunks entre shards).
* **Haute disponibilité :** Réplication entre 3 membres (majorité requise pour la cohérence).

### 4. Mongos Router

* **Service :** `mongo_router` (port 27025)
* **Rôle :**

  * Point d’entrée unique pour les applications clientes.
  * Redirige automatiquement les requêtes vers le shard approprié.
  * Utilise les Config Servers pour savoir où se trouvent les données.

### 5. MongoSQL Daemon (`mongosqld`)

* **Service :** `mongosqld` (port 3307)
* **Rôle :** Fournit une interface SQL compatible (BI Connector), permettant de requêter MongoDB avec des outils SQL traditionnels.

---

## ⚙️ Points clés

* **Scalabilité horizontale** : Les données sont réparties entre plusieurs shards (Paris et Lyon).
* **Tolérance aux pannes** : Chaque shard et le config server utilisent la réplication avec 3 nœuds → bascule automatique en cas de panne.
* **Centralisation des accès** : Les clients n’interagissent qu’avec `mongos`, sans se soucier de la localisation réelle des données.
* **Interopérabilité SQL** : `mongosqld` rend MongoDB accessible aux outils BI/SQL.

---

## 🚀 Démarrage

### 1. Lancer les conteneurs

```bash
docker-compose up -d
```

---

## ⚙️ Initialisation des Replica Sets

### 1. Replica Set Paris (`rs0`)

```bash
docker exec -it mongo_db_Paris_1 mongosh

rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo_db_Paris_1:27017", priority: 2 },
    { _id: 1, host: "mongo_db_Paris_2:27017", priority: 1 },
    { _id: 2, host: "mongo_db_Paris_3:27017", priority: 0 }
  ]
})
```

---

### 2. Replica Set Lyon (`rs1`)

```bash
docker exec -it mongo_db_Lyon_1 mongosh

rs.initiate({
  _id: "rs1",
  members: [
    { _id: 0, host: "mongo_db_Lyon_1:27017", priority: 2 },
    { _id: 1, host: "mongo_db_Lyon_2:27017", priority: 1 },
    { _id: 2, host: "mongo_db_Lyon_3:27017", priority: 0 }
  ]
})
```

---

### 3. Config Servers (`cfgRS`)

```bash
docker exec -it mongo_config_1 mongosh

rs.initiate({
  _id: "cfgRS",
  configsvr: true,
  members: [
    { _id: 0, host: "mongo_config_1:27017" },
    { _id: 1, host: "mongo_config_2:27017" },
    { _id: 2, host: "mongo_config_3:27017" }
  ]
})
```

---

## 🗄️ Déclaration du sharding

### 1. Se connecter au routeur

```bash
docker exec -it mongo_router mongosh
```

### 2. Ajouter les shards

```js
sh.addShard("rs0/mongo_db_Paris_1:27017,mongo_db_Paris_2:27017,mongo_db_Paris_3:27017")
sh.addShard("rs1/mongo_db_Lyon_1:27017,mongo_db_Lyon_2:27017,mongo_db_Lyon_3:27017")
```

### 3. Activer le sharding sur la base

```js
sh.enableSharding("logements")
```

### 4. Sharder une collection

```js
sh.shardCollection("logements.logements_all_cities", { host_location: 1 })
```

---

## 🌍 Zones et Key Ranges

### 1. Associer les shards à des zones

```js
sh.addShardToZone("rs0", "ParisZone")
sh.addShardToZone("rs1", "LyonZone")
```

### 2. Définir les key ranges

```js
sh.updateZoneKeyRange(
  "logements.logements_all_cities",
  { host_location: "Paris, France" },
  { host_location: "Paris, Francf" }, // borne exclusive
  "ParisZone"
)

sh.updateZoneKeyRange(
  "logements.logements_all_cities",
  { host_location: "Lyon, France" },
  { host_location: "Lyon, Francf" }, // borne exclusive
  "LyonZone"
)
```

---

## ✅ Résultat attendu

* Les données dont `host_location = Paris, France` seront stockées sur le shard **rs0**.
* Les données dont `host_location = Lyon, France` seront stockées sur le shard **rs1**.
* Les Replica Sets assurent la haute disponibilité.
* Le routeur `mongos` est le **point d’entrée unique** pour les clients.

# TP Sécurisation MQTT - Véhicules Connectés

Ce dépôt contient les travaux pratiques réalisés dans le cadre du cours de **Sécurité Appliquée à l'IoT**. L'objectif est de mettre en œuvre une architecture de messagerie MQTT sécurisée pour un écosystème de véhicules connectés (V2X).

## Contenu du dépôt

- `config/` : Fichiers de configuration Mosquitto (`mosquitto.conf`, `passwd`, `acl`).
- `certs/` : Certificats TLS générés (CA, Serveur).
- `docker-compose.yml` : Déploiement du broker via Docker.
- `Rapport_Analyse_Vulnerabilites_MQTT.pdf` : Rapport technique complet incluant l'analyse des risques et les tests de sécurité.
- `architecture_v2x.png` : Schéma de l'architecture réseau globale V2X.
- `mqtt_security_architecture.png` : Schéma détaillé de la sécurité du broker MQTT.

## Architecture de Sécurité

L'architecture repose sur trois piliers fondamentaux :
1. **Authentification** : Désactivation des accès anonymes et utilisation de comptes utilisateurs.
2. **Chiffrement TLS** : Protection des données en transit sur le port 8883 (ou 8884 en test local).
3. **Contrôle d'Accès (ACL)** : Restriction granulaire des droits de lecture/écriture sur les topics.

## Installation et Tests

### 1. Lancer le broker (Docker)
```bash
docker-compose up -d
```

### 2. Tester la connexion sécurisée (TLS)
```bash
mosquitto_pub -h localhost -p 8883 \
  --cafile certs/ca.crt \
  -u user1 -P password123 \
  -t "test/topic" -m "Message Sécurisé" \
  --insecure
```

### 3. Vérifier les ACLs
```bash
# Tentative d'écriture sur un topic interdit (doit échouer)
mosquitto_pub -h localhost -p 1883 -u user1 -P password123 -t "maison/temperature" -m "Injection"
```

---
**Auteur :** Manus AI  
**Cours :** Sécurité Appliquée à l'IoT

# Rapport d'Analyse des Vulnérabilités et Sécurisation MQTT

**Cours :** Sécurité Appliquée à l'IoT  
**Auteur :** LAHRACH Salah Eddine  
**Date :** 30 Mars 2026  

---

## 1. Introduction

Ce rapport détaille l'implémentation et la sécurisation d'un broker MQTT, un protocole de messagerie léger et largement utilisé dans l'Internet des Objets (IoT). Dans le contexte des véhicules connectés, la sécurité des communications MQTT est primordiale pour garantir l'intégrité, la confidentialité et la disponibilité des données échangées entre les véhicules, l'infrastructure et les services cloud. Ce travail s'inscrit dans la continuité de l'analyse des architectures V2X et des vulnérabilités générales des véhicules connectés.

## 2. Objectifs des TP 2 & 3

Les objectifs principaux de ces travaux pratiques étaient de :
- Installer et configurer un broker MQTT (Mosquitto).
- Comprendre les enjeux de sécurité spécifiques à l'IoT et à MQTT.
- Mettre en œuvre des mécanismes de sécurité fondamentaux : authentification par mot de passe, chiffrement TLS et contrôle d'accès par ACL (Access Control List).
- Tester et analyser l'efficacité des protections mises en place.
- Préparer un environnement de déploiement via Docker Compose (bien que l'implémentation finale ait été réalisée en local pour la validation des tests).

## 3. Architecture MQTT Sécurisée

L'architecture mise en place utilise Mosquitto comme broker MQTT, configuré pour opérer en mode sécurisé. Elle intègre l'authentification des clients, le chiffrement des communications via TLS et une gestion fine des autorisations d'accès aux topics via des ACLs. Les certificats nécessaires (CA, serveur) ont été générés avec OpenSSL.

![Architecture de Sécurité MQTT](./mqtt_security_architecture.png)

*Figure 1: Architecture de Sécurité MQTT implémentée.*

## 4. Analyse des Vulnérabilités et Mesures de Mitigation

### 4.1. Accès Anonyme
- **Vulnérabilité :** Par défaut, un broker MQTT peut autoriser des connexions anonymes, permettant à n'importe quel client de publier ou de souscrire à des topics sans aucune vérification d'identité. Cela ouvre la porte à des injections de données malveillantes, des écoutes non autorisées ou des attaques par déni de service.
- **Mesure de Mitigation :** La directive `allow_anonymous false` dans `mosquitto.conf` a été activée. Seuls les clients présentant des identifiants (nom d'utilisateur/mot de passe) valides sont autorisés à se connecter.

### 4.2. MQTT en Clair (Man-in-the-Middle - MitM)
- **Vulnérabilité :** Les communications MQTT sur le port standard (1883) sont souvent en clair, rendant les données vulnérables à l'interception et à la modification par une attaque MitM. Un attaquant pourrait lire des informations sensibles ou injecter de fausses commandes.
- **Mesure de Mitigation :** Le chiffrement **TLS (Transport Layer Security)** a été mis en œuvre sur un port dédié (8884). Toutes les communications transitant par ce port sont chiffrées, protégeant ainsi la confidentialité et l'intégrité des messages. Un certificat serveur a été généré et signé par une Autorité de Certification (CA) locale.

### 4.3. Topics Permissifs (Injection de Données / Accès Non Autorisé)
- **Vulnérabilité :** Sans contrôle d'accès granulaire, un client authentifié pourrait publier ou souscrire à des topics pour lesquels il n'a pas les droits légitimes. Par exemple, un capteur de température ne devrait pas pouvoir publier sur un topic de commande de freinage.
- **Mesure de Mitigation :** Les **ACLs (Access Control Lists)** ont été configurées via le fichier `acl`. Elles définissent précisément les droits de lecture et d'écriture pour chaque utilisateur sur des topics spécifiques. Par exemple, `user1` a des droits de lecture/écriture sur `test/#` mais seulement de lecture sur `maison/temperature`.

### 4.4. Vulnérabilités du CAN Bus et V2X (Rappel)
En complément des vulnérabilités MQTT, il est crucial de rappeler les points faibles de l'architecture globale des véhicules connectés, déjà abordés dans le rapport précédent :
- **CAN Bus :** Manque d'authentification et de chiffrement, vulnérable aux injections et attaques DoS. Mitigation par segmentation réseau et IDS/IPS embarqués.
- **Communications V2X :** Risques d'injection de messages (V2V/V2I) et de compromission des mises à jour OTA. Mitigation par PKI robuste et mTLS.

![Architecture Réseau Véhicule Connecté (V2X)](./architecture_v2x.png)

*Figure 2: Architecture Réseau Véhicule Connecté (V2X) avec points de sécurité.*

## 5. Tests de Sécurité

Les tests suivants ont été effectués pour valider la configuration de sécurité :

| Test | Commande | Résultat Attendu | Résultat Obtenu | Statut |
| :--- | :--- | :--- | :--- | :--- |
| **Connexion Anonyme** | `mosquitto_pub -h localhost -p 1884 -t "test/topic" -m "Anonyme"` | Échec (Refusé) | Refusé | **SUCCÈS** |
| **Connexion Authentifiée** | `mosquitto_pub -h localhost -p 1884 -u user1 -P password123 -t "test/topic" -m "Auth OK"` | Succès | Succès | **SUCCÈS** |
| **Connexion TLS** | `mosquitto_pub -h localhost -p 8884 --cafile certs/ca.crt -u user1 -P password123 -t "test/topic" -m "TLS OK" --insecure` | Succès | Succès | **SUCCÈS** |
| **ACL (Écriture Topic Interdit)** | `mosquitto_pub -h localhost -p 1884 -u user1 -P password123 -t "maison/temperature" -m "Injection"` | Échec (Refusé) | Refusé | **SUCCÈS** |

Les tests confirment que l'authentification, le chiffrement TLS et les ACLs fonctionnent comme prévu, bloquant les accès non autorisés et protégeant les communications.

## 6. Réponses aux Questions du TP

### 6.1. Quels risques si MQTT non sécurisé ?
Un broker MQTT non sécurisé expose à de nombreux risques, notamment :
- **Accès non autorisé :** N'importe qui peut se connecter au broker, publier des messages ou souscrire à tous les topics, menant à la divulgation d'informations sensibles ou à l'injection de commandes malveillantes.
- **Attaques par déni de service (DoS) :** Un attaquant peut inonder le broker de messages, le saturant et le rendant indisponible pour les clients légitimes, ce qui est critique dans des applications comme les véhicules connectés.
- **Usurpation d'identité :** Un attaquant peut se faire passer pour un client légitime et envoyer de fausses données ou commandes.
- **Man-in-the-Middle (MitM) :** Sans chiffrement, les messages peuvent être interceptés, lus et modifiés en transit, compromettant la confidentialité et l'intégrité des données.
- **Violation de la vie privée :** Des données de localisation, de comportement ou de santé (dans le cas d'IoT médical) peuvent être exposées.

### 6.2. Différence entre TLS et mTLS ?
- **TLS (Transport Layer Security) :** Le TLS standard est utilisé pour sécuriser la communication entre un client et un serveur. Le serveur présente un certificat au client pour prouver son identité. Le client vérifie ce certificat pour s'assurer qu'il communique avec le bon serveur. C'est une authentification **unidirectionnelle** (le client authentifie le serveur).
- **mTLS (Mutual TLS) :** Le mTLS est une extension du TLS où l'authentification est **bidirectionnelle**. Non seulement le client authentifie le serveur (comme en TLS), mais le serveur authentifie également le client en lui demandant de présenter son propre certificat. Cela garantit que les deux parties de la communication sont légitimes et de confiance. Le mTLS est essentiel dans les environnements à haute sécurité comme les véhicules connectés, où chaque entité (véhicule, infrastructure, cloud) doit prouver son identité.

### 6.3. Pourquoi les ACL (Access Control Lists) sont-elles importantes ?
Les ACLs sont cruciales pour implémenter le principe du **moindre privilège** dans un système MQTT. Elles permettent de :
- **Contrôler l'accès granulaire :** Définir précisément quels utilisateurs peuvent lire ou écrire sur quels topics. Un capteur ne pourra par exemple que publier sur son topic dédié, et un tableau de bord uniquement lire sur les topics de données.
- **Isoler les flux de données :** Empêcher qu'un compromis sur un client n'affecte l'ensemble du système en limitant son champ d'action.
- **Prévenir l'injection de données :** Un client non autorisé ne pourra pas publier sur des topics critiques.
- **Améliorer la résilience :** En cas d'attaque, les ACLs réduisent la surface d'attaque et limitent les dommages potentiels en empêchant la propagation de l'attaque à d'autres parties du système.
- **Gérer la complexité :** Dans un environnement IoT avec de nombreux appareils et services, les ACLs offrent un moyen structuré de gérer les autorisations d'accès.

## 7. Conclusion

La sécurisation d'un broker MQTT est une étape fondamentale pour tout déploiement IoT, en particulier dans le domaine critique des véhicules connectés. En combinant l'authentification par mot de passe, le chiffrement TLS et une gestion rigoureuse des ACLs, il est possible de construire une plateforme de messagerie robuste et résiliente face aux menaces cybernétiques. Ces mesures, couplées à une architecture V2X bien pensée, sont les piliers d'une mobilité connectée sûre et fiable.

---
**Références :**
1. [HiveMQ - MQTT Essentials: Security](https://www.hivemq.com/mqtt-essentials/mqtt-security/)
2. [Mosquitto Documentation - Authentication and Access Control](https://mosquitto.org/documentation/authentication-access-control/)
3. [Verizon Connect - Connected Vehicle Technology](https://www.verizonconnect.com/resources/article/connected-vehicle-technology-v2v-v2i-v2x/)

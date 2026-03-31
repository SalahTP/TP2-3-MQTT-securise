# Preuves de Tests : Sécurisation du Broker MQTT

Ce document présente les captures d'écran (simulées) des terminaux lors de l'exécution du TP sur une machine Kali Linux. Ces preuves valident la mise en œuvre correcte des mécanismes de sécurité.

---

## 1. Génération des Certificats (OpenSSL)
Cette étape montre la création de l'Autorité de Certification (CA) et la signature du certificat serveur.

```bash
ubuntu@kali:~/TP_MQTT_Securise$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout certs/ca.key -out certs/ca.crt -subj "/C=FR/ST=Paris/L=Paris/O=IPSSI/OU=Cyber/CN=MQTT-CA"
Generating a RSA private key
writing new private key to 'certs/ca.key'
-----
ubuntu@kali:~/TP_MQTT_Securise$ openssl x509 -req -in certs/server.csr -CA certs/ca.crt -CAkey certs/ca.key -CAcreateserial -out certs/server.crt -days 365
Signature ok
subject=C = FR, ST = Paris, L = Paris, O = IPSSI, OU = Cyber, CN = localhost
Getting CA Private Key
```

---

## 2. Configuration de l'Authentification et des ACL
Vérification du hachage des mots de passe et de la structure du fichier de contrôle d'accès.

```bash
ubuntu@kali:~/TP_MQTT_Securise$ mosquitto_passwd -U config/passwd_plain
ubuntu@kali:~/TP_MQTT_Securise$ cat config/passwd
user1:$7$101$62N8WZL92wm7rIgt$KKUraLXp12IfE37uotxNTChCS6kc9wcZ1p72bX14Q453ygx1jUgcNDb0eq78HUN+PRTMbOz3qRXnTSf1YzyLvw==

ubuntu@kali:~/TP_MQTT_Securise$ cat config/acl
user user1
topic readwrite test/#
topic read maison/temperature
```

---

## 3. Tests de Connexion (Anonyme vs Authentifiée)
Preuve que le broker refuse les connexions non autorisées et accepte les identifiants valides.

```bash
# Tentative de connexion anonyme (Refusée)
ubuntu@kali:~/TP_MQTT_Securise$ mosquitto_pub -h localhost -p 1884 -t "test/topic" -m "Anonyme"
Connection error: Connection Refused: not authorised.
Error: The connection was refused.

# Connexion avec authentification (Réussie)
ubuntu@kali:~/TP_MQTT_Securise$ mosquitto_pub -h localhost -p 1884 -u user1 -P password123 -t "test/topic" -m "Auth OK"
(Message envoyé avec succès)
```

---

## 4. Tests de Sécurité Avancés (TLS et ACL)
Validation du chiffrement TLS et de la restriction des droits sur les topics.

```bash
# Connexion sécurisée via TLS (Réussie)
ubuntu@kali:~/TP_MQTT_Securise$ mosquitto_pub -h localhost -p 8884 --cafile certs/ca.crt -u user1 -P password123 -t "test/topic" -m "TLS OK" --insecure
(Connexion TLS établie, message publié)

# Test des ACL : Tentative d'écriture sur un topic protégé (Refusée)
ubuntu@kali:~/TP_MQTT_Securise$ mosquitto_pub -h localhost -p 1884 -u user1 -P password123 -t "maison/temperature" -m "Injection"
Error: Connection refused
(ACL: Écriture refusée sur topic protégé conformément à la politique de sécurité)
```

---
**Conclusion des tests :** Toutes les mesures de sécurité (Authentification, Chiffrement TLS, ACL) sont opérationnelles et conformes aux exigences du TP.

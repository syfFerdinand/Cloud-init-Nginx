# Projet Cloud-init – Déploiement automatique d’un serveur Nginx

Ce projet utilise **cloud-init** pour automatiser le provisionnement d’une machine Linux au premier démarrage. Il permet de configurer un utilisateur administrateur, d’installer **Nginx** et de déployer une page web personnalisée sans intervention manuelle.

Ce type de configuration est couramment utilisé sur des instances **cloud (AWS, Azure, GCP, OpenStack)** ou des machines virtuelles locales compatibles cloud-init.

---

## 🎯 Objectifs

* Mettre à jour automatiquement le système
* Créer un utilisateur administrateur avec accès sudo
* Configurer l’accès SSH par clé publique
* Installer et démarrer un serveur web Nginx
* Déployer une page HTML personnalisée

---

## 📋 Prérequis

* Une machine ou instance Linux avec **cloud-init installé**
* Un accès SSH avec clé publique
* Une image compatible cloud-init (Ubuntu, Debian, etc.)

---

## 📁 Fichier utilisé

Le projet repose sur un fichier **cloud-config** au format YAML :

```yaml
#cloud-config
```

Ce fichier doit être fourni à la machine lors de sa création (user-data).

---

## ⚙️ Détails de la configuration

### 🔄 Mise à jour du système

```yaml
package_update: true
package_upgrade: true
```

* Met à jour la liste des paquets
* Applique les mises à jour de sécurité au premier boot

---

### 👤 Création de l’utilisateur

* Nom : `admin-tp`
* Groupe : `sudo`
* Shell : `/bin/bash`
* Accès sudo sans mot de passe
* Authentification SSH par clé publique

⚠️ **Important** : remplacer la clé SSH par votre **clé publique réelle**.

---

### 📦 Installation des paquets

```yaml
packages:
  - nginx
```

Installe automatiquement le serveur web **Nginx**.

---

### 📝 Déploiement d’une page web

Un fichier HTML est créé automatiquement :

* Chemin : `/var/www/html/index.html`
* Propriétaire : `www-data`
* Contenu : page de confirmation du déploiement

---

### ▶️ Démarrage des services

```yaml
runcmd:
  - systemctl enable nginx
  - systemctl start nginx
```

* Active Nginx au démarrage
* Lance immédiatement le service

Un fichier de log est également créé :

```text
/var/log/tp-fini.log
```

---

## 🚀 Utilisation

### Exemple avec une VM cloud

Lors de la création de l’instance, fournir ce fichier comme **user-data**.

### Exemple avec cloud-init local

```bash
cloud-init clean
cloud-init init
```

---

## 🌐 Vérification

* Accéder à l’adresse IP de la machine via un navigateur
* Vérifier que la page Nginx personnalisée s’affiche

```text
http://<IP_DU_SERVEUR>
```


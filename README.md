# 🛡️ Moteur de Priorisation des Alertes SOC basé sur le Machine Learning dans le Cloud AWS

![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/ML-XGBoost-EC6322?style=for-the-badge)
![Elasticsearch](https://img.shields.io/badge/ELK-8.12.2-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Kafka](https://img.shields.io/badge/Streaming-Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## 📋 Table des Matières

1. [Présentation du Projet](#-présentation-du-projet)
2. [Architecture des Instances AWS](#-architecture-des-instances-aws)
3. [Pipeline de Données](#-pipeline-de-données)
4. [Moteur IA Sentinel](#-moteur-ia-sentinel--logique-de-détection)
5. [Visualisation & Alerting](#-visualisation--alerting)
6. [Attaques Simulées](#️-catalogue-des-attaques-simulées)
7. [Points Forts](#-points-forts)

---

## 🎯 Présentation du Projet

Ce projet consiste en la mise en place d'un **SOC (Security Operation Center) Cloud intelligent** capable de :

- **Collecter** des logs en temps réel depuis une infrastructure hybride (Windows, Linux, AWS)
- **Analyser** les comportements suspects via un modèle de Machine Learning
- **Détecter** et **classifier** automatiquement les menaces : faux positif ou attaque réelle

Le système repose sur une **analyse comportementale** assistée par un modèle **XGBoost**, déployé sur AWS et orchestré via une stack ELK + Kafka conteneurisée sous Docker.

---

## 🏗️ Architecture des Instances AWS

L'infrastructure est entièrement déployée sur **Amazon Web Services** et se compose de trois types d'instances stratégiques.

### A. Instance SOC Principal — Serveur de Gestion

| Attribut | Valeur |
|---|---|
| **OS** | Ubuntu Server 22.04 LTS |
| **Hostname** | `ip-172-31-65-172` |
| **Rôle** | Centralisation & Analyse |

**Composants hébergés :**
- Stack ELK (via Docker) — Elasticsearch 8.12.2, Logstash, Kibana
- Broker Apache Kafka (topic `topic-edr`)
- Moteur de détection **Sentinel** (script Python + modèle XGBoost)

---

### B. Instances Windows Server & Client

| Attribut | Contrôleur de Domaine | Machine Client |
|---|---|---|
| **OS** | Windows Server 2025 | Windows Server 2025 |
| **Hostname** | `win2025.pi.enset` | `EC2AMAZ-EZC6O2S` |
| **Rôle** | Contrôleur de domaine & serveur de fichiers | Client dans le domaine `PI` |
| **Agent** | Winlogbeat | Winlogbeat |
| **Events surveillés** | `4625` (Brute Force), `1` (Process Creation) | `4625` (Brute Force), `1` (Process Creation) |

---

### C. Instance Client Linux — Endpoint

| Attribut | Valeur |
|---|---|
| **OS** | Ubuntu / RedHat Enterprise Linux |
| **Rôle** | Serveur d'application ou station de travail |
| **Agents** | Filebeat, IDS Suricata |

**Fichiers surveillés :**
- `/var/log/auth.log` — Tentatives SSH, élévations de privilèges (`sudo`), scripts suspects (Python/Bash)

---

## 🔄 Pipeline de Données

Le flux suit une architecture **Event-Driven** en 4 étapes :

```
┌─────────────────────────────────────────────────────────────────┐
│                      PIPELINE DE DONNÉES                        │
│                                                                 │
│  [Winlogbeat]  ──┐                                              │
│  [Filebeat]    ──┼──▶  [Kafka: topic-edr]  ──▶  [Sentinel.py]  │
│  [CloudTrail]  ──┘          (Buffer)            (XGBoost ML)   │
│                                                       │         │
│                                                       ▼         │
│                                            [Elasticsearch]      │
│                                            index: soc-alerts    │
│                                                       │         │
│                                                       ▼         │
│                                            [Kibana Dashboard]   │
│                                            + Discord Webhook    │
└─────────────────────────────────────────────────────────────────┘
```

**Étape 1 — Ingestion (Beats)**
Winlogbeat (Windows) et Filebeat (Linux) collectent les logs et les poussent vers Kafka.

**Étape 2 — Streaming (Kafka)**
Le topic `topic-edr` centralise tous les logs bruts. Aucune donnée n'est perdue, même lors de pics d'attaque.

**Étape 3 — Analyse ML (Sentinel)**
Le script Python consomme Kafka, normalise les données via un `scaler` et interroge le modèle XGBoost pour produire un **Score IA** entre 0 et 1.

**Étape 4 — Indexation (Elasticsearch)**
Les logs enrichis du Score IA sont stockés dans l'index `soc-alerts` et visualisés dans Kibana.

---

## 🤖 Moteur IA Sentinel — Logique de Détection

Le moteur applique des pondérations spécifiques selon la source et la nature de l'événement.

### Règles de scoring par périmètre

| Périmètre | Pattern détecté | Score IA typique | Niveau |
|---|---|---|---|
| **Linux** | `failed password`, `python -c` (reverse shell) | 0.97 – 0.99 | 🔴 Critique |
| **Windows** | Mimikatz, `whoami /all`, `net user` | 0.96 – 0.99 | 🔴 Critique |
| **Windows** | Brute Force RDP (Event ID 4625) | ~0.98 | 🔴 Critique |
| **AWS** | `CreateUser`, `PutUserPolicy` (IAM backdoor) | ~0.99 | 🔴 Critique |
| **AWS** | Port Scan (VPC Flow Logs REJECT) | ~0.70 | 🟡 Suspect |

> **Seuil d'alerte rouge :** `prediction > 0.85` — Déclenchement d'une notification Discord immédiate.

---

## 📊 Visualisation & Alerting

### Stack ELK

- **Logstash** reçoit les logs depuis Kafka et les transforme avant indexation.
- **Elasticsearch 8.12.2** stocke les alertes enrichies dans l'index `soc-alerts`.
- **Kibana** expose les tableaux de bord de supervision.

### Kibana Dashboards

| Vue | Description |
|---|---|
| **Data View** | `soc-alerts` — Index unifié multi-sources |
| **Tableau de Bord Global** | Niveau de menace par instance (Windows / Linux / AWS CloudTrail) |
| **Table des Alertes Rouges** | Alertes filtrées avec `prediction > 0.85` pour réponse rapide |

### Alerting Discord

En cas de détection critique, une notification automatique est envoyée sur Discord avec :
- 🖥️ Machine impactée
- ⚠️ Type d'activité détectée
- 📊 Score de danger IA

---

## 🛠️ Catalogue des Attaques Simulées

### 1. Périmètre Windows — `win2025.pi.enset` & `EC2AMAZ-EZC6O2S`

> Cible : **Accès Initial** et **Exécution**

#### 🔴 Brute Force RDP
- **Méthode :** Tentatives répétées avec des identifiants erronés (`admin`, `guest`, `root`)
- **Détection :** Event ID `4625` — *An account failed to log on*
- **Score IA :** `0.9890` — Signature quasi-certaine d'une attaque automatisée

#### 🔴 Post-Exploitation (Mimikatz / PowerShell)
- **Méthode :** Commandes de reconnaissance et vol de credentials
- **Commandes testées :** `whoami /all`, `net user`, invocation de `mimikatz`
- **Détection :** Event ID `1` — *Process Creation* + analyse du champ `CommandLine`
- **Score IA :** `0.9650` — Déclenchement sur mots-clés suspects dans la ligne de commande

---

### 2. Périmètre Linux — Ubuntu Client

> Cible : **Persistance** et **Command & Control (C2)**

#### 🔴 Brute Force SSH
- **Méthode :** Outils type `Hydra` ou scripts Python sur le port `22`
- **Détection :** `/var/log/auth.log` — patterns `"failed password"`, `"authentication failure"`
- **Score IA :** `0.9750` — Alerte critique, précède souvent une compromission totale

#### 🔴 Reverse Shell & Scripts Malveillants
- **Méthode :** Payloads Python/Bash pour ouvrir un canal de communication inverse
- **Patterns détectés :** `python -c 'import socket...'`, `nc -e /bin/sh`
- **Score IA :** `0.9950` — **Intrusion active** — exploitation réussie confirmée

---

### 3. Périmètre AWS — Infrastructure Cloud

#### 🔴 Backdoor IAM
- **Méthode :** Création d'un utilisateur avec droits élevés via des clés `AKIA` volées
- **Détection :** CloudTrail — événements `CreateUser`, `PutUserPolicy`
- **Score IA :** `0.9920` — Anomalie majeure hors fenêtre de maintenance

#### 🟡 Reconnaissance Réseau (Port Scan)
- **Méthode :** Scan `nmap` sur l'IP publique de l'instance
- **Détection :** VPC Flow Logs — action `REJECT` sur ports non standard
- **Score IA :** `0.7000` — Activité suspecte (signe de reconnaissance, pas nécessairement une intrusion)

---

## ✨ Points Forts

### 🔭 Visibilité Hybride
Corrélation de logs provenant d'environnements hétérogènes : Windows, Linux et Cloud AWS — en un seul tableau de bord unifié.

### 🧠 Intelligence Artificielle
Remplacement des règles statiques SIEM par un modèle **XGBoost** entraîné pour détecter des variantes d'attaques inconnues, avec un scoring de probabilité précis.

### 📈 Scalabilité
Utilisation de **Kafka** (découplage producteur/consommateur) et **Docker** (conteneurisation) pour absorber les pics de charge et faciliter les déploiements futurs.

---

## 🧰 Stack Technique

| Catégorie | Technologie |
|---|---|
| **Cloud** | Amazon Web Services (EC2, CloudTrail, VPC Flow Logs) |
| **SIEM / Indexation** | Elasticsearch 8.12.2, Logstash, Kibana |
| **Streaming** | Apache Kafka |
| **Machine Learning** | Python, XGBoost, Scikit-learn |
| **Agents de collecte** | Winlogbeat, Filebeat, Suricata |
| **Conteneurisation** | Docker, Docker Compose |
| **Alerting** | Discord Webhook |
| **OS** | Ubuntu Server 22.04, Windows Server 2025, RHEL |

---

> *Projet réalisé dans le cadre d'un SOC académique simulé — Infrastructure hybride AWS.*

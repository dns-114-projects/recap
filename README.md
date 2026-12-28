# Projets

**Informatique et cybersécurité du logiciel.** Je construis, j’attaque, je répare, puis je mesure ce qui a changé.

[Read in English](README.en.md)

## Sommaire

| Domaine | Projet | En bref |
|---|---|---|
| **Projet principal** | [E-SCOLIS](#e-scolis) | PKI interne, preuves chaînées, 23 services |
| **Systèmes** | [Durcissement Debian 13](#durcissement-debian-13) | Lynis 63-65 → **82** |
|  | [Active Directory](#active-directory) | Comptes privilégiés : risque **50 → 0** |
| **Applications et réseaux** | [Sécurité Android](#sécurité-android) | 13 failles DIVA, Frida, réempaquetage |
|  | [API et web](#api-et-web) | JWT, OAuth2/OIDC, XSS, CSRF, injections |
|  | [Sécurité réseau](#sécurité-réseau) | GNS3, Suricata, Metasploit |
| **Cryptographie** | [Générateurs aléatoires](#générateurs-aléatoires) | Mersenne Twister reconstruit |
|  | [Communications sécurisées](#communications-sécurisées) | Homme du milieu, AES-GCM, RSA-PSS |
|  | [Chiffrement fonctionnel](#chiffrement-fonctionnel) | Du produit scalaire aux machines de Turing |
| **Bas niveau** | [Processeur 8 bits et x86](#processeur-8-bits-et-assembleur-x86) | Des portes logiques à l’assembleur |
|  | [Détecteur sismique](#détecteur-sismique) | ESP32, alertes Telegram |
|  | [Programmation système](#programmation-système) | C, POSIX |
| **Et aussi** | [Autres projets](#autres-projets) | Java, Python, Node.js, réseaux, risques |
|  | [CTF](#ctf) | Pwn, reverse, web |

---

## Projet principal

### E-SCOLIS
*Projet de groupe · Java, Spring Boot, MariaDB, Rust, Docker Compose, ACME, EBIOS RM*

Une plateforme de gestion d’école découpée en services, développée par plusieurs équipes. Notre groupe devait répondre à une question : comment faire confiance à ce que la plateforme enregistre ?

- **Preuves :** émargements et signatures scellés par SHA-256 dans un journal chaîné ; toute modification casse la chaîne. De 9 à 88 tests.
- **Contrôle d’accès :** jeton vérifié auprès du service d’identité, matrice de rôles, limitation de débit.
- **PKI interne :** autorité de certification ACME et client Rust embarqué, certificats TLS valables 45 jours.
- **Coordination :** suivi d’avancement, circuit de livraison, déploiements, registre RGPD et analyse de risque EBIOS RM.
- **Audit croisé :** 5 vulnérabilités confirmées par une autre équipe, aucune critique. Le mot de passe par défaut du magasin de clés racine a été corrigé, le reste planifié.

---

## Systèmes

### Durcissement Debian 13
*Travail de groupe · Debian 13, ANSSI-BP-028, Lynis, Debsecan, AppArmor, auditd, fail2ban*

Appliquer le guide de l’agence française de cybersécurité (ANSSI) à un serveur Linux, et prouver que chaque mesure tient.

- Une fiche par mesure : commande, test avant et après, effets de bord.
- SSH, pare-feu, sudo, partitions, noyau, cloisonnement, journalisation, contrôle d’intégrité.
- Correspondance avec MITRE ATT&CK et scénarios d’attaque. Indice Lynis : **63-65 → 82**.

**Dépôt :** [linux-hardening-anssi](https://github.com/dns-114-academic/linux-hardening-anssi)

### Active Directory
*Binôme · Windows Server, AD DS, DNS, GPO, LAPS, PingCastle, Invoke-ADAudit · en cours*

Un domaine de laboratoire volontairement fragilisé, puis réparé en mesurant chaque étape.

- Comptes privilégiés : risque **50 → 0**. Anomalies : 45 → 20.
- LAPS, moindre privilège, politique de mots de passe, nettoyage des traces d’anciens administrateurs.

---

## Applications, réseaux et mobile

### Sécurité Android
*Android Studio, adb, jadx, apktool, smali, Frida · applications pédagogiques*

Comprendre ce qu’une application mobile laisse fuir, et ce qu’un utilisateur malveillant peut modifier.

- **13 vulnérabilités** de l’application DIVA : journaux, stockage, composants exportés, injection SQL, code natif, chacune avec sa contre-mesure.
- Frida : lecture d’un secret déchiffré et contournement de contrôles faits côté client.
- Réempaquetage d’un APK de laboratoire : code smali injecté, alignement, nouvelle signature.

### API et web
*FastAPI, Node.js, Express, Keycloak, Helmet, Docker*

Attaquer une application en local, puis fermer la faille.

- API : signature HMAC, confusion d’algorithme JWT, accès aux objets d’autrui (BOLA), OAuth2/OIDC avec PKCE.
- Web : XSS et CSP, CSRF, CORS, injections SQL et de commandes.

### Sécurité réseau
*GNS3, Debian, Kali Linux, iptables, Suricata, Fail2Ban, nmap, Metasploit*

Filtrer et surveiller un réseau sous GNS3, puis auditer une machine volontairement vulnérable.

- **Filtrage :** deux VLAN, DHCP, NAT et pare-feu à refus par défaut ; huit règles de flux testées une à une.
- **Détection :** Suricata en IDS puis en IPS en ligne (pont réseau, NFQUEUE), Fail2Ban contre la force brute sur SSH.
- **Attaque :** reconnaissance avec nmap et dirb, exploitation de services vulnérables (Metasploitable2) avec Metasploit, et contre-mesures.
- **Protocole :** durcissement par étapes d’un client de discussion, de l’encodage au chiffrement RSA, avec les limites de chaque étape.

---

## Cryptographie

### Générateurs aléatoires
*Groupe de trois · Python*

Un générateur peut réussir les tests statistiques et rester prévisible.

- 7 générateurs : LCG, Mersenne Twister, Blum-Blum-Shub, DRBG SP 800-90A et autres.
- Attaques : graine LCG retrouvée, état MT19937 reconstruit à partir de 624 sorties, nonce réutilisé et IV prévisible.

**Dépôt :** [cryptographic-rng](https://github.com/dns-114-academic/cryptographic-rng)

### Communications sécurisées
*Python, Flask, mitmproxy*

Montrer pourquoi chiffrer ne suffit pas sans authentifier.

- Homme du milieu sur Diffie-Hellman non authentifié, usurpation avec une signature valide.
- Messagerie chiffrée de bout en bout : AES-GCM, signatures RSA-PSS, journal d’audit.

**Dépôt :** [secure-messaging](https://github.com/dns-114-academic/secure-messaging)

### Chiffrement fonctionnel
*Groupe · Python, LaTeX*

Calculer sur une donnée chiffrée sans la révéler : des produits scalaires aux machines de Turing.

- Scripts pédagogiques et document de preuves.

**Dépôt :** [functional-encryption](https://github.com/dns-114-academic/functional-encryption)

---

## Bas niveau et embarqué

### Processeur 8 bits et assembleur x86
*Binôme · Logisim Evolution, MASM32, API Win32*

Remonter jusqu’aux portes logiques.

- Processeur complet : unité de calcul, registres, ROM, RAM et sauts.
- Listage récursif de fichiers en x86, en console et avec interface graphique, sans macros.

**Dépôt :** [low-level-cpu](https://github.com/dns-114-academic/low-level-cpu)

### Détecteur sismique
*Groupe de trois · ESP32, Lua, LuaRTOS, MQTT, Telegram Bot API*

Un capteur à bas coût qui prévient quand ça tremble.

- Capteur, écran OLED, trois niveaux d’alerte sur Telegram, alarme locale sans réseau.
- Version étendue : plusieurs capteurs qui doivent s’accorder avant d’alerter (MQTT).

**Dépôt :** [iot-alert-system](https://github.com/dns-114-academic/iot-alert-system)

### Programmation système
*C, POSIX*

Les mécanismes que la sécurité système suppose connus.

- Processus, signaux, mémoire partagée, sémaphores, files de messages, threads.

---

## Autres projets

| Projet | Sujet | Outils |
|---|---|---|
| [Maze Runner](https://github.com/dns-114-academic/maze-runner) | Labyrinthes générés aléatoirement, résolus par Dijkstra puis par un algorithme génétique | Python |
| [Glitch](https://github.com/dns-114-academic/glitch) | Petit langage en français : spécification, grammaire et analyseur syntaxique (à trois) | JavaCC, JJTree |
| Robots | Jeu d’équipe de combat de robots : tests des règles et deux IA | Java, Gradle |
| [Gestionnaire de tâches](https://github.com/dns-114-academic/task-manager) | Application de bureau multi-utilisateur : listes partagées et notifications | Java Swing, MVC, UML |
| [Gestion de stock](https://github.com/dns-114-academic/inventory) | API REST et page mise à jour sans rechargement, alerte de stock bas | Node.js, Express, MongoDB |
| Rush Hour | Casse-tête sur grille 6×6 : interfaces conçues en équipe, modèle et affichage graphique | Java |
| Réseau d’entreprise | Refonte complète : VLAN, routage, Wi-Fi invités, DHCP, DNS, NAT, prototype IPv6 | Cisco Packet Tracer |
| Proxmox à distance | Hyperviseur installé dans une VM d’un serveur partagé, administré par tunnels SSH enchaînés | Proxmox VE, SSH |
| Analyse de risque | Les cinq ateliers appliqués à une société de biotechnologie fictive | EBIOS RM |
| Ingénierie système | Exigences et conception préliminaire d’un système fictif d’analyse vidéo (en groupe) | IBIS, EVM |

---

## CTF

Writeups **pwn**, **reverse** et **web**, en français et en anglais : [dns-114-ctf/writeups](https://github.com/dns-114-ctf/writeups)

\# Projet 03 — Mise en place et sécurisation d'un serveur SSH sous Ubuntu



\## Présentation



Ce projet consiste à installer, configurer et sécuriser un serveur SSH sur une machine virtuelle Ubuntu hébergée avec VMware. L'objectif est de permettre l'administration distante du serveur depuis un ordinateur Windows.



\## Environnement technique



\- \*\*Système serveur :\*\* Ubuntu

\- \*\*Virtualisation :\*\* VMware

\- \*\*Client SSH :\*\* Windows PowerShell

\- \*\*Service :\*\* OpenSSH Server

\- \*\*Authentification :\*\* Clé SSH Ed25519

\- \*\*Pare-feu :\*\* UFW



\## Étapes de réalisation



1\. Préparation de la machine virtuelle Ubuntu.

2\. Installation du serveur OpenSSH.

3\. Vérification du fonctionnement du service SSH.

4\. Configuration du pare-feu UFW et autorisation du trafic SSH.

5\. Test de connexion distante depuis Windows PowerShell.

6\. Génération d'une paire de clés SSH Ed25519 sur Windows.

7\. Installation de la clé publique sur le serveur Ubuntu.

8\. Configuration de l'authentification par clé.

9\. Désactivation de l'authentification par mot de passe.

10\. Vérification de la configuration et test de connexion.



\## Documentation



Consultez le document PDF pour retrouver les explications et les commandes utilisées :



`Projet\_03\_Serveur\_SSH\_Securise\_Ubuntu.pdf`



\## Objectifs pédagogiques



\- Comprendre le fonctionnement du protocole SSH.

\- Administrer un serveur Linux à distance.

\- Mettre en place une authentification par clé publique.

\- Appliquer des mesures de sécurisation de base.

\- Utiliser UFW pour contrôler les connexions réseau.

## Vérifications de sécurité

- Vérifier que l'authentification par clé SSH fonctionne.
- Vérifier les permissions du dossier `.ssh`.
- Vérifier la configuration du pare-feu UFW.



\## Auteur



\*\*Sa-Rém Joseph TIBIKENA\*\*



Étudiant en deuxième année de Licence en Systèmes et Réseaux Informatiques.



\---



\*Projet personnel d'apprentissage en administration systèmes et réseaux.\*


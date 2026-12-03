# TP SIEM – Jour 1 : Conteneur cible

Conteneur Docker basé sur **Ubuntu 22.04**, réalisé dans le cadre du cours SIEM.
Il simule un serveur Linux qui génère des logs système et d'authentification, et peut les transférer vers un SIEM via syslog.

## Contenu du conteneur

- **rsyslog** : génère les logs dans `/var/log` (`auth.log`, `syslog`)
- **OpenSSH** : serveur SSH avec authentification par mot de passe
- **Utilisateur de test** : `etudiant` / `Password123!` (membre du groupe `sudo`)
- **Transfert syslog** optionnel vers un SIEM (variable `SIEM_HOST`)



## Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installé et démarré

## Utilisation

### Construire l'image

```bash
docker build -t cible-siem .
```

### Lancer le conteneur

Logs conservés en local :

```bash
docker run -d --name cible -p 2222:22 cible-siem
```

Avec transfert des logs vers un SIEM :

```bash
docker run -d --name cible -p 2222:22 -e SIEM_HOST=<IP_DU_SIEM> -e SIEM_PORT=514 -e SIEM_PROTO=tcp cible-siem
```

### Vérifier que le conteneur tourne

```bash
docker ps --filter name=cible
```


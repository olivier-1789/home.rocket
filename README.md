# home.rocket

Infrastructure GitOps du Raspberry Pi 5 "rocket".  
Chaque push sur `main` déclenche un workflow GitHub Actions qui met à jour le dépôt sur le Pi et redéploie [certaines stacks](#mise-à-jour-automatique).

## Stacks

| Stack | Services | Ports | Déploiement auto |
|-------|----------|-------|:----------------:|
| `portainer-stack` | Portainer : gestion des containers Docker | 8000, 9443 | |
| `adguardhome-stack` | AdGuard Home : DNS et blocage de publicités | réseau hôte (interface web : 8080) | |
| `nginx-proxy-manager-stack` | Nginx Proxy Manager : reverse proxy et SSL | 80, 81, 443 | |
| `wikijs-stack` | Wiki.js : base de connaissances, avec PostgreSQL | 3001 | |
| `homepage-stack` | Homepage : dashboard | 3002 | ✅ |
| `mosquitto-stack` | Mosquitto : broker MQTT | réseau hôte (1883) | |
| `zigbee2mqtt-stack` | Zigbee2MQTT : passerelle Zigbee vers MQTT | réseau hôte (interface web : 8099) | |
| `homeassistant-stack` | Home Assistant : domotique | réseau hôte (8123) | |
| `jellyfin-stack` | Jellyfin : serveur multimédia | réseau hôte (8096) | ✅ |
| `media-stack` | Radarr : gestion des films | 7878 | ✅ |
| | Prowlarr : gestion des indexeurs | 9696 | ✅ |
| | RDT-Client : client de téléchargement | 6500 | ✅ |
| | Seerr : catalogue et demandes de films | 5055 | ✅ |

## Déploiement

### Prérequis

- Le dépôt est cloné dans `/home/rocket/projects/home.rocket` (plusieurs fichiers Compose utilisent ce chemin absolu).
- Zigbee2MQTT attend le coordinateur Zigbee sur `/dev/ttyUSB0`.
- Jellyfin lit les médias dans `/home/rocket/media`.
- Jellyfin et les services de `media-stack` utilisent l'UID/GID `1000` (sauf Seerr, qui ne le précise pas dans le fichier Compose).
- Prowlarr utilise AdGuard Home (`192.168.1.23`) comme DNS.

### Secrets GitHub Actions

| Secret | Description |
|--------|-------------|
| `TS_OAUTH_CLIENT_ID` | ID du client OAuth Tailscale (la CI rejoint le réseau avec le tag `tag:ci`) |
| `TS_OAUTH_SECRET` | Secret du client OAuth Tailscale |
| `PI_HOST` | IP Tailscale du Pi |
| `SSH_PRIVATE_KEY` | Clé privée SSH pour l'utilisateur `rocket` |

### Premier déploiement

Sur le Pi, depuis la racine du dépôt :

```bash
# Wiki.js : identifiants de la base de données
cp wikijs-stack/.env.example wikijs-stack/.env
nano wikijs-stack/.env

# Homepage : définir HOMEPAGE_VAR_HATOKEN (jeton d'accès Home Assistant, pour le widget)
nano homepage-stack/.env

# Lancer les stacks
for stack in portainer adguardhome nginx-proxy-manager wikijs \
             mosquitto zigbee2mqtt homeassistant \
             media jellyfin homepage; do
  (cd "$stack-stack" && docker compose up -d)
done
```

### Mise à jour automatique

À chaque push sur `main` (ou à la demande via `workflow_dispatch`), [le workflow](.github/workflows/deploy.yml) :

1. connecte le runner au réseau Tailscale ;
2. se connecte au Pi en SSH et lance `git pull --ff-only` ;
3. exécute `docker compose pull` puis `docker compose up -d` pour `homepage-stack`, `jellyfin-stack` et `media-stack`.

Les images de ces trois stacks sont donc aussi mises à jour à chaque exécution.
Les autres stacks se redéploient manuellement ou via Portainer. Le `git pull` met à jour leurs fichiers sur le Pi, sans relancer leurs containers.

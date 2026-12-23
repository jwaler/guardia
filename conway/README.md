# Cours & Ressources : Conway

## 1. Prérequis

- Accès au serveur dédié Proxmox sur le cloud (Distribution des serveurs et MDP durant le cours)
- Un virtualiseur de type VMware / VirtualBox sur votre machine de travail, avec une Kali déjà opérationnelle

## 2. Les ISO pour Proxmox

| Système | Rôle dans le lab | Lien de téléchargement | Remarque |
|---|---|---|---|
| Windows Server 2022 | DC01, le contrôleur de domaine | [Télécharger](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x40c&culture=fr-fr&country=FR) | Version d'évaluation, en français |
| Windows 10 | WKS01, le poste client | [Télécharger](https://cloud.oxifox.net/public.php/dav/files/WiY2NoEJHrBFCY3/Win10_22H2_French_x64v1.iso) | Version évaluation, build 2024 |
| Debian 13 | DMZ01, le site vitrine | [Télécharger](https://cloud.oxifox.net/public.php/dav/files/WiY2NoEJHrBFCY3/debian-13.7.0-amd64-netinst.iso) | Linux Debian, noyau stable |
| Pilotes VirtIO | Disque et réseau des VM Windows | [Télécharger](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.302-1/virtio-win-0.1.302.iso) | Pilotes pour les VM Windows |
| Ubuntu server 22.04 LTS | SOC01 - Le SIEM (Wazuh) | [Télécharger](https://releases.ubuntu.com/jammy/ubuntu-22.04.5-live-server-amd64.iso) | Wazuh casse sous debian... |
| OPNsense 26.7 | Pare-feu | [Télécharger](https://cloud.oxifox.net/public.php/dav/files/WiY2NoEJHrBFCY3/OPNsense-26.7-dvd-amd64.iso) | Le pare-feu principal |

## 3. Cours et devoirs

- Le condensé des cours sera disponible dans le dossier "séances" et disponible au format .html pour faciliter la lecture des animations et la navigation.
- Les devoirs seront également listés dans le dossier "devoirs' après chaque session.

## 4. Templates

- Vous trouverez tous les fichiers de templates (fichiers de configuration)
- Les scripts powershell de déploiement

## 5. Tutoriels

- Les tutoriels qui n'ont pas pu être complétés en cours

## 6. Ressources

### Dans "dossiers-jury" vous trouverez des exemples de dossier dont vous pourrez vous inspirer.

### Proxmox
- https://community-scripts.org/
- https://download.proxmox.com/images/system/

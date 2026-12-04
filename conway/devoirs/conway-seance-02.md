# Conway · Séance 2 : devoirs

- Si ce n'est pas encore fait, terminez l'installation des machines DMZ01 (Debian), WKS01 (Windows 10), DC01 (Windows Server 2022) et Kali, toujours sans câblage réseau. N'oubliez pas les drivers VirtIO pour les machines Windows.
- Installez OPNsense comme démontré en live
- Démarrez la Debian live dans une VM, avec une carte réseau VirtIO sur vmbr1 et le VLAN Tag vide, comme la carte LAN d'OPNsense.
- Configurez le réseau de la Debian live, soit avec une IP statique (seulement si l'interface LAN a son DHCP desactivé), soit via DHCP.
- Depuis la Debian live, vérifiez que le pare-feu répond avec un ping, puis ouvrez https://IP (IP d'OPNsense) dans Firefox.
- Arrêtez-vous à la page d'accueil de l'interface web : on configure OPNsense ensemble à la séance 3.

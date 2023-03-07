# 1. Aperçu du schéma
![Schéma de l'infrastructure de conteneurisation (1)](https://user-images.githubusercontent.com/32741920/223411904-799b610d-e4be-45b3-b782-027300dba41e.png)

# 2. Explications
Les services sont séparés sur deux serveurs dédiés virtuels différents:
* serveur DMZ:
   * accessible de l'intérieur et de l'extérieur;
   * contient les services qui sont disponibles pour tout le monde.
* serveur LAN:
   * accessible de l'intérieur mais pas de l'extérieur;
   * contient les services accessibles uniquement depuis l'intérieur du réseau;
   * contient les utilisateurs du réseau;

***
Le schéma original peut être visionné sur [Figma](https://www.figma.com/file/WE27iWD6sILDpLd6VhW4nR/Sch%C3%A9mas?t=9C0q2kxWgafgqJZR-1), où il est disponible en qualité complète.
> Designé par GROTARD Amaury avec l'aide de JEBBARI Mounir et EVERARD Matthew lors d'une réunion distancielle.
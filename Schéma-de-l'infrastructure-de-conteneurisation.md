# 1. Aperçu du schéma
![Schéma de l'infrastructure de conteneurisation (2)](https://user-images.githubusercontent.com/32741920/223085792-8622db16-82d0-4990-9af8-ab752ca07541.png)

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
Le schéma original peut être visionné sur [Figma](https://www.figma.com/file/vsCMnKaXy7CUD0gWHKXNEQ/Sch%C3%A9ma-infrastructure?node-id=1%3A3&t=YJ6zSPWkhfDENfRd-1), où il est disponible en qualité complète.
> Designé par GROTARD Amaury avec l'aide de JEBBARI Mounir et EVERARD Matthew lors d'une réunion distancielle.
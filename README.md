# Raphaël — canal de mises à jour

Dépôt public destiné uniquement à distribuer les versions installables de Raphaël. Les sources et les outils Raphaël Maître ne sont pas publiés dans ce dépôt.

Chaque version GitHub Release doit contenir exactement ces deux fichiers :

- `Raphael-Setup.exe` — installateur complet et autonome ;
- `Raphael-Setup.exe.sha256` — empreinte SHA-256 de l’installateur.

Les installations vérifient la dernière version publiée au démarrage. Elles téléchargent les deux fichiers, contrôlent l’empreinte, ferment Raphaël, installent la nouvelle version et le relancent. Les réglages personnels restent dans le profil Windows.

Le dépôt est public afin que les utilisateurs puissent lire les versions publiées sans compte GitHub. Seul l’outil Raphaël Maître publie des versions ; il demande un jeton GitHub au moment de publier et ne le conserve pas.

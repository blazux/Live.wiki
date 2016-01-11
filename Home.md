Bonjour, (yes it's in french as is the Live CD, seriously don't use it if you're not french)

Ce Live CD est fait sans grandes prétentions ni grandes compétences, principalement pour l'amusement et la culture personnelle de son créateur.

Quelques infos importantes : 
 - C'est à base d'Arch Linux, tout ce que vous savez à propos d'Arch linux est applicable sur Blazux
 - Bien qu'il y ait XFCE d'installé, l'interface graphique ne se lance pas au démarrage du système, c'est fait exprès, ça ne changera pas.
 - Il y a pas mal d'ajout par rapport au CD d'Arch Linux de base : XFCE 4 + cairodock, wicd, VLC, libre office, thunar (avec tout ce qu'il faut pour faire marcher les partages windows), gpicview, etc ... Normalement tout ce qu'il faut pour les activités courrantes.
 - Il y a quelques outils dédiés à la sécurité : metasploit-framework, armitage, aircrack, etc ... En cherchant bien vous trouverez aussi openVAS et greenbone security, leur configuration n'est pas terminée,
c'est pour la prochaine version.

Problèmes connus : 
 - PostgreSQL ne marche pas (d'où le message d'erreur au démarrage de msfconsole, c'est pas bien grave et c'est sur ma TODO liste)
 - openvas + gsad + redis ne marche pas non plus (pareil je m'en occupe)
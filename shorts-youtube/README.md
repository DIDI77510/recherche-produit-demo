# Shorts YouTube « Renaissance Amoureuse »

Pipeline de création automatique des Shorts (voix ElevenLabs « Couple », vidéos Pexels, sous-titres, mise en ligne YouTube).
Exécuté dans le workbench Composio : `pipe.py` (fonctions) et `specs.json` (textes et vidéos des Shorts 3 à 8).

## Format court (depuis le 15/11/2026)
Analyse des vues : les spectateurs partent vers 12 s. Nouveaux Shorts : 6-7 phrases (20-25 s), titre « geste + chiffre », thèmes disputes/communication et petits gestes d'affection.
Champ `ask` dans specs.json : question finale dite à voix haute (pour les commentaires) ; le guide n'est plus lu, il reste affiché à l'écran et dans la description.

## Thèmes (depuis le 26/11/2026, demande de BIB : « rester sur les thèmes qui ont le plus de vues »)
Les plus vus : câlin de 6 s (1 226), le mot que votre couple n'entend plus (1 208), 3 questions du dimanche contre les disputes (1 093), pause de 20 min (508), 3 mots qui arrêtent une dispute (448).
Les gestes d'affection sans conflit marchent mal (32 à 126 vues). Donc : au moins 2 Shorts sur 3 sur les DISPUTES (éviter, calmer, réparer), le reste sur la COMMUNICATION.

## Images (depuis le 04/12/2026)
« Le mot qui fait déraper toutes vos disputes » (KaQRYpd6iIQ) est resté à 0 vue : 4 de ses 5 vidéos Pexels étaient déjà dans d'autres Shorts. Il a été refait (Short 18b) avec des images neuves.
Règle : un nouveau Short a au maximum 2 vidéos Pexels en commun avec n'importe quel autre Short (`pipe.check_clips(k)`, appelé par `pipe.clips(k)`).
Pour trouver de nouvelles vidéos : recherche web « pexels video couple … » (site pexels.com), prendre l'ID à la fin de l'adresse pexels.com/video/…-ID/, puis `pipe.find_file(ID)` donne le nom du fichier vertical à mettre dans "clips".

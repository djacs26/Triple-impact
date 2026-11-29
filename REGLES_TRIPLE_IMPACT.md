# TRIPLE IMPACT — Règlement des modes de jeu

Version de référence : 29 novembre 2026

Ce document décrit les règles de jeu retenues comme base pour TRIPLE IMPACT. Il distingue les règles de compétition reconnues des variantes traditionnelles ou de loisir. En dehors du X01, plusieurs jeux n'ont pas un règlement mondial unique : les règles ci-dessous constituent donc la variante de référence de l'application et doivent être annoncées avant la partie.

## 1. Règles communes de saisie et de comptage

- Une volée comporte au maximum trois fléchettes.
- Une fléchette simple compte une fois la valeur du secteur ; un double compte deux fois ; un triple compte trois fois.
- Le Bull extérieur vaut 25 points ; le Bull intérieur vaut 50 points et compte comme un double 25 pour les sorties X01.
- Une fléchette manquée vaut zéro.
- Une fléchette qui rebondit ou tombe avant la fin de la volée ne marque aucun point et n'est pas relancée.
- Une partie se joue dans l'ordre des joueurs affiché. Une volée validée ne doit être comptabilisée qu'une fois.
- Une annulation doit restaurer exactement l'état antérieur : scores, marques, vies, manche, joueur actif, legs, historique et statistiques.
- Une victoire arrête immédiatement la partie ou le leg : les fléchettes restantes de la volée ne sont pas comptées.
- Toute variante doit être visible dans la configuration et dans le résumé de partie.

## 2. X01 — 301, 401, 501, 601, 701, 801, 901 et 1001

**Référence compétition : 501, Straight In / Double Out.** C'est le format de référence indiqué pour les compétitions WDF. Les autres totaux et les options Double In, Straight Out ou Master Out sont des variantes configurables, pas le format standard de compétition.

- Chaque joueur commence avec le total sélectionné.
- À chaque volée, le total des fléchettes valides est soustrait du restant.
- Straight In : chaque fléchette dans la cible compte dès le début.
- Double In : le joueur doit toucher un double pour commencer à marquer ; la fléchette qui active le joueur compte dans la volée. Les fléchettes précédentes de cette volée ne comptent pas.
- Double Out : il faut atteindre exactement zéro avec un double ou le Bull intérieur.
- Master Out : il faut atteindre exactement zéro avec un double, un triple ou le Bull intérieur.
- Straight Out : toute zone permettant d'atteindre exactement zéro termine le leg.
- BUST en Double Out ou Master Out : dépassement du restant, arrivée à 1, ou arrivée à zéro sans la sortie requise. Toute la volée est annulée et le score revient à sa valeur avant la volée.
- En Straight Out, dépasser le restant ou terminer sous zéro annule la volée ; laisser 1 n'est pas en soi un BUST.
- Dès qu'une sortie valide est réalisée, le leg s'arrête immédiatement.
- Un match en legs se joue au nombre de legs gagnants configuré. Le départ du leg suivant doit suivre une règle explicite et stable ; la rotation du joueur qui commence doit être contrôlée.
- Les statistiques X01 comptent chaque visite et le nombre de fléchettes réellement lancées jusqu'au BUST ou à la sortie. Une visite BUST n'ajoute aucun point au cumul des points marqués.

## 3. Cricket — Standard

Variante de Cricket utilisant les cibles 20, 19, 18, 17, 16, 15 et Bull.

- Simple = une marque ; double = deux marques ; triple = trois marques.
- Bull extérieur = une marque ; Bull intérieur = deux marques.
- Trois marques ferment une cible.
- Une cible fermée ne peut plus rapporter de points à ce joueur.
- En Standard, les marques excédentaires rapportent la valeur de la cible pour chaque marque excédentaire tant qu'au moins un adversaire n'a pas fermé cette cible.
- Les points sont ajoutés au score du joueur qui marque.
- Pour gagner, un joueur doit avoir fermé les sept cibles et avoir un score au moins égal à celui de chaque adversaire.
- Une égalité de score est acceptable uniquement si le joueur a fermé les sept cibles et que son score est égal ou supérieur à celui de chaque adversaire ; la fermeture des sept cibles reste obligatoire.

## 4. Cricket — Cut-Throat

Même cibles et même système de marques que le Cricket Standard.

- Les marques excédentaires rapportent la valeur de la cible aux adversaires qui n'ont pas fermé cette cible.
- Le joueur qui reçoit les points voit son score augmenter.
- Le but est de fermer les sept cibles et d'avoir le score le plus bas.
- Pour gagner, le joueur doit avoir fermé les sept cibles et avoir un score inférieur ou égal à celui de chaque adversaire, selon la règle d'égalité annoncée avant la partie.
- La variante retenue par l'application doit préciser le traitement des égalités ; aucune victoire ne doit être attribuée arbitrairement.

## 5. Cricket — Sans points

- Cibles : 20, 19, 18, 17, 16, 15 et Bull.
- Les simples, doubles et triples ajoutent respectivement une, deux ou trois marques ; Bull extérieur une marque, Bull intérieur deux.
- Aucun point n'est attribué.
- Le premier joueur à fermer les sept cibles gagne.
- Si plusieurs joueurs ferment les sept cibles dans la même séquence de jeu, l'ordre de validation doit déterminer le vainqueur uniquement si cette règle est annoncée.

## 6. Autour de l'horloge

Variante de loisir : progression de 1 à 20, puis Bull.

- Chaque joueur doit toucher la cible demandée pour passer à la suivante.
- La configuration choisit une variante : Simple uniquement, Double uniquement ou Triple uniquement.
- Les autres zones ne font pas progresser le joueur.
- Après le 20, la cible finale est le Bull ; le Bull extérieur ou intérieur valide la cible, quel que soit le réglage Simple, Double ou Triple appliqué aux numéros 1 à 20.
- Le premier joueur qui valide la cible finale gagne.
- Chaque joueur conserve sa propre progression ; un tour ne doit jamais modifier la progression d'un autre joueur.

## 7. Count-Up

Variante de loisir à nombre de volées défini.

- Chaque joueur joue le même nombre de volées.
- Chaque volée additionne les points de ses trois fléchettes (ou moins si la volée est interrompue selon la règle annoncée).
- Les points s'ajoutent au total cumulé du joueur.
- À la fin du nombre de volées, le total le plus élevé gagne.
- En cas d'égalité au meilleur total, la partie doit afficher une égalité ou appliquer une prolongation explicitement configurée ; elle ne doit pas choisir le premier joueur par défaut.

## 8. Shanghai

Variante de loisir à numéro de manche.

- Chaque manche correspond à un numéro cible, selon la cible de départ et le nombre de manches configurés.
- Seules les fléchettes touchant le numéro de la manche rapportent des points : simple = valeur du numéro, double = deux fois, triple = trois fois.
- Un Shanghai est réalisé lorsque le même joueur touche le simple, le double et le triple du numéro de la manche au cours de la même volée.
- Un Shanghai valide entraîne une victoire immédiate.
- Si aucun Shanghai n'est réalisé, le total le plus élevé à la fin des manches gagne.
- Les égalités doivent être signalées ; une règle de départage ne peut être appliquée que si elle a été annoncée.

## 9. Halve-It

Variante de loisir retenue : 20, 16, tout double, 17, tout triple, 18 et Bull.

- Tous les joueurs jouent la même cible pendant une manche.
- Aux manches 20, 16, 17 et 18, seules les zones du numéro demandé rapportent leur valeur réelle.
- À la manche « tout double », tout double des numéros 1 à 20 rapporte sa valeur réelle ; à la manche « tout triple », tout triple des numéros 1 à 20 rapporte sa valeur réelle.
- À la manche Bull, le Bull extérieur vaut 25 et le Bull intérieur vaut 50.
- Si le joueur ne touche pas une seule fois la cible pendant sa volée, son total est divisé par deux.
- La règle d'arrondi doit être identique pour tous les joueurs et explicitée. La version actuelle prévue utilise l'arrondi inférieur.
- Après la dernière cible, le total le plus élevé gagne ; une égalité est affichée comme telle.

## 10. Baseball

Variante de loisir en neuf manches.

- Les manches 1 à 9 correspondent aux secteurs numérotés 1 à 9.
- Seules les fléchettes dans le numéro de la manche rapportent.
- Simple = 1 point, double = 2 points, triple = 3 points.
- Les points des trois fléchettes sont additionnés au total du joueur.
- Tous les joueurs terminent les neuf manches, sauf règle de fin anticipée explicitement ajoutée.
- Le total le plus élevé gagne ; une égalité doit être affichée ou départagée selon une règle annoncée.

## 11. Killer

Variante de loisir ; les règles de Killer varient fortement selon les groupes.

Variante retenue à documenter dans l'application :
- Chaque joueur reçoit aléatoirement un numéro unique de 1 à 20 au démarrage. Le numéro est affiché sur son tableau de score avant sa première volée ; un numéro ne peut pas être attribué à deux joueurs.
- Chaque joueur commence avec le nombre de vies configuré.
- Un joueur devient Killer en touchant le double de son propre numéro.
- Une fois Killer, il retire une vie à un adversaire en touchant le double du numéro de cet adversaire.
- Les simples et triples ne retirent pas de vie.
- Un joueur à zéro vie est éliminé et son tour est ignoré.
- Le dernier joueur encore en vie gagne.
- L'application doit empêcher qu'un joueur éliminé rejoue et doit conserver exactement les vies après annulation.

## 12. Statistiques et égalités

- Une victoire est enregistrée séparément d'une égalité.
- Une égalité à la fin d'un jeu à score est conservée dans l'historique et incrémente le compteur d'égalités ; elle ne crédite aucune victoire individuelle.
- Les statistiques d'un X01 distinguent les visites, les fléchettes réellement lancées et les points effectivement marqués. Une visite BUST compte comme visite, mais ajoute zéro point au cumul des points marqués.

## 13. Contrôles qualité obligatoires avant validation

Pour chaque mode, tester au minimum :
1. Partie à deux joueurs et partie avec le nombre maximal autorisé.
2. Une volée de trois simples, une volée avec double/triple, Bull et MISS.
3. Un tour avec une, deux puis trois fléchettes.
4. Changement de joueur et de manche.
5. Victoire, égalité et cas limites.
6. Annulation après une volée normale, un BUST, une élimination et une victoire.
7. Vérification des scores, de l'historique, des statistiques et de la voix après annulation.
8. Fermeture puis réouverture de l'application et contrôle des données sauvegardées.

**État de validation :** ce document fixe les règles de référence et les variantes visées. Il ne constitue pas une preuve que le moteur actuel les applique déjà toutes correctement. Chaque règle doit être reliée à un test automatisé et à un essai complet dans Chrome avant de déclarer le mode validé.

## Sources de référence

- World Darts Federation, *Playing and Tournament Rules* : https://www.dartswdf.com/rules/ . Les formats WDF classés utilisent le 501, Straight In, Double Out, sauf dérogation publiée.
- WDF, *Playing and Tournament Rules*, édition révisée 2018 : https://site.dartswdf.com/wp-content/uploads/2020/05/2018-02-28_WDF_Playing_and_Tournament_Rules_rev20.pdf . Référence pour le comptage, le BUST, la sortie et l'arrêt du leg après une sortie valide.
- CountDarts, règles des jeux de groupe : https://countdarts.com/en/help/party-games . Source de la variante Halve-It (20, 16, tout double, 17, tout triple, 18, Bull) et d'une variante de Killer avec numéros uniques de 1 à 20.
- Les variantes de loisir n'ont pas toutes un règlement mondial unique. TRIPLE IMPACT nomme donc explicitement les variantes retenues ; elles ne doivent pas être présentées comme un règlement officiel WDF.

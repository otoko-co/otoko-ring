[English](printing-the-molds.md) · **Français**

# Fabriquer des anneaux souples en silicone pour la remontée testiculaire, de l'impression à l'anneau fini

Ce tutoriel suit le jeu de moules Sakura d'Otoko, du contre-moule imprimé en 3D jusqu'à l'anneau en silicone. La dernière partie dit à quoi sert l'anneau, ce que montrent les études, et pourquoi seul le spermogramme permet de savoir où tu en es.

Les fichiers STL sont sur Printables, en version de test : [moules Otoko Sakura, 13 tailles](https://www.printables.com/model/1948175-test-release-thermal-contraception-ring-mold-otoko). Partage tes tirages et ce qui rate dans les commentaires.

Otoko est une association loi 1901 qui documente la contraception testiculaire thermique et la transmet en open source. Les fichiers sont libres sous licence CC BY 4.0, usage commercial compris : crédite « Otoko - Contraception Autonome » et mets un lien vers https://otoko.co/.

## 1. Les trois étages du kit

Le kit a trois étages, et chacun sert à fabriquer le suivant :

1. **Le contre-moule**, imprimé en PLA : une boîte en cinq pièces (A, B, C et deux cerclages), plus le modèle de l'anneau (partie D), suspendu à l'intérieur.
2. **Le moule en silicone**, coulé une fois dans le contre-moule. Un moule donne 15 à 20 anneaux.
3. **Les anneaux**, coulés dans le moule en silicone.

Aucune pièce imprimée ne touche la peau. Seul le silicone platine durci de l'anneau est en contact avec elle.

## 2. Choisir sa taille

Il existe 13 tailles, de 34 à 46. Le chiffre donne le diamètre intérieur de l'anneau en millimètres. Chaque taille a son propre zip de cinq fichiers : les parties A, B et C, le cerclage (partie E) et la partie D.

Ne mélange jamais deux tailles. La boîte est mise à l'échelle de son anneau : un noyau de taille 37 dans une boîte de taille 43 donne un moule qui ne correspond à rien.

La bonne taille se trouve en essayant des anneaux, jamais sur un tableau. Trop petit, l'anneau marque et serre ; trop grand, il glisse et les testicules redescendent. Prends le temps de choisir pour ton corps, et imprime aussi les tailles voisines si tu hésites.

## 3. Imprimer le contre-moule

Pour un contre-moule complet, imprime :

| Pièce | Exemplaires | Rôle |
|---|---|---|
| A | 1 | demi-coque, porte le fond de la cavité et le numéro de taille |
| B | 1 | la demi-coque opposée |
| C | 1 | le noyau central, forme l'intérieur du moule |
| E (cerclage) | 2 | bandes extérieures qui serrent A et B l'une contre l'autre : imprime deux fois le même fichier |
| D | 1 | le modèle de l'anneau, solidaire de la barre qui repose dans les encoches de A, B et C |

**A, B, C et les cerclages, en FDM.** Réglages qu'Otoko utilise sur une imprimante Bambu Lab, buse de 0,4 mm : PLA, couches de 0,20 mm, 3 parois, générateur de parois Arachne, bordure (brim) de 6 mm sur A, B et C, sans supports. Imprime les pièces dans la position du fichier.

**La partie D, le modèle de l'anneau.** C'est la pièce dont chaque anneau reprendra la surface : elle mérite l'impression la plus fine que tu puisses faire. Prends le fichier qui se termine par `-sur-barre` : il est déjà retourné, posé sur sa barre. Deux options :

- **Résine** : Otoko imprime ses parties D en résine, inclinées de 15 degrés, avec des supports sous la barre seulement, jamais sur l'anneau.
- **FDM** : possible, avec des couches fines (0,08 mm) ou une buse plus petite. Chaque ligne de couche sur la partie D devient une strie sur l'anneau : ponce-la jusqu'à ce qu'elle soit lisse.

## 4. Assembler la boîte

1. Pose le noyau C debout sur ton plan de travail.
2. Referme les deux demi-coques A et B autour de lui. Les encoches en haut de A, B et C s'alignent.
3. Fais glisser les deux cerclages sur A et B pour fermer la boîte, un en bas et un en haut.
4. Nettoie la partie D avec un chiffon et de l'alcool isopropylique, puis laisse-la bien sécher : un reste d'alcool sur D empêche le silicone de durcir. Une partie D sale gâche le moule, puis chaque anneau coulé dedans.

Vérifie que la boîte est étanche avant de couler. Un essai à l'eau ne coûte rien ; une fuite de silicone coûte un moule.

## 5. Couler le moule en silicone

Pour le moule aussi, prends un silicone **catalysé platine**, plus ferme que celui des anneaux : Dragon Skin 20 NV ou 25 NV si tu peux, 10 NV sinon, sans huile silicone. Compte environ 80 g par moule, selon la taille. Des traces de silicone catalysé étain peuvent empêcher le silicone platine de durcir, et tes anneaux resteraient collants.

1. Enduis l'intérieur de la boîte et la partie D d'une fine couche d'agent démoulant.
2. Mélange les deux composants à poids exactement égaux, sur une balance au 0,1 g près. Mélange en repliant, sans fouetter, et racle le fond et les bords.
3. Dégaze le mélange sous vide, 200 à 240 g par gobelet au plus : sous vide, le silicone triple de volume et déborderait.
4. Verse lentement, en un seul point et en filet fin, jusqu'à remplir la boîte aux deux tiers environ.
5. Descends la partie D dans le silicone, bien centrée, sa barre posée dans les encoches. Complète ensuite jusqu'à ce que le silicone arrive au ras du haut de D.
6. Laisse durcir à température ambiante. **Ne mets jamais le contre-moule en PLA au four** : le PLA ramollit bien en dessous des températures de cuisson.
7. Démoule : retire les cerclages. Enfonce un tournevis plat droit vers le bas dans la jointure entre le silicone et A ou B, et fais couler un peu d'alcool isopropylique dans l'interstice : il se glisse entre le PLA et le silicone et casse l'effet ventouse. Ouvre A et B, sors D en la tenant par sa barre, puis pousse le noyau C hors du moule.

Avec ces fichiers, chaque moule a la même épaisseur de 4,9 mm de silicone sous l'anneau, quelle que soit la taille. C'est cette épaisseur qui fixe la quantité de silicone par moule.

## 6. Couler les anneaux

La recette d'anneau d'Otoko : silicone catalysé platine, dureté Shore 10A, mélangé 1:1 (Otoko utilise le Dragon Skin 10 NV de Smooth-On), avec environ 5 à 7 % d'huile silicone (1000 cSt) pour la souplesse et une pincée de mica de qualité cosmétique, adapté au contact de la peau, pour la couleur.

1. **Prépare tout avant** : une bâche sur le plan de travail, des seringues et des gobelets propres, les moules enduits d'agent démoulant. Allume le four au premier mélange, pas avant, pour que la pièce reste fraîche. Une fois la partie B du silicone ajoutée, tu as environ 15 minutes.
2. **Mélange** dans cet ordre : partie A, huile, mica, puis partie B en dernier, exactement au même poids que la partie A.
3. **Dégaze** 3 à 4 minutes.
4. **Injecte** avec une seringue de 20 mL, lentement, par un point bas, évents vers le haut, et remplis un peu au-delà du plein. Ne remets jamais un moule rempli sous vide.
5. **Fais durcir** 25 à 30 minutes entre 60 et 70 °C, ou environ 70 minutes à température ambiante. Le moule en silicone peut aller au four ; le contre-moule en PLA, jamais.
6. **Démoule** en écartant le moule, jamais en tirant sur l'anneau.
7. **Post-cuis** les anneaux 2 heures à 80 °C. Ils gagnent en résistance à la déchirure. Beaucoup de gens sautent cette étape : garde-la. Vérifie la température de ton four avec un thermomètre.
8. **Ébarbe** avec des ciseaux à fil, anneau retourné, la lame glissant le long de l'anneau, jamais vers l'intérieur.
9. **Trie** chaque anneau. Un anneau avec une bulle, une entaille ou une zone collante est mis de côté, jamais porté.
10. **Nettoie** avant usage : savon, puis plus de 10 minutes dans l'eau bouillante, puis séchage.

Pour travailler en sécurité : gants en nitrile ou en vinyle (jamais en latex, qui empêche le silicone de durcir), pièce aérée, idéalement entre 20 et 25 °C (le silicone se travaille mieux au frais), mica et agent démoulant adaptés au contact de la peau.

## 7. À quoi sert l'anneau

Les testicules produisent les spermatozoïdes à quelques degrés de moins que la température du corps. Porté à la base de la verge, l'anneau maintient les testicules en haut, dans les canaux inguinaux, à l'intérieur du corps. À cette place, la chaleur du corps met en pause la production de spermatozoïdes. L'anneau lui-même n'agit pas sur les spermatozoïdes : il change seulement la position des testicules.[^mieusset-bujan-1994]

Le protocole étudié en France, c'est 15 heures de port par jour, chaque jour. Porter l'anneau, même jour et nuit pendant un an, ne garantit rien à lui seul : seuls les spermogrammes faits en laboratoire le disent. Le premier se fait au moins trois mois après le début. Le guide pratique de Soufir et Mieusset (2012) demande deux résultats sous 1 million de spermatozoïdes mobiles par mL, à trois semaines d'écart.[^soufir-mieusset-2012] D'ici là, utilise une autre méthode. L'effet est réversible : la production de spermatozoïdes revient après l'arrêt.[^mieusset-bujan-1994]

Au-delà de la physiologie, il y a le consentement. La personne qui porte l'anneau n'est pas celle qui porterait une grossesse : vous choisissez donc la méthode à deux, en sachant ce qui est vraiment fait. Quelques points à se dire : combien de tests et à quel rythme, combien d'heures de port, et faut-il garder une autre méthode une fois les tests sous le seuil.

Où en sont les preuves :

- Preuve modérée : une étude prospective de Mieusset et Bujan (1994) sur 9 couples est la principale preuve de la méthode ; d'autres petites études ont utilisé d'autres dispositifs.[^mieusset-bujan-1994]
- Pas encore de preuve : l'anneau Sakura n'a jamais été testé dans un essai clinique.
- Source solide : l'Académie européenne d'andrologie et la Société américaine d'andrologie recommandent de ne pas utiliser la chaleur comme contraception en dehors des essais cliniques, tant que des essais plus larges n'existent pas.[^wang-2024-eaa-asa]
- Statut de l'anneau : Otoko le fabrique à la main, comme un prototype, sans certification de dispositif médical. Il ne fait pas la contraception : il maintient seulement les testicules en haut. Il doit tenir à la base de la verge sans faire mal. La méthode ne protège pas des infections sexuellement transmissibles.

La méthode reste expérimentale, et les personnes qui la pratiquent mesurent elles-mêmes leurs résultats, un spermogramme après l'autre. Parles-en à un·e médecin, une sage-femme ou un·e urologue avant de commencer : ces pros peuvent prescrire les spermogrammes et vérifier les contre-indications.

## Pour aller plus loin

- [otoko.co](https://otoko.co/) : le projet et comment commencer
- [La contraception thermique](https://otoko.co/contraception-thermique/), avec ses sources
- [Le wiki d'Otoko](https://wiki.otoko.co), tous les guides
- [Le dépôt GitHub otoko-co/otoko-ring](https://github.com/otoko-co/otoko-ring) : photos, guides, licence, citation

[^mieusset-bujan-1994]: Mieusset R, Bujan L. The potential of mild testicular heating as a safe, effective and reversible contraceptive method for men. International Journal of Andrology, 1994;17(4):186-191. https://doi.org/10.1111/j.1365-2605.1994.tb01241.x. Étude prospective, 9 couples, niveau de preuve modéré.
[^soufir-mieusset-2012]: Soufir J-C, Mieusset R. Guide pratique d'une contraception masculine hormonale ou thermique. Basic and Clinical Andrology, 2012;22(3):211-215. https://doi.org/10.1007/s12610-012-0192-1. Guide pratique, niveau de preuve faible.
[^wang-2024-eaa-asa]: Wang C, Meriggiola MC, Amory JK et al. Practice and development of male contraception: European Academy of Andrology and American Society of Andrology guidelines. Andrology, 2024;12(7):1470-1500. https://doi.org/10.1111/andr.13525. Recommandation 11.

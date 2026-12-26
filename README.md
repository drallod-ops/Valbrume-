<p align="center"><img src="icon-512.png" width="160" alt="Icône de La Lignée de Valbrume"></p>

# La Lignée de Valbrume

RPG mobile multi-générationnel, en français, jouable dans le navigateur (un fichier HTML et un dossier d’images, aucune dépendance à installer).

## Jouer

- En ligne : activez GitHub Pages (Settings → Pages → Branch `main`, dossier `/root`), puis ouvrez `https://<votre-pseudo>.github.io/<nom-du-dépôt>/`.
- En local : ouvrez simplement `index.html` dans un navigateur.
- Sur téléphone : ouvrez la page puis « Ajouter à l’écran d’accueil » pour l’installer comme une application.

## Le jeu

- Carte et voyages, avec quelques embuscades.
- 5 chapitres, jusqu’au sacre, dont l’histoire varie selon les Chroniques des lignées précédentes (légendes, âmes errantes, tombes, état du monde, village).
- 5 classes (guerrier, mage, clerc, rôdeur, gardien), compétences débloquées avec l’expérience, résistances simplifiées.
- Combat tour par tour : intentions des ennemis visibles, garde à briser, gestes à réussir du bout du doigt pour attaquer (un par classe) et pour se défendre (selon l’ennemi), jauge d’élan et coups de maître, mode automatique.
- Braises : au fond du Puits des Brumes seulement. Une carte sur trois à chaque étage (45 cartes, 7 familles, résonances et alliances) ; elles s’éteignent à la remontée.
- La Cour de la Brume : des ennemis nommés, avec un rang et de la mémoire, qui se déplacent sur la carte, volent les armes et reviennent se venger.
- La Longue Nuit : toutes les trois campagnes, défense du village en temps réel, au doigt. Les chances s’affichent dès le printemps ; une défaite laisse un bâtiment en ruine et un seigneur installé sur un lieu.
- Familiers : œufs à couver, 12 espèces en 3 couleurs. Un familier accompagne le groupe et protège son maître, trois autres travaillent à la ménagerie, une fois bâtie.
- Les Corbeval, famille rivale : chaque hiver, la première famille de l’année gagne une remise au village, l’autre paie plus cher.
- Équipement : deux types d’armes par classe, chacun avec sa façon de jouer, un seul pouvoir par objet, des légendaires, une forge, et la mémoire des armes transmises. La carte de butin annonce les chances de victoire avant et après.
- Campagnes de 8 jours : almanach, météo, et chaque jour le même choix sur place (combattre au hasard, explorer sans combat, faire le travail du lieu), en plus de voyager ou se reposer. La nuit rend un tiers des forces, le village rend tout. Un contrat par campagne, disputé aux Corbeval.
- La Gazette de Valbrume : une seule grande lecture par campagne, en hiver, avec une seule décision à prendre.
- Défi du jour : une descente tirée de la date, identique pour tous, sans serveur ; résultat à partager.
- Lignée : une campagne dure deux ans. Mariage, naissances, enfance à orienter chaque hiver, choix d’une voie, vieillissement, retraite avec un trait à léguer, succession. Une défaite laisse une cicatrice, la troisième tue.
- Difficulté fixe par lieu et par boss, avec trois réglages (Douce, Normale, Rude).
- L’auberge : c’est là que se forme le groupe (famille, renforts, compagnons).
- Carnet de souvenirs pour chaque personnage.
- Chantiers : huit bâtiments à acheter, chacun pour un besoin (la Fosse et ses paris pour l’or, le temple pour les soins, le treuil du Puits pour l’équipement, la ménagerie pour les familiers, la banque pour l’or…), conservés d’une lignée à l’autre.
- Puits des Brumes : un donjon sans fond, ouvert dès le chapitre I, une descente par campagne (deux avec un meilleur treuil), hanté par les ancêtres tombés.
- Le Royaume, débloqué au chapitre V : la vallée en treize terres à prendre, bâtir et défendre. Huit saisons valent une campagne. Le héros, ses grands enfants, ses compagnons et ses vassaux portent des bannières ; les rivaux sont ceux de la campagne, avec leurs rancunes. Batailles en trois chocs, duels contre les chefs, audiences, production même jeu fermé (dix heures au plus).
- La couronne d’Aldor : gardée, la Brume monte et finit par réclamer le trône ; brisée, on règne par la confiance du peuple.
- Talismans qui gagnent en puissance de génération en génération.
- Arbre généalogique, exploits conservés d’une lignée à l’autre.
- Musique et sons générés par le jeu (aucun fichier audio).
- Export / import de sauvegarde.

## Sauvegarde

La partie est enregistrée dans le navigateur (localStorage). Utilisez l’export de sauvegarde pour la transférer d’un appareil à l’autre.

## Les images

Les peintures du dossier `art/` ont été générées pour ce jeu avec un modèle ouvert de Hugging Face, `Lykon/dreamshaper-xl-lightning` (licence OpenRAIL++), puis détourées avec `ZhengPeng7/BiRefNet_lite` (licence MIT). Si une image manque, le jeu affiche à la place son ancien dessin.

## Mises à jour

### 6.1 : Le geste juste

- Attaquer se joue à la main : un geste par classe, un enchaînement pour les coups de maître. Un geste parfait porte 30 % plus fort, un geste raté 20 % moins.
- Se défendre change selon l’ennemi : cercle, esquive d’un côté, charge à encaisser, enchaînements des boss.
- Trois choix par jour, toujours les mêmes : combattre, explorer, ou le travail du lieu (douze activités).
- Les ennemis ne fuient plus d’avance. Parfois, le dernier debout détale, et on peut le rattraper.
- Bouton « Traquer » pour les seigneurs de la Cour. Réglages séparés pour les parades et les attaques.

### 6.0 : La Couronne de Valbrume

- Chapitre V, en deux versions selon le sort de la couronne : rallier trois peuples sur cinq, passer la nuit sur le vieux trône, puis le sacre.
- Nouveau mode, le Royaume : écran d’accueil et onglet dédiés, carte des terres, bannières, chantiers, trêves, vassaux et trahisons.
- Les chefs rencontrés pendant l’histoire reviennent en alliés ou en rivaux selon ce qu’on leur a fait.
- La couronne passe à l’héritier en cas de mort ou de retraite.
- Trois exploits et 29 images de plus.

### 5.1 : Le sang et les saisons

- Une campagne dure deux ans : les enfants grandissent pendant qu’on joue. Naissance, éducation, choix de la voie, mort et passage de flambeau deviennent de vraies scènes.
- Difficulté fixe : chaque lieu et chaque boss a sa force. Les étiquettes de danger disent vrai, la fuite peut échouer, et elle est impossible face à un boss.
- Les ennemis dépassés s’enfuient et laissent leur butin.
- Braises réservées au Puits des Brumes. À la retraite, on lègue un trait.
- La Longue Nuit peut être perdue : bâtiment en ruine à relever, lieu occupé à libérer.
- Le jour seul : voyager, fouiller, se reposer. Plus d’écran de nuit.
- Équipement refait : deux armes par classe avec chacune un style, un seul pouvoir par objet, moins de butin mais toujours utile, choix de l’arme avant un boss. Les talismans sont une pièce d’équipement comme les autres.
- L’auberge sert à former le groupe. Onglets Famille et Journal refaits.
- Début plus rapide : un familier et le Puits dès le chapitre I.
- Retirés : les Lauriers, la course à part contre les Corbeval (elle se joue sur l’honneur).
- Les parties de la 5.0 sont converties : talismans, propriétés et braises du sang en trop deviennent des éclats.

### 5.0 : Huile et ténèbres

- Refonte graphique complète, en fantasy sombre peinte : lieux, créatures, boss, seigneurs, personnages, équipement, familiers et braises.
- Portraits de famille qui vieillissent, même visage de l’enfance à la vieillesse.
- En combat, l’arme et le niveau d’armure de chaque personnage se voient ; une arme rare luit.
- Entrées en scène des boss, des seigneurs et des élites.
- Thème sombre permanent, nouvelle icône.
- Les images sont gardées dans le téléphone : une mise à jour ne les retélécharge pas.
- Difficulté refaite : les ennemis suivent la puissance réelle du groupe (équipement, braises, familier, parades). Être bien équipé avantage toujours, sans rendre les combats gagnés d’avance. Trois niveaux au choix.
- Course annuelle contre les Corbeval : ils gagnent de l’honneur au rythme de la lignée, prennent le contrat de l’année et défient en duel sur la place. Prix du village à −20 % ou +20 % selon le verdict de l’hiver.
- Potions : une besace de trois fioles, plus fortes, remplie au printemps et à l’auberge. Le surplus d’une ancienne partie est revendu.
- Familiers : moins d’œufs, pas de doublons (le petit fait grandir l’aîné), un travail pour ceux qui restent au village une fois la ménagerie bâtie.
- Braises plus rares et plus fortes : deux soirs par campagne, plus les grandes victoires. Trois au plus dans le sang de la famille, transmises à la retraite.
- Trois cicatrices : une défaite en laisse une (deux face à un boss), la troisième tue. L’héritier d’un héros retraité commence bien plus fort que celui d’un héros tombé.
- Campagnes de 8 jours, une route par jour.
- Moins d’écrans et de texte : victoires en une ligne, équipement résumé, fiches repliables, bouton « Équiper au mieux ».
- Les lieux et les mécaniques s’ouvrent un par un, au fil des trois premiers chapitres.
- Chapitre IV étoffé : 11 étapes au lieu de 5, 2 lieux (île aux Cloches, palais sous la mer), 2 boss de plus, 2 ennemis, un navire à payer, 3 choix qui comptent, et un boss final à deux formes. Une partie en cours reprend à la bonne étape.
- Forge en deux onglets, améliorer et acheter, avec le gain et le prix sur chaque bouton. L’étal indique enfin si une pièce est meilleure que la tienne.
- L’or sert davantage : une banque qui le protège des défaites et des pillages, et une commande de maître (pièce légendaire, très chère, livrée au printemps).
- Structure repensée : une page par jour au camp, une Gazette par an, un bâtiment par besoin. Retirés : l’entraînement et les revanches de l’arène, le tableau des primes, les quatre fêtes, les événements aléatoires, le cimetière et les petites corvées quotidiennes.
- Le marché rejoint le temple, la bibliothèque rejoint la salle d’armes ; l’or dépensé en double est rendu.

### 4.0 : La Cour de la Brume

- Les Braises remplacent les bénédictions, en campagne, dans le Puits des Brumes et dans le défi du jour.
- Combat repris : les personnages sont sur le terrain, chaque ennemi annonce son geste et sa cible, garde brisable, gestes propres à chaque créature. Un coup ordinaire ne tue plus quelqu’un en pleine forme ; les combats durent un peu plus longtemps.
- La Cour : jusqu’à six seigneurs, domaines, rivalités, évasions, vengeance.
- La Longue Nuit et l’entraînement sur les remparts.
- Œufs de brume, familiers et album.
- 11 exploits de plus, équilibrage complet des lieux, des boss, du Puits et du défi.

### 3.0 : Le fer et la mémoire

- Équipement refait de zéro : objets trouvés, achetés, renforcés, visibles sur les personnages. Les ennemis se règlent désormais sur un groupe type, et non plus sur l’équipement du joueur.
- Les armes se souviennent de leurs victoires et se renforcent à chaque transmission.
- Les jours : almanach, six types de météo, voyage au jour le jour, lever du soleil, bivouac, pleine lune ; possibilité de laisser passer plusieurs années.
- Combat : parade manuelle (désactivable), élan, coups de maître, élites, effets visuels.
- Primes, défi du jour, armurerie des légendes, 10 exploits de plus.
- Fosse et Puits des Brumes : ils rapportent aussi de l’équipement.
- Correction : la barre de vie des ennemis était invisible.

### 2.0 : Le roi sans tombeau

- Chapitre IV (3 versions selon les chroniques, 2 boss, 2 lieux, 2 champions, 3 quêtes, une compagne).
- Classe Rôdeur et ses deux spécialités, Tireur d’élite et Trappeur.
- Puits des Brumes, 14 talismans, 24 exploits, arbre généalogique, saisons sur la carte, musique et sons.
- Corrections : l’entraînement et les revanches de l’arène fonctionnent de nouveau ; le mode hors ligne s’installe correctement ; les icônes manquantes ont été ajoutées.

Les sauvegardes de la version précédente sont reprises automatiquement.

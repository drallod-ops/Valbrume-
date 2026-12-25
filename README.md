<p align="center"><img src="logo.svg" width="160" alt="Logo de La Lignée de Valbrume"></p>

# La Lignée de Valbrume

RPG mobile multi-générationnel, en français, jouable dans le navigateur (un fichier HTML et un dossier d’images, aucune dépendance à installer).

## Jouer

- En ligne : activez GitHub Pages (Settings → Pages → Branch `main`, dossier `/root`), puis ouvrez `https://<votre-pseudo>.github.io/<nom-du-dépôt>/`.
- En local : ouvrez simplement `index.html` dans un navigateur.
- Sur téléphone : ouvrez la page puis « Ajouter à l’écran d’accueil » pour l’installer comme une application.

## Le jeu

- Carte et voyages, avec quelques embuscades.
- 4 chapitres dont l’histoire varie selon les Chroniques des lignées précédentes (légendes, âmes errantes, tombes, état du monde, village).
- 5 classes (guerrier, mage, clerc, rôdeur, gardien), compétences débloquées avec l’expérience, résistances simplifiées.
- Combat tour par tour : intentions des ennemis visibles, garde à briser, parade à toucher au bon moment, jauge d’élan et coups de maître, mode automatique.
- Braises : une carte sur trois, deux soirs par campagne et après les grandes victoires (45 cartes, 7 familles, résonances et alliances) ; à la retraite du héros, l’une d’elles passe dans le sang de la famille.
- La Cour de la Brume : des ennemis nommés, avec un rang et de la mémoire, qui se déplacent sur la carte, volent les armes et reviennent se venger.
- La Longue Nuit : tous les trois ou quatre ans, défense du village en temps réel, au doigt.
- Familiers : œufs à couver, 12 espèces en 3 couleurs. Un familier accompagne le groupe et protège son maître, trois autres travaillent à la ménagerie, une fois bâtie.
- Les Corbeval, famille rivale : chaque hiver, la première famille de l’année gagne une remise au village, l’autre paie plus cher.
- Équipement : 10 formes d’armes, 4 armures, 23 propriétés, 18 objets légendaires, forge (renforcer, élever, retremper, baptiser) et mémoire des armes transmises.
- Campagnes de 8 jours : almanach, météo, une seule page par jour au camp (la nuit, et la piste du lendemain avec sa difficulté), chasses de nuit, un contrat par an disputé aux Corbeval.
- La Gazette de Valbrume : une seule grande lecture par an, en hiver, avec une seule décision à prendre.
- Défi du jour : une descente tirée de la date, identique pour tous, sans serveur ; résultat à partager.
- Lignée : mariage, enfants aux talents révélés en grandissant, héritage des traits, vieillissement, retraite, succession. Une défaite laisse une cicatrice, la troisième tue : mieux vaut passer le flambeau à temps.
- Difficulté au choix (Douce, Normale, Rude), réglée sur la puissance réelle du groupe.
- Compagnons uniques qui se lient à la famille, lames à louer à l’auberge.
- Carnet de souvenirs pour chaque personnage.
- Chantiers : huit bâtiments à acheter, chacun pour un besoin (la Fosse et ses paris pour l’or, le temple pour les soins, le treuil du Puits pour l’équipement, la ménagerie pour les familiers, la banque pour l’or…), conservés d’une lignée à l’autre.
- Puits des Brumes : un donjon sans fond, une ou deux descentes par an une fois le treuil bâti, hanté par les ancêtres tombés.
- Talismans qui gagnent en puissance de génération en génération.
- Arbre généalogique, exploits conservés d’une lignée à l’autre.
- Musique et sons générés par le jeu (aucun fichier audio).
- Export / import de sauvegarde.

## Sauvegarde

La partie est enregistrée dans le navigateur (localStorage). Utilisez l’export de sauvegarde pour la transférer d’un appareil à l’autre.

## Les images

Les peintures du dossier `art/` ont été générées pour ce jeu avec un modèle ouvert de Hugging Face, `Lykon/dreamshaper-xl-lightning` (licence OpenRAIL++), puis détourées avec `ZhengPeng7/BiRefNet_lite` (licence MIT). Si une image manque, le jeu affiche à la place son ancien dessin.

## Mises à jour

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

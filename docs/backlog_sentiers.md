- Sylvie :
    + En tant que débutante et membre de l'association, 
    + Je veux pouvoir me connecter au site facilement,
    + Afin de pouvoir m'inscrire aux sorties.

        * Étant donné mon manque d'aisance pour le numérique,
        * Quand je me connecte au site,
        * alors, je visualise facilement le planning des sorties. 

        * Étant donné que je visualise le planning,
        * Quand je clique sur la sortie qui m'intéresse,
        * Alors un formulaire d'inscription s'affiche.  

        * Étant donné que le formulaire apparaît,
        * Quand je valide mes coordonnées, 
        * Alors je reçois une notification de confirmation.

- Christian :
    + En tant que randonneur aguéri,
    + Je veux trouver des randonnées associées à un maximum d'informations précises,
    + Afin de sélectionner avec intérêts celles qui me correspondent.

        * Étant donné le site actuel,
        * Quand je tente une recherche selon les critères de difficultés et de durée,
        * Alors je vois que le site n'est plus à jour depuis très longtemps.

        * Étant donné que je ne trouve pas ce que je recherche,
        * Quand je me tourne vers d'autres sites de randonnées, 
        * Alors je remarque que les autres applications manquent tous d'optimisation sur plusieurs points.

        * Étant donné que ces autres applications proposent chacune des points forts et des points faibles,
        * Quand je switch, je perds un temps considérable, 
        * Alors je suis dans l'attente, d'une meilleure application (ergonomique, accessible et complète).

- Guy : 
    + En tant que membre actif et bénévole de l'association,
    + Je veux pouvoir simplifier les réservations pour les sorties,
    + Afin de perdre le moins de temps possible.

        * Étant donné l'organisation actuelle,
        * Quand j'organise une sortie, tout passe par des réservations téléphoniques,
        * Alors j'aimerais réduire la charge d'appels en automatisant les inscriptions sur le site.

        * Étant donné que toutes les informations sont sur des fiches,
        * Quand je dois informer un adhérent sur une randonnée,
        * Alors je voudrais que les fiches soient numérisées pour retrouver l'information plus rapidement.

        * Étant donné que certains de nos adhérents manquent d'aisance dans le numérique,
        * Quand ils souhaitent des informations sur une sortie, 
        * Alors j'apprécierais pouvoir les assister dans leurs recherches d'informations et dans leurs démarches d'inscriptions.
    
Lot A : Nicolas :
  ### User story 1 page d'accueil
+ En tant que personne qui n'est pas à l'aise avec le numérique, je veux voir directement les informations sur les sorties sur la page d'accueil afin de pouvoir m'y inscrire :
    * Étant donné l'affichage de l'agenda et de l'actualité de l'association sur la page d'accueil, quand je clique sur une sortie, alors les informations sur les sorties apparaissent.
    * Étant donné que je consulte l'agenda des sorties sur un écran de smartphone, quand je zoom avec deux doigts sur l'écran, alors le texte s'agrandit et reste parfaitement lisible.
  
### User story 2 en-tête 
+ En tant que personne qui n'est pas à l'aise avec le numérique, je veux que l'en-tête soit accessible afin de retrouver facilement mon cheminement si je m'égare sur le site :
    * Étant donné que je me trouve sur n'importe quelle page du site, quand je clique sur le logo de l'assocation placé sur l'en-tête alors je reviens vers la page d'accueil.
    * Étant donné que je scroll vers le bas de page, quand je navigue verticalement alors l'entête est toujours visible pour que je puisse revenir à l'accueil.
    * Étant donné qu'un bouton (menu hamburger) est placé dans l'en-tête, quand je clique sur ce bouton alors toutes les rubriques du site apparaissent dont l'agenda des sorties ou la recherche de sentiers.
    * Étant donné que l'en-tête contient un bouton recherche (symbole loupe), quand je clique sur ce bouton alors je peux rechercher un sentier en tapant son nom.

### user story 3 pied de page 
+  En tant que membre de l'association et personne qui n'est pas à l'aise avec l'outil numérique, je veux retrouver les coordonnées de l'association dans le pied de page afin de les contacter depuis n'importe quelle page : 
    * Étant donné que le pied de page indique les coordonnées de l'association (téléphone, mail), quand je fais défiler vers le bas d'une page, je retrouve le numéro de l'association.
    * Étant donné que je consulte le site sur smartphone, quand j'appuie sur le numéro de téléphone dans le pied de page, alors mon appareil me propose directement d'appeler l'association.

### user story 4 pied de page
+ En tant que membre de l'association et peu à l'aise avec le numérique, je veux accéder aux mentions légales depuis le pied de page afin de consulter les informations officielles de l'association 
    * Étant donné que je souhaite vérifier la gestion de mes données personnelles, quand je clique sur le lien "mentions légales" sur le pied de page, alors le texte réglementaire recherché s'affiche.
    * Étant donné que je souhaite connaître qui est le responsable du site, quand je clique sur le lien "mentions légales", cette information m'est clairement affichée.

### user story 5 navigation
+ En tant que membre de l'association peu à l'aise avec l'outil numérique souhaitant passer des actualités de l'association vers la recherche de sentiers, je veux naviguer entre le site vitrine et l'application afin de vivre une expérience simple et facile :
    * Étant donné que je me trouve sur le site vitrine, quand je clique sur le bouton d'accès aux sentiers alors l'application "sentiers" s'ouvre dans le même onglet avec la même charte graphique.
    * Étant donné que je me trouve sur l'application web, si je souhaite revenir au site vitrine, quand je clique sur le bouton d'accès au site vitrine, alors ce dernier s'ouvre dans le même onglet.

Lot B : Gersende : user stories (liste, filtres, recherche)

* US1 - B1 : Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur :  

 En tant que randonneuse débutante qui utilise surtout son smartphone, 
 Je veux voir la liste des sentiers avec, pour chacun, l'affichage de la photo, la difficulté, la durée, le dénivelé et le secteur, 
 Afin de découvrir de nouveaux sentiers adaptés à mon niveau sans avoir à ouvrir chaque fiche.

Critères d'acceptation :  
1.  Étant donné que j'ouvre la page « Sentiers » sur mon smartphone,
    Quand la page a fini de charger,
    Alors les 30 sentiers s'affichent sous forme de cards. Chaque card montre directement la photo, le nom, la difficulté, la durée, le dénivelé et le secteur.
2.  Étant donné que je consulte une card de sentier,
    Quand je lis sa difficulté, 
    Alors celle-ci est précisée (Facile, Moyen ou Difficile) et pas seulement indiquée par une couleur ou une icône. La photo a un texte alternatif qui reprend le nom du sentier si elle ne s'affiche pas après le chargement de la page.
3.  Étant donné qu'un sentier m'intéresse,
    Quand je touche sa card (ou que je l'atteins avec la touche Tab puis que j'appuie sur Entrée), alors sa fiche détaillée s'ouvre. Toute la card est cliquable, pas seulement le nom.

* US2 - B2 : Filtrer par difficulté, durée, secteur, et trier

En tant que randonneur expérimenté arrivé récemment sur l'île,
Je veux filtrer les sentiers par difficulté, durée, secteur et dénivelé,
Afin de construire un programme de sorties progressif en commençant par les sentiers les moins exigeants.

Critères d'acceptation :
1.  Étant donné que je suis sur la liste des sentiers,
    Quand je combine plusieurs filtres (par exemple « Difficile » + secteur « Ouest » + durée « 4 h et plus »),
    Alors la liste ne garde que les sentiers qui respectent tous les filtres choisis et indique le nombre de résultats (par exemple « 4 sentiers »).
2.  Étant donné que des sentiers sont affichés suite à l'application de mes filtres,
    Quand j'active le tri par exemple, par Dénivelé positif (D+)
    Alors les sentiers s'ordonnent par défaut du plus faible dénivelé au plus élevé (tri croissant) afin de me permettre d'identifier immédiatement les parcours les moins exigeants. Je peux inverser l'ordre (du plus élevé au plus faible) en cliquant à nouveau sur l'option de tri.
3.  Étant donné que les filtres choisis ne correspondent à aucun sentier,  
    Quand la liste se met à jour,
    Alors le message « Aucun sentier ne correspond à vos critères » s'affiche avec un bouton "Réinitialiser les filtres". Ce bouton rétablit la liste complète en un seul geste.

US3 - B3 : Rechercher un sentier par nom

En tant que moniteur de randonnée,
Je veux retrouver un sentier en tapant tout ou partie de son nom,
Afin de répondre vite à un adhérent ou de préparer une sortie, même en déplacement sur mon téléphone.

Critères d'acceptation :
1.  Étant donné que je suis sur la liste des sentiers,
    Quand je tape au moins 2 caractères dans la barre de recherche,
    Alors la liste se réduit au fur et à mesure de la saisie aux sentiers dont le nom contient ce texte, sans que j'aie besoin de valider.
2.  Étant donné que je tape vite, sans accents ni majuscules,
    Quand je saisis « piton des neiges » ou « crete »,
    Alors la recherche trouve « Piton-des-Neiges » ou « Crêtes ». L'absence de majuscules, d'accents et de tirets ne bloquent pas la correspondance.
3.  Étant donné que plusieurs sentiers correspondent à ma saisie,
    Quand les résultats s'affichent,
    Alors les sentiers dont le nom commence par le terme saisi apparaissent en premier, avant ceux qui le contiennent seulement plus loin dans le nom, ou dans sa fiche détaillée.

Lot C : Éloi 

* US1 - B4 : Voir la fiche détaillée : description, étapes, équipement, accès, galerie
    En tant que visiteur ou membre de l'association
    je veux pouvoir consulter la fiche détaillée d'une randonnée
    afin de savoir si le parcours me convient et ainsi de bien préparer ma sortie

    Etant donnée que la liste des randonnées est affichée,
    quand je clique sur "détails"
    alors la fiche détaillée de la randonée s'affiche avec sa description et ses étapes

    Etant donné que je suis sur la fiche d'une randonnée
    quand je parcours la fiche,
    alors je vois la description, les étapes, l'équipement et l'acccès

    Etant donné qu'une randonnée contient des photos
    Quand j'ouvre sa fiche détaillée
    alors les photos s'affichent dans une galerie

* US2 - B7 : Savoir si le sentier est ouvert, fermé ou déconseillé
     
    En tant que visiteur ou membre de l'association
    je veux pouvoir connaitre l'état du sentier
    afin de choisir une randonnée praticable et eviter un déplacement inutile ou dangeureux

    Etant donnée que l'état des sentiers est mis à jour régulièrement
    Quand j'ouvre la fiche détaillée
    alors je vois écrit en toutes lettres "ouvert", "fermé" ou "déconseillé" avec un code couleur explicite

    Etant donnée qu'un sentier est déclaré "fermé" ou "déconseillé"
    quand j'ouvre la fiche détaillée
    alors un message d'alerte avertit l'utilisateur

    Etant donnée qu'un état est enregistré pour un sentier
    quand j'ouvre sa fiche détaillée
    alors je vois la date de la dernière mise a jour de cet état.

* US3 - B5 : Voir le point de départ sur une carte
    En tant que visiteur ou membre de l'association
    je veux pouvoir voir le point de départ d'une randonnée sur une carte
    afin de savoir où me rendre

    Etant donné que je suis sur la fiche détaillée d'une randonnée
    quand j'arrive à la partie "point de départ"
    alors une carte s'affiche avec un repère placé sur le point de départ

    Etant donné que la carte est affichée
    quand je zoom ou me déplace sur la carte
    alors je peux voir les routes et les lieux autour du point de départ

    Etant donné que je suis sur la fiche détaillée d'une randonnée 
    quand la carte ne peux pas se charger
    alors un message m'en informe et les coordonées du point de départ restent affichées.

Lot D : Adrien :

Sorties et inscriptions: 

+  En tant que visiteur ou membre de l'association,
    Je veux pouvoir m'inscrire facilement à une sortie, soit en ligne, soit par téléphone,
    Afin de participer à une sortie correspondant à mes disponibilités et à mon niveau.
    
   Étant donné que je souhaite participer à une sortie,
   Quand j'accède au formulaire d'inscription,
   Alors je peux m'inscrire simplement et rapidement à tout moment, y compris en dehors des horaires de permanence de la secrétaire, sous réserve que les inscriptions soient ouvertes.

   Étant donné que j'ai peu d'aisance en informatique,
   Quand je suis sur la fiche de sortie,
   Alors les coordonnées de l'association sont affichée afin de pouvoir m'inscrire via appel téléphonique

   Étant donné mon niveau,
   Quand je souhaite m'inscrire à une sortie débutante,
   Alors j'aimerais que le niveau soit précisé dans le formulaire d'inscription.

  + En tant que visiteur ou membre de l'association,
   Je veux pouvoir m'inscrire sur une liste d'attente, lorsque la sortie est complète,
   Afin de pouvoir prétendre à une place en cas de désistement

   Étant donné qu'il n'y a plus de places pour une sortie (complet : 12)
   Quand je souhaite m'inscrire en ligne à cette sortie,
   Alors je me retrouve directement sur liste d'attente.
   
   Étant donné qu'un désistement est appris, et que je suis en tête de la liste d'attente,
   Quand je reçois une notification où je dois confirmer ou non ma participation à la sortie en respectant le délai imparti,
   Alors si je valide, je suis sur la liste principale.

  Favoris :

+  En tant que personne expérimentée,
   Je veux pouvoir enregistrer mes sentiers en favoris,
   Afin de pouvoir les retrouver quand j'aurai envie de les pratiquer une seconde fois.

   Étant donné que je suis pratiquant régulier,
   Quand j'ouvre mon application,
   Alors je voudrais que cela soit rapide pour retrouver une randonnée que j'ai déjà faite et non une perte de temps pour moi.

   Étant donné que je ne veuille pas utliser trop de batterie sur mon téléphone pendant une sortie,
   Quand je suis sur une randonnée enregistrée dans mes favoris, 
   Alors j'aimerais pouvoir consulter les tracés des sentiers que j'ai mis en favoris en hors connexion.


Contact : 

+ En tant que nouvel utlisateur,
  Je veux que l'adresse e-mail et le numéro de téléphone de "contact" soient bien visibles,
  Afin d'avoir un échange rapide avec les bénévoles de l'association.

  Étant donné que les contacts sont bien visibles,
  Quand je souhaite avoir une information,
  Alors je ne perds pas plusieurs minutes sur le site.

  Étant donné qu'il y a l'agenda et les actualités de l'association sur la première page,
  Quand je souhaite participer à un évènement spécial,
  Alors j'aurai l'information et je pourrai contacter un bénévole ou m'inscrire directement en ligne.
   
   
  

# Backlog priorisé et estimé

## Personas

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

## User stories :

### US-A-01 :

| **Besoin fonctionnel** | site vitrine | 
| :------- | :---------- | 
| **En tant que** | personne qui n'est pas à l'aise avec le numérique,|
| **Je veux** | que l'en-tête soit accessible |
| **Afin de** | retrouver facilement mon cheminement si je m'égare sur le site |
| **critère d'acceptation 1** | Étant donné que je me trouve sur n'importe quelle page du site, quand je clique sur le logo de l'assocation placé sur l'en-tête alors je reviens vers la page d'accueil |
| **critère d'acceptation 2** | Étant donné que je scroll vers le bas de page, quand je navigue verticalement alors l'en-tête est toujours visible pour que je puisse revenir à l'accueil |
| **critère d'acceptation 3** | Étant donné qu'un bouton (menu hamburger) est placé dans l'en-tête, quand je clique sur ce bouton alors toutes les rubriques du site apparaissent dont l'agenda des sorties ou la recherche de sentiers. |
| **critère d'acceptation 4** | Étant donné que l'en-tête contient un bouton recherche (symbole loupe), quand je clique sur ce bouton alors je peux rechercher un sentier en tapant son nom |
| **Estimation** | 4 |
| **Priorité** | Could |
| **Maquette liée** | |
| **Assigné à** | |

### US-A-02 :

| **Besoin fonctionnel** | B11. Contacter l'association, adhérer | 
| :------- | :---------- | 
| **En tant que** | membre de l'association et personne qui n'est pas à l'aise avec l'outil numérique, |
| **Je veux** |  retrouver les coordonnées de l'association dans le pied de page |
| **Afin de** | les contacter depuis n'importe quelle page |
| **critère d'acceptation 1** | Étant donné que le pied de page indique les coordonnées de l'association (téléphone, mail), quand je fais défiler vers le bas d'une page, je retrouve le numéro de l'association |
| **critère d'acceptation 2** | Étant donné que je consulte le site sur smartphone, quand j'appuie sur le numéro de téléphone dans le pied de page, alors mon appareil me propose directement d'appeler l'association |
| **Estimation** | 3 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-A-03 :

| **Besoin fonctionnel** | site vitrine | 
| :------- | :---------- | 
| **En tant que** | membre de l'association et peu à l'aise avec le numérique, |
| **Je veux** | accéder aux mentions légales depuis le pied de page  |
| **Afin de** | consulter les informations officielles de l'association |
| **critère d'acceptation 1** | Étant donné que je souhaite vérifier la gestion de mes données personnelles, quand je clique sur le lien "mentions légales" sur le pied de page, alors le texte réglementaire recherché s'affiche |
| **critère d'acceptation 2** | Étant donné que je souhaite connaître qui est le responsable du site, quand je clique sur le lien "mentions légales", cette information m'est clairement affichée |
| **Estimation** | 4 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-A-04 :

| **Besoin fonctionnel** | site vitrine | 
| :------- | :---------- | 
| **En tant que** | membre de l'association peu à l'aise avec l'outil numérique souhaitant passer des actualités de l'association vers la recherche de sentiers, |
| **Je veux** | naviguer entre le site vitrine et l'application |
| **Afin de** | vivre une expérience simple et facile |
| **critère d'acceptation 1** | Étant donné que je me trouve sur le site vitrine, quand je clique sur le bouton d'accès aux sentiers alors l'application "sentiers" s'ouvre dans le même onglet avec la même charte graphique |
| **critère d'acceptation 2** | Étant donné que je me trouve sur l'application web, si je souhaite revenir au site vitrine, quand je clique sur le bouton d'accès au site vitrine, alors ce dernier s'ouvre dans le même onglet |
| **Estimation** | 4 |
| **Priorité** | Could |
| **Maquette liée** | |
| **Assigné à** | |

### US-B-05 :

| **Besoin fonctionnel** | B1. Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur | 
| :------- | :---------- | 
| **En tant que** | randonneuse débutante qui utilise surtout son smartphone, |
| **Je veux** | voir la liste des sentiers avec, pour chacun, l'affichage de la photo, la difficulté, la durée, le dénivelé et le secteur, |
| **Afin de** | découvrir de nouveaux sentiers adaptés à mon niveau sans avoir à ouvrir chaque fiche. |
| **critère d'acceptation 1** | Étant donné que j'ouvre la page "Sentiers" sur mon smartphone, quand la page a fini de charger, alors les 30 sentiers s'affichent sous la forme de cards. Chaque card montre directement la photo, le nom, la difficulté, la durée, le dénivelé et le secteur |
| **critère d'acceptation 2** | Étant donné que je consulte une card de sentier, quand je lis sa difficulté, alors celle-ci est précisée (Facile, Moyen ou Difficile) et pas seulement indiquée par couleur ou une icône. La photo a un texte alternatif qui reprend le nom du sentier si elle ne s'affiche pas après le chargement de la page. |
| **critère d'acceptation 3** | Étant donné qu'un sentier m'intéresse, quand je touche sa card (ou que je l'atteins avec la touche Tab puis que j'appuie sur Entrée), alors sa fiche détaillée s'ouvre. toute la card est cliquable, pas seulement le nom |
| **Estimation** | 7 |
| **Priorité** | Must |
| **Maquette liée** | |
| **Assigné à** | |

### US-B-06 :

| **Besoin fonctionnel** | B2. Filtrer par difficulté, durée, secteur, et trier | 
| :------- | :---------- | 
| **En tant que** | En tant que randonneur expérimenté arrivé récemment sur l'île |
| **Je veux** | filtrer les sentiers par difficulté, durée, secteur et dénivelé, |
| **Afin de** | construire un programme de sorties progressif en commençant par les sentiers les moins exigeants. |
| **critère d'acceptation 1** | Étant donné que je suis sur la liste des sentiers, quand je combine plusieurs filtres (par exemple « Difficile » + secteur « Ouest » + durée « 4 h et plus »), alors la liste ne garde que les sentiers qui respectent tous les filtres choisis et indique le nombre de résultats (par exemple « 4 sentiers ») |
| **critère d'acceptation 2** | Étant donné que des sentiers sont affichés suite à l'application de mes filtres, quand j'active le tri par exemple, par Dénivelé positif (D+) alors les sentiers s'ordonnent par défaut du plus faible dénivelé au plus élevé (tri croissant) afin de me permettre d'identifier immédiatement les parcours les moins exigeants. Je peux inverser l'ordre (du plus élevé au plus faible) en cliquant à nouveau sur l'option de tri. |
| **critère d'acceptation 3** | Étant donné que les filtres choisis ne correspondent à aucun sentier, quand la liste se met à jour, alors le message « Aucun sentier ne correspond à vos critères » s'affiche avec un bouton "Réinitialiser les filtres". Ce bouton rétablit la liste complète en un seul geste. |
| **Estimation** | 10 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-B-07 :

| **Besoin fonctionnel** | B3. Rechercher un sentier par nom | 
| :------- | :---------- | 
| **En tant que** | moniteur de randonnée, |
| **Je veux** | retrouver un sentier en tapant tout ou partie de son nom, |
| **Afin de** | répondre vite à un adhérent ou de préparer une sortie, même en déplacement sur mon téléphone. |
| **critère d'acceptation 1** | Étant donné que je suis sur la liste des sentiers, quand je tape au moins 2 caractères dans la barre de recherche, alors la liste se réduit au fur et à mesure de la saisie aux sentiers dont le nom contient ce texte, sans que j'aie besoin de valider. |
| **critère d'acceptation 2** | Étant donné que je tape vite, sans accents ni majuscules, quand je saisis « piton des neiges » ou « crete », alors la recherche trouve « Piton-des-Neiges » ou « Crêtes ». L'absence de majuscules, d'accents et de tirets ne bloquent pas la correspondance. |
| **critère d'acceptation 3** | Étant donné que plusieurs sentiers correspondent à ma saisie, quand les résultats s'affichent, alors les sentiers dont le nom commence par le terme saisi apparaissent en premier, avant ceux qui le contiennent seulement plus loin dans le nom, ou dans sa fiche détaillée. |
| **Estimation** | 11 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |



### US-C-08 : 

| **Besoin fonctionnel** | B7. Savoir si le sentier est ouvert, fermé ou déconseillé | 
| :------- | :---------- | 
| **En tant que** | visiteur ou membre de l'association |
| **Je veux** |  pouvoir connaître l'état du sentier|
| **Afin de** | choisir une randonnée praticable et éviter un déplacement inutile ou dangeureux |
| **critère d'acceptation 1** | Étant donnée que l'état des sentiers est mis à jour régulièrement, quand je visualise la liste des sentiers, alors je vois écrit en toutes lettres "ouvert", "fermé" ou "déconseillé" avec un code couleur explicite |
| **critère d'acceptation 2** | Étant donnée qu'un sentier est déclaré "fermé" ou "déconseillé" quand j'ouvre la fiche détaillée alors un message d'alerte avertit l'utilisateur |
| **critère d'acceptation 3** | Étant donnée qu'un état est enregistré pour un sentier quand j'ouvre sa fiche détaillée alors je vois la date de la dernière mise a jour de cet état. |
| **Estimation** | 4 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-A-09 :

| **Besoin fonctionnel** | site vitrine | 
| :------- | :---------- | 
| **En tant que** |membre de l'association habilitée à gérer le site, |
| **Je veux** | pouvoir publier des actualités, |
| **Afin de** | pouvoir informer nos adhérents. |
| **critère d'acceptation 1** | Étant donné que j'ai accès à l'outil de publication, quand l'association souhaite informer les adhérents d'une nouvel évènement, alors je rédige la publication et je la publie. |
| **critère d'acceptation 2** | Étant donné que j'ai accès à l'outil de publication, quand une information devient obsolète, plus à jour, alors je peux supprimer la publication |
| **Estimation** | 6 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-A-10 :

| **Besoin fonctionnel** | B10. Lire les actualités et l'agenda (site vitrine) |
| :------- | :---------- |
| **En tant que** | personne qui n'est pas à l'aise avec le numérique |
| **Je veux** | voir directement les informations sur les sorties sur la page d'accueil |
| **Afin de** | de pouvoir m'y inscrire |
| **critère d'acceptation 1** | Étant donné l'affichage de l'agenda et de l'actualité de l'association sur la page d'accueil, quand je clique sur une sortie, alors les informations sur la sortie apparaissent |
| **critère d'acceptation 2** | Étant donné que je consulte l'agenda des sorties sur un écran de smartphone, quand je zoom avec deux doigts sur l'écran, alors le texte s'agrandit et reste parfaitement lisible. |
| **Estimation** | 4 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-D-11 :

| **Besoin fonctionnel** | B9. S'inscrire à une sortie par un formulaire contrôlé | 
| :------- | :---------- | 
| **En tant que** | visiteur ou membre de l'association, |
| **Je veux** | pouvoir m'inscrire facilement à une sortie, soit en ligne, soit par téléphone, |
| **Afin de** | participer à une sortie correspondant à mes disponibilités et à mon niveau. |
| **critère d'acceptation 1** | Étant donné que je souhaite participer à une sortie, quand j'accède au formulaire d'inscription, alors je peux m'inscrire simplement et rapidement à tout moment, y compris en dehors des horaires de permanence de la secrétaire, sous réserve que les inscriptions soient ouvertes |
| **critère d'acceptation 2** | Étant donné que j'ai peu d'aisance en informatique, quand je suis sur la fiche de sortie, alors les coordonnées de l'association sont affichées afin de pouvoir m'inscrire via appel téléphonique |
| **critère d'acceptation 3** | Étant donné mon niveau, quand je souhaite m'inscrire à une sortie débutante, alors j'aimerais que le niveau soit précisé dans le formulaire d'inscription. |
| **Estimation** | 6 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-D-12 :

| **Besoin fonctionnel** | B9. S'inscrire à une sortie par un formulaire contrôlé | 
| :------- | :---------- | 
| **En tant que** | visiteur ou membre de l'association, |
| **Je veux** | pouvoir m'inscrire sur une liste d'attente, lorsque la sortie est complète, |
| **Afin de** | pouvoir prétendre à une place en cas de désistement |
| **critère d'acceptation 1** | Étant donné qu'il n'y a plus de places pour une sortie (complet : 12) quand je souhaite m'inscrire en ligne à cette sortie, alors je me retrouve directement sur liste d'attente. |
| **critère d'acceptation 2** | Étant donné qu'un désistement est su, et que je suis en tête de la liste d'attente, quand je reçois une notification où je dois confirmer ou non ma participation à la sortie en respectant le délai imparti, alors si je valide, je suis sur la liste principale. |
| **Estimation** | 6 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-D-13 :

| **Besoin fonctionnel** | B11. Contacter l'association, adhérer | 
| :------- | :---------- | 
| **En tant que** |  nouvel utilisateur, |
| **Je veux** | que l'adresse e-mail et le numéro de téléphone de "contact" soient bien visibles, |
| **Afin de** | avoir un échange rapide avec les bénévoles de l'association. |
| **critère d'acceptation 1** | Étant donné que les contacts sont bien visibles, quand je souhaite avoir une information, alors je ne perds pas plusieurs minutes sur le site. |
| **critère d'acceptation 2** | Étant donné qu'il y a l'agenda et les actualités de l'association sur la première page, quand je souhaite participer à un évènement spécial, alors j'aurai l'information et je pourrai contacter un bénévole ou m'inscrire directement en ligne. |
| **Estimation** | 2 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-D-14 :

| **Besoin fonctionnel** | B11. Contacter l'association, adhérer | 
| :------- | :---------- | 
| **En tant que** | visiteur, |
| **Je veux** | avoir accès à un formulaire d'adhésion, |
| **Afin de** | pouvoir adhérer à l'association. |
| **critère d'acceptation 1** | Étant donné que je suis sur la page d'accueil, quand je suis en accord avec la présentation de l'association, alors je souhaite y adhérer |
| **critère d'acceptation 2** | Étant donné que je souhaite y adhérer, quand je clique sur le bouton "Adhésion", alors un formulaire s'affiche et j'y renseigne mes données. |
| **Estimation** | 8 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-C-15 :  

| **Besoin fonctionnel** | B4. Voir la fiche détaillée | 
| :------- | :---------- | 
| **En tant que** | visiteur ou membre de l'association |
| **Je veux** | pouvoir consulter la fiche détaillée d'une randonnée |
| **Afin de** | savoir si le parcours me convient et ainsi de bien préparer ma sortie |
| **critère d'acceptation 1** | Étant donnée que la liste des randonnées est affichée, quand je clique sur "détails" alors la fiche détaillée de la randonée s'affiche avec sa description et ses étapes |
| **critère d'acceptation 2** | Étant donné que je suis sur la fiche d'une randonnée quand je parcours la fiche, alors je vois la description, les étapes, l'équipement et l'acccès |
| **critère d'acceptation 3** | Étant donné qu'une randonnée contient des photos Quand j'ouvre sa fiche détaillée alors les photos s'affichent dans une galerie |
| **Estimation** | 6 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-C-16 : 

| **Besoin fonctionnel** | B5. Voir le point de départ sur la carte | 
| :------- | :---------- | 
| **En tant que** | visiteur ou membre de l'association |
| **Je veux** | pouvoir voir le point de départ d'une randonnée sur une carte |
| **Afin de** | savoir où me rendre |
| **critère d'acceptation 1** | Étant donné que je suis sur la fiche détaillée d'une randonnée quand j'arrive à la partie "point de départ" alors une carte s'affiche avec un repère placé sur le point de départ |
| **critère d'acceptation 2** | Étant donné que la carte est affichée quand je zoom ou me déplace sur la carte alors je peux voir les routes et les lieux autour du point de départ |
| **critère d'acceptation 3** | Étant donné que je suis sur la fiche détaillée d'une randonnée quand la carte ne peux pas se charger alors un message m'en informe et les coordonées du point de départ restent affichées. |
| **Estimation** | 7 |
| **Priorité** | Could |
| **Maquette liée** | |
| **Assigné à** | |

### US-C-17 :

| **Besoin fonctionnel** | B6. Voir la météo du jour au point de départ | 
| :------- | :---------- | 
| **En tant que** | visiteur ou membre de l'association |
| **Je veux** | pouvoir voir la météo du jour au point de départ de la randonnée |
| **Afin de** | savoir quel temps il fait et de bien préparer ma sortie |
| **critère d'acceptation 1** | Étant donné que je suis sur la fiche détaillée d'une randonnée, quand la page a fini de charger, alors la météo du jour au point de départ s'affiche avec la température et le type de temps |
| **critère d'acceptation 2** | Étant donné que les données météo sont en cours de chargement, quand j'ouvre la fiche détaillée, alors un message d'attente s'affiche à la place de la météo, sans bloquer le reste de la fiche |
| **critère d'acceptation 3** | Étant donné que le service météo ne répond pas, quand j'ouvre la fiche détaillée, alors un message m'en informe et le reste de la fiche reste entièrement utilisable |
| **Estimation** | |
| **Priorité** | Could |
| **Maquette liée** | |
| **Assigné à** | |

### US-C-18 :

| **Besoin fonctionnel** | B8. Enregistrer ses sentiers favoris sur son appareil | 
| :------- | :---------- | 
| **En tant que** | personne expérimentée, |
| **Je veux** | pouvoir enregistrer mes sentiers en favoris, |
| **Afin de** | pouvoir les retrouver quand j'aurai envie de les pratiquer une seconde fois. |
| **critère d'acceptation 1** | Étant donné que je suis pratiquant régulier, quand j'ouvre mon application, alors je voudrais que cela soit rapide pour retrouver une randonnée que j'ai déjà faite et non une perte de temps pour moi. |
| **critère d'acceptation 2** | Étant donné que je ne veuille pas utliser trop de batterie sur mon téléphone pendant une sortie, quand je suis sur une randonnée enregistrée dans mes favoris, alors j'aimerais pouvoir consulter les tracés des sentiers que j'ai mis en favoris en hors connexion. |
| **Estimation** | 4 |
| **Priorité** | Could |
| **Maquette liée** | |
| **Assigné à** | |

### US-C-19 :

| **Besoin fonctionnel** | B12. Consulter une fiche déja ouverte hors connexion | 
| :------- | :---------- | 
| **En tant que** | visiteur ou membre de l'association |
| **Je veux** |  pouvoir consulter une fiche de randonnée que j'ai déja ouverte, même sans connexion |
| **Afin de** | retrouver les informations du sentiers sur le terrain, là où le réseau est faible ou absent |
| **critère d'acceptation 1** | Étant donné que j'ai déja ouvert la fiche détaillée d'une randonnée avec une connexion, quand je perds ma connexion puis que je rouvre cette fiche, alors la fiche s'affiche avec les informations principales ( description, étapes, équipement, accès, état du sentier) |
| **critère d'acceptation 2** | Étant donnée que je suis hors connexion, quand j'ouvre une fiche que je n'ai jammais ouverte auparavent,  alors un message clair m'informe que cette fiche n'est pas disponible hors connexion |
| **critère d'acceptation 3** | Étant donné que je consulte une fiche hors connexion, quand la fiche s'affiche, alors un message m'indique que je suis hors connexion, et la date de dernière mise a jour de l'état su sentier reste visible |
| **Estimation** | 4 |
| **Priorité** | Could |
| **Maquette liée** | |
| **Assigné à** | |

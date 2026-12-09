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

### US-B-01 :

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

### US-B-02 :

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

### US-B-03 :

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



### US-C-04 : 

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

### US-A-05 :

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

### US-A-06 :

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

### US-D-07 :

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

### US-D-08 :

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

### US-D-09 :

| **Besoin fonctionnel** | B11. Contacter l'association, adhérer | 
| :------- | :---------- | 
| **En tant que** |  nouvel utlisateur, |
| **Je veux** | que l'adresse e-mail et le numéro de téléphone de "contact" soient bien visibles, |
| **Afin de** | avoir un échange rapide avec les bénévoles de l'association. |
| **critère d'acceptation 1** | Étant donné que les contacts sont bien visibles, quand je souhaite avoir une information, alors je ne perds pas plusieurs minutes sur le site. |
| **critère d'acceptation 2** | Étant donné qu'il y a l'agenda et les actualités de l'association sur la première page, quand je souhaite participer à un évènement spécial, alors j'aurai l'information et je pourrai contacter un bénévole ou m'inscrire directement en ligne. |
| **Estimation** | 2 |
| **Priorité** | Should |
| **Maquette liée** | |
| **Assigné à** | |

### US-D-10 :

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

### US-
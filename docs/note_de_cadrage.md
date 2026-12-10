1. Contexte et commanditaire

L'association "Sentiers" représentée par Mme Josiane, souhaite réaliser une refonte de son site web.
Elle a déjà un site qui ne correspond plus à ses attentes : elle est confrontée à quelques problèmes. Le site actuel date d'une décennie, n'est pas responsive et sans mises à jour. La documentation n'est pas centralisée ; et elle souhaiterait que les informations pour chaque randonnée soient renseignées sur le site pour éviter que les mêmes questions ne reviennent aux bénévoles. Enfin, permettre aux visiteurs du site, de pouvoir consulter et s'inscrire facilement aux différentes sorties, randonnées organisées.

2. Objectifs du projet (3 au plus, mesurables)
    - Créer un site responsive, affichage adaptée sur PC, tablette et mobile.
    - Numérisation des fiches papier, centralisation des informations dans une application unique.
    - Pouvoir offrir la possibilité aux utilisateurs de s'inscrire aux sorties directement via le site, en fonction de leur niveau.

3. Utilisateurs cibles (2 ou 3 personas : qui, besoin, frein)
    Persona 1 :
    - Sylvie, 63 ans, retraitée et passionnée de randonnées. Elle apprécierait s'inscrire sur des sorties de l'association. Elle utilise son smartphone mais a très peu d'aisance avec le numérique.

    Persona 2 :
    - Christian, 36 ans, militaire, est un randonneur aguéri. Il désire une application ergonomique et commplète. Pour le moment, il ne trouve pas d'applications précises.

    Persona 3 :
    - Guy, 43 ans, moniteur de randonnée et membre actif de l'association Sentiers, a de l'expérience en randonnée. Il veut pouvoir passer moins de temps au téléphone pour vaquer à ses réelles fonctions.

4. Périmètre : ce qui est inclus / ce qui est exclu
Ce qui est inclus :  
* Charte graphique  
    - Redaction d'une charte graphique  
* Site vitrine  
    - Présentation de l'association.  
    - Publication des actualités.  
    - Agenda des sorties.  
    - Mentions Légales  
    - Information de contact  
* Application web  
    - Catalogue des sentiers avec fiches détaillées  
    - Recherche des sentiers par nom  
    - Filtre par difficulté, durée et secteur, dénivelé  
    - Tri des sentiers  
    - Fiches détaillées des randonnées
    - Galerie photo
    - Localisation du point de départ sur une carte
    - Consultation de la météo au point de départ
    - Affichage de l'état des sentiers
    - Enregistrement des randonnées favorisgraphique  
    - Redaction d'une charte graphique  
* Site vitrine  
    - Présentation de l'association.  
    - Publication des actualités.  
    - Agenda des sorties.  
    - Mentions Légales  
    - Information de contact  
* Application web  
    - Catalogue des sentiers avec fiches détaillées  
    - Recherche des sentiers par nom  
    - Filtre par difficulté, durée et secteur, dénivelé  
    - Tri des sentiers  
    - Fiches détaillées des randonnées
    - Galerie photo
    - Localisation du point de départ sur une carte
    - Consultation de la météo au point de départ
    - Affichage de l'état des sentiers
    - Enregistrement des randonnées favoris
    - Formulaire d'inscription aux sorties
    - Consultation hors connexion des fiches précédement ouvertes

Ce qui est exclu :
- Création de comptes utilisateurs
- Paiement en ligne
- Guidage GPS en temps réel

5. Contraintes : délais, technique, accessibilité, RGPD, éco-conception
    - Application et site vitrine conçus en mobile-first
    - Niveau AA au RGAA
    - Page légère, inferieur à 1Mo par page
    - Images optimisées
    - Conformité RGPD, consentement, finalité, durée de conservation, mentions legales.
    - Sécurité, Validation des saisies, absence d'injection de code dans les pages, dépendences à jours.
    - Première version en ligne mi-janvier, application complète mars 2027
    
6. Risques et parades
    - Besoins du client mal compris ; Organiser des points réguliers avec Mme Josiane, valider les maquettes et faire des démonstrations à chaque sprint.
    - Problème avec les API externes (météo, cartographie) ; Prévoir une gestion des erreurs, un affichage alternatif et éviter de rendre l'application dépendante de ces services.
    - Perte de données ou erreur de manipulation ; Mettre en place des sauvegardes régulières et tester leur restauration.

7. Organisation de l'équipe et planning des jalons  
    Organisation :  

    Membres : Gersende ARMAND, Adrien RENAUD, Nicolas LEBRETON, Éloi NAZE.  

    Lots :   
* A : Nicolas LEBRETON  
* B : Gersende ARMAND  
* C : Éloi NAZE  
* D : Adrien RENAUD    

Rôles :  

| Sprint | Scrum Master | Référent Qualité | Référent Livraison |    |
|:------:|:------------:|:----------------:|:------------------:|:--:|  
| 0 | Gersende ARMAND | Adrien RENAUD | Nicolas LEBRETON | Éloi NAZE |
| 1 | Éloi NAZE | Gersende ARMAND | Adrien RENAUD | Nicolas LEBRETON |
| 2 | Nicolas LEBRETON | Éloi NAZE | Gersende ARMAND | Adrien RENAUD |
| 3 | Adrien RENAUD | Nicolas LEBRETON | Éloi NAZE | Gersende ARMAND | 
| 4 | Gersende ARMAND | Adrien RENAUD | Nicolas LEBRETON | Éloi NAZE | 
| 5 | Éloi NAZE | Gersende ARMAND | Adrien RENAUD | Nicolas LEBRETON |
| 6 | Nicolas LEBRETON | Éloi NAZE | Gersende ARMAND | Adrien RENAUD |
| 7 | Adrien RENAUD | Nicolas LEBRETON | Éloi NAZE | Gersende ARMAND |  

Rituels :  
    
| Rituel | Quand | Durée | Résultat attendu |
| --- | --- | --- | --- |
| Kick-off client | Début de projet | 1 h | Besoin compris, questions posées, compte rendu envoyé au client |
| Planification de sprint | Premier jour du sprint | 45 min à 1 h 30 | Tickets choisis, estimés et attribués |
| Daily | Chaque matin | 15 min debout | Tableau à jour, blocages identifiés |
| Revue de code | À chaque pull request | 10 à 20 min | Au moins une approbation d'un pair avant fusion |
| Point direction technique | Jeudi après-midi | 20 min par équipe | Décisions techniques documentées |
| Veille | Vendredi matin | 10 min par personne | Fiche de veille déposée |
| Démo client | Dernier jour du sprint | 15 min par équipe | Retours du client consignés dans des tickets |
| Rétrospective | Après la démo | 30 min | Une action d'amélioration définie et un responsable désigné |
| Compte rendu d'activité | Vendredi | 20 min | CRA individuel et dossier projet mis à jour |

Outils :  

| Besoin | Outil proposé | Remarque |
| --- | --- | --- |
| Code et revues | Git + GitHub ou GitLab | Un dépôt par équipe, issues et tableau de projet |
| Suivi des tickets | Tableau du dépôt (à faire, en cours, en revue, terminé) | Un ticket = une personne |
| Maquettes | Figma | Fichier d'équipe partagé avec le « client » |
| Échanges | Messagerie de l'établissement (Teams, Discord…) | Un canal par équipe, un canal « client » |
| Éditeur | VS Code + extensions communes | Liste dans la fiche d'installation |
| Environnement | Docker à partir du sprint 8 | Même environnement pour toute l'équipe |
| Documentation | Markdown dans le dépôt (`/docs`) | README, décisions, procédures |

Planning :

| Date | Jalon | Sprint | Livrables de l’équipe |
| --- | --- | --- | --- |
| 01/12 | J1 Cadrage | 0 | Note de cadrage, personas, backlog estimé, planning, dépôt et suivi |
| 10/12 | J2 Revue de design | 1 | Wireframes, charte graphique, maquettes, prototype, note de conformité |
| 22/12 | Point d’avancement | 2 | Structure HTML de toutes les pages, feuille de style commune |
| 07/01 | J3 Site statique v0.1 | 2 | Site adaptatif conforme aux maquettes, sur hébergement de test |
| 19/01 | J4 Mise en ligne | 3 | Site WordPress en ligne, mentions légales, sauvegarde, guide client |
| 02/02 | J5 v0.2 interactive | 4 | Liste, filtres, recherche, tri, menu mobile, formulaire, favoris |
| 09/02 | J6 v0.3 Données | 5 | Données chargées à distance, météo, carte, gestion des erreurs |
| 17/02 | J7 v0.4 Application | 6 | Application monopage : composants, routage, état, appels d’API |
| 01/03 | J8 Recette v1.0 | 7 | Tests, audits, cahier de recette, documentation, soutenance |  

8. Estimation de charge (en jours) par lot

Voici le tableau restructuré en Markdown, avec une répartition par lot, le total des points du backlog et les quatre niveaux de priorité MoSCoW.

| Lot | Total des points backlog | Must | Should | Could | Won't |
| --- | --- | --- | --- | --- | --- |
| Lot A | 25 | 0 | 4 | 2 | 0 |
| Lot B | 28 | 1 | 2 | 0 | 0 |
| Lot C | 27 | 0 |2 | 3 | 0 |
| Lot D | 18 | 0 | 3 | 1 | 0 |
| **Total** | 98 | 1 | 11 | 6 | 0 |

*Introduction a React*

React est un framework qui permet de construire des blocks pour creer plus rapidement des applications fullstack

*NB:* 
La difference entre un framework et une Librairie reside principalement dans le controle, avec une librairie vous gardez le controle.
Une librairie n'impose pas d'architecture en comparaison a un Framework (comme MVC)
Une librairie est utilise specifiquement pour certaines demandes la ou un framework est plutot un cadre complet pour une application entiere
Tout ceci pose des conditions assez enorme, remplacer un framework demande de reecrire tout un code alors qu'une librairie a contrario se change assez simplement.

*Les points important lorsque l'on construit une application :*
- User Interface // Comment l'utilisateur va utiliser l'application et interagir avec
- Routing // Comment l'utilisateur navigue dans les differentes parties de l'application
- Data Fetching // Ou la data est elle stocke et comment y acceder
- Rendering // Ou est quand rendre quelque chose de dynamique ou a l'inverse, quelque chose de statique
- Integrations // Quels 3rd party services utilise on, CMS (Content Management System), Auth, Paiements etc...
- Performance // Comment optimiser l'application pour qu'elle soit plus legere a utiliser
- Scalability // Comment l'application s'adapte a mon equipe, a la data et au traffic
- Developer Experience // Simplicite pour l'equipe de la developper et l'entretenir (Regarder REST).

Pour chaque partie il faut decider de si je construis la solution moi meme ou si j'utilise des outils deja existant.

La ou React est une librairie design pour l'interface Utilisateur, Next.JS est un framework.
Next.JS contient donc les outils et la configuration requise pour React et apporte de nouvelle structure/feature et optimisation pour nos applications.

Le DOM est un object representant les elements HTML, il agit comme un pont entre le code et l'interface utilisateuret a forme une structure ressemblant a un arbre avec des relations parents->enfants

On peut utiliser des DOM methods et du Javascript pour ecouter des events utilisateur et manipuler le DOM en selectionnant, ajoutant et en mettant a jour/supprimant certains elements specifiques de l'interface utilisateur, la manipulation du DOM permet de target des elements ainsi que de changer le style et le contenu.



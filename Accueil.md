Bienvenue sur notre wiki !
Ici tu vas retrouver tous les renseignements de notre projet de développement mobile ainsi que quelques informations pour nous connaître.

## 1) Nous connaître
Le projet se nomme Défi entre Amis! Simple mais efficace. L'idée nous est venue suite à un week-end de désintégration auquel nous avons participé avec notre école et durant lequel nous pouvions réaliser plusieurs défis. Pour les personnes intéressés par la réalisation de ces défis à la con, le Bureau Des Élèves avait mis en place un Google Sheets pour lister les défis et permettre aux étudiants de rentrer leurs exploits. Nous avons donc penser à pousser l'idée encore plus loin en créant une application de défi pour permettre à tout le monde de s'amuser toute l'année et pourquoi pas défier des gens du monde entier.

Notre slogan: 
"Du fun et du challenge".

L'équipe de Dev:
- Timothé Kiffer
- Alexandre Pommarat

Timothé Kiffer est un jeune développeur de 23 ans. Il découvre le développement web en 2021 à l'école 3iL. Par la suite il réalise un stage en entreprise où il y découvre les framework web (avec Laravel). L'année suivante il commence son parcours en alternance où il fait ses premiers pas avec le Framework Symfony. Il se forme d'abord en autonomie grâce à Google et Youtube principalement puis intègre une équipe de 4 devs où il y découvre les joies du travail collaboratif avec GitLab. Sa motivation à développer cette application pour le cours de programmation mobile : créer et transformer ses idées en quelque chose de concret.

Alexandre Pommarat est un dev web orienté dans son entreprise dans le domaine de l'intégration et des API. Par le passé, il a déjà codé plusieurs fois en mobile, faisant une application de contact en Java et une application de reconnaissance d'images en Flutter dans des projets d'école. Sa partie de prédilection concerne plutôt le Back End en général.

## 2) Informations générales
### a) Le concept

Le nom : Challenge It!

Le concept général est une application permettant de se challenger via des défis à réaliser entre amis ou communauté. S'amuser, se comparer, se motiver toute l'année au travers de défis avec tes amis ou des personnes du monde entier.

Les fonctionnalités principales de l'application sont les suivantes : 
- Possibilité de création de groupes privés et publics.
- Au sein d'un groupe, le créateur est administrateur (il peut donner le titre admin à d'autre personnes du groupe).
- Les groupes peuvent être joignable sur invitation ou par code (privés ou publics) ou disponible dans une liste de groupe dans l'application (uniquement publics).
- L'administrateur peut ajouter ou supprimer des personnes du groupe.
- L'administrateur du groupe peut créer des défis ou bien choisir des défis parmi une liste proposée par l'application.
- Les personnes au sein du groupe peuvent participer à un défi, ils doivent ensuite mettre une photo ou une vidéo de "preuve".
- Un administrateur analyse la preuve et peut valider ou rejeter le défi du participant.
- Chaque défi possède un nombre de point correspondant à sa difficulté.
- Les points sont attribués à chaque personne qui réalise le défi et dont la preuve a été validée.
- Un podium affiche les meilleurs participants du groupe dans un classement.
- Le système de géolocalisation du téléphone peut également être utilisé comme preuve.


### b) Les utilisateurs cibles

Les deux principales catégories de personnes que nous ciblons avec notre application sont : 
1. les jeunes en recherche de challenge entre amis ou dans une plus large communauté
2. les personnes voulant se motiver ensemble pour accomplir leurs objectifs

Pour représenter les utilisateurs types nous avons construit deux persona : 
![Persona Marc](https://github.com/timothekiffer/projetmobile/blob/main/Images/marc.png)
***
![Persona David](https://github.com/timothekiffer/projetmobile/blob/main/Images/david.png)

### c) Les applications dérivées
1. Action ou Vérité

Action ou Vérité est un jeu de société informel dans lequel les participants choisissent entre répondre à une question ou accomplir un gage, l'intérêt du jeu résidant dans le caractère tout aussi embarrassant de l'un ou l'autre des choix.
* Points Forts 👍 : Jeu connu des soirées entre amis. Disponible sur web et mobile.
* Points Faibles 👎 : L'aspect Vérité qui ne peut se dissocier du jeu sans changer complètement le concept. Principalement des défis embarrassants. 

2. Application Forme

Application iOS pour atteindre des objectifs sportifs, suivre sa progression, afficher des exercices terminés et partager son activité avec d’autres personnes pour les défier.
* Points Forts 👍 : Disponible nativement sur Iphone et Apple Watch.
* Points Faibles 👎 : Uniquement des défis sportifs.

3. Clapp

Application pour lancer des paris entre amis. Celui qui gagne le pari récupère de la monnaie virtuelle lui permettant d'obtenir des cadeaux.
* Points Forts 👍 : L'aspect monnaie dans le jeu.
* Points Faibles 👎 : Disponible uniquement sur Google Play Store. Peu connue. Publicité dans le jeu.

### d) Notre valeur ajoutée
Notre application répond aux besoins des utilisateurs voulant se défier aux autres, se motiver, et garder une trace de leur performance, le tout en s'amusant. L'objectif est également de rassembler des gens dans des défis communs en offrant la possibilité aux utilisateurs de rejoindre des groupes publics qui vont toucher le monde entier.
Par rapport à nos concurrent, les défis peuvent être crées par tout le monde. De plus, chacun est libre ou non de les réaliser.
Notre application ne se limite pas à un domaine comme le sport ou les soirées par exemple, se différenciant de nos concurrents et permettant d'attirer davantage de type d'utilisateurs différents. Notre application ne propose pas de notion d'argent ou de monnaie virtuelle contrairement à Clapp, chose pouvant amener à des excès.

## 3) Informations techniques
### a) Le User Flow
Voici notre flux utilisateur représentant les différents chemins possibles de l'application avec les différents cas d'erreur que pourrait rencontrer l'utilisateur.

![user flow](https://github.com/timothekiffer/projetmobile/blob/main/Images/user_flow.png)

### b) Le "Happy Path"
Voici le chemin idéal (en rouge sur le diagramme) pour un utilisateur ayant déjà un compte dans l'application. Cela pourrait être un étudiant utilisant fréquemment l'application pour ajouter ses défis réalisés dans la semaine.

![happy path](https://github.com/timothekiffer/projetmobile/blob/main/Images/happy_path.png)

### c) Les croquis
Voici nos croquis réalisés à main levée. Ils représentent les premiers jets de notre application.
Les premiers croquis représentent le menu principal : 

![croquis123](https://github.com/timothekiffer/projetmobile/blob/main/Images/croquis123.jpg)
![croquis 45](https://github.com/timothekiffer/projetmobile/blob/main/Images/croquis45.jpg)

Les croquis suivants représentent la fonctionnalité permettant de valider ou rejeter le défi d'un participant : 

![croquis 6 7 8](https://github.com/timothekiffer/projetmobile/blob/main/Images/croquis678.jpg)
![croquis 9 10](https://github.com/timothekiffer/projetmobile/blob/main/Images/croquis910.jpg)

### d) Un exemple de Wireframe
Voici le lien vers notre wireframe cliquable : [wireframe](https://www.figma.com/proto/LxHGK0fChUX4NmKMl2ohsw/D%C3%A9fis?type=design&node-id=4-2&t=Kja3aus6dzBl9ASZ-1&scaling=scale-down&page-id=0%3A1&starting-point-node-id=4%3A2&mode=design)

Le wireframe n'est pas le design définitif de notre application, il évolue au fur et à mesure du temps.

## 4) Journal de conception (prototype alpha)
### Évolution du concept de l'application et fonctionnalités
Le concept global de l'application n'a pas changé. En effet, dans cette version alpha, nous avons développé les interfaces que nous avions définies au début dans notre wireframe. Bien que toutes les fonctionnalités ne soient pas encore toutes développées, nous suivons à la lettre ce que nous avions imaginé au départ. Les fonctionnalités de connexion et d'inscription sont utilisables, conformément à ce qui a été défini, à l'exception de la gestion des cas d'erreurs qui est actuellement manquante. Les fonctionnalités permettant de consulter un groupe, un défi, le classement, de créer un groupe et de créer un défi sont opérationnelles. En ce qui concerne l'attribution des points pour un défi nous avons imaginé deux possibilités : le créateur du défi fixe le nombre de point lui-même (ce que nous avons mis en place conformément au départ) ou bien chacun des membres du groupe vote pour un nombre de points et la moyenne constituera le nombre réel de point du défi (uniquement applicable dans les groupes privés). Nous avions aussi prévu dans un coin de notre tête la possibilité d'utiliser différents type de connexion (google, facebook...) mais nous avons laissé tomber cette idée par manque de temps pour la mettre en place.

Les fonctionnalités manquantes : 
- rejoindre un groupe
- soumettre une preuve pour concourir au défi
- mettre à jour le classement

en tant qu'admin : 
- valider/rejeter un défi
- ajouter/supprimer un utilisateur
- partager le rôle admin à quelqu'un
- choisir des défis parmi une liste

Le système de connexion et d'inscription fonctionne à l'aide des activités et de Firebase. Au démarrage de l'application, l'activité principale déclare un Intent qui va lancer l'activité de connexion. Une fois connecté, l'activité principale se charge de naviguer sur toutes les pages de l'application. Les interfaces composable sont regroupées dans le répertoire "component". Le composant MainNav permet de naviguer entre les différent composants grâce au NavHost et au NavController. Le fichier Screen.kt contient toutes les routes de l'application. Les ressources visuelles telles que les images sont stockées dans le répertoire "drawable" des ressources. Enfin, le répertoire "dataclass" contient les classes représentant nos collections dans Firebase. Nous avons utilisé la base de données Firestore pour stocker nos données.

### Informations importantes pour l'installation et les tests
Le code du prototype de l'application se trouve sur la branche [WikiProto](https://github.com/timothekiffer/projetmobile/tree/WikiProto).
Il faut télécharger le code ou bien faire un git clone, ensuite il est important de changer le fichier "local.properties" par votre chemin contenant le SDK.
Lors des tests vous pourrez vous connecter ou vous inscrire. Pour l'inscription la gestion des cas d'erreur n'est pas fonctionnelle il faudra simplement de pas laisser de champ vide et renseigner un âge > 18 ans. Une fois inscrit vous êtes automatiquement redirigé vers la page d'accueil qui vous affichera la liste de tous les groupes de notre base de données. Pour l'instant les groupes ne sont pas liés aux utilisateurs. Vous pouvez ensuite consulter la liste des défis, vous verrez également la liste complète de notre base de données. Vous ne pourrez pas encore rejoindre un groupe mais vous pourrez ajouter un groupe privé ou public. Vous ne pourrez pas encore participer à un défi mais vous pourrez en créer un. Enfin, vous pourrez consulter le classement qui affiche pour l'instant une liste fictive d'utilisateur.

## 5) Journal de conception final
Le code final de l'application se trouve sur la branche main

Fonctionnalités principales et utilisables :
* Inscription et Connexion
* Consulter ses groupes et leurs défis associés
* Possibilité de rejoindre un groupe : privé ou public
* Possibilité de créer un groupe
* Le créateur est admin et il peut :
1. supprimer des personnes du groupe
2. créer un défi
3. valider ou rejeter un défi
* Un groupe peut être :
1. privé (joignable sur invitation par code)
2. public et trouvable dans la liste des groupes publiques de l’appli
* Les personnes au sein du groupe peuvent participer à un défi
* Chaque défi possède un nombre de point correspondant à sa difficulté.
* Les points sont attribués à chaque personne qui réalise le défi.
* Un classement est disponible affichant les meilleurs participants du groupe.

Fonctionnalités manquantes par manque de temps : 
* Mise à jour du classement
* Possibilité de choisir des défis parmi une liste proposée par l'application
* Participer à un défi en soumettant une photo ou une vidéo
* Partager le rôle admin à un autre utilisateur

Architecture : 
![architecture](https://github.com/timothekiffer/projetmobile/blob/main/Images/architecture.jpg)


# C'est quoi l'API Twitch ?

Une API (**A**pplication **P**rogramming **I**nterface) pour interagir avec Twitch via du code plutôt que par l'interface Web ou les applications Twitch traditionnelles. 

Utile pour :

* automatiser des tâches (utiliser certaines fonctionnalités accessibles normalement via l'interface Web)
* intégrer Twitch dans des logiciels ou des applications web
* récupérer des informations sur l'écosystème Twitch (des informations sur les streamers, les follows, etc)

# Comment ça marche ?

Via des requêtes HTTP un peu costaudes car elles nécessitent un **access token** afin de s'authentifier et d'aboutir à un résultat. C'est comme une clé d'accès, qui vous permet de montrer patte blanche (et à Twitch de lutter contre les excès). 

# Je fais quoi ?

Pour obtenir cet **access token**, il faut créer une application ici : [https://dev.twitch.tv/console/apps/create](https://dev.twitch.tv/console/apps/create)

<img src="https://github.com/Aqueuse/snippets/blob/main/ressources/twitch_app1.png" width="50%" height="auto" alt="create application twitch page">

## Et mon access token dans tout ça ?

Une fois l'application créée en bonne et due forme, vous devriez arriver sur cette page. Cliquez en bas sur **nouveau secret** pour générer votre secret.

<img src="https://github.com/Aqueuse/snippets/blob/main/ressources/twitch_app2.png" width="50%" height="auto" alt="twitch app page">

Conservez ce secret en lieu sûr et ne le montrez à personne, c'est aussi sensible qu'un mot de passe.

Ce secret vous permettra de demander un access token, en renseignant les scopes, c'est à dire les autorisations dont vous avez besoin pour la requête ou les requêtes que vous voulez effectuer dans votre code.

## Demander (enfin) un access token

Il existe plusieurs méthodes d'autorisation selon les cas. Celle qui nous intéresse est l'**app access token**. En effet, nous ne voulons pas demander l'autorisation d'un utilisateur quand il utilise notre application, nous restons de machine à machine.

<sub>(si tel n'est pas votre cas, reportez vous à [cet article](https://dev.twitch.tv/docs/authentication#getting-tokens) pour trouver la méthode qu'il vous faut)</sub>

Voici la requête à effectuer : 

```
POST https://id.twitch.tv/oauth2/token
    ?client_id=<your client ID>
    &client_secret=<your client secret>
    &grant_type=client_credentials
    &scope=<space-separated list of scopes>
```

C'est à dire une requête de type **POST** dont l'url est ```https://id.twitch.tv/oauth2/token?client_id=<your client ID>&client_secret=<your client secret>&grant_type=client_credentials&scope="<space-separated list of scopes>"```

À la place des \<mots entre crochets\> il convient de mettre les renseignements nécessaires. 

Par exemple _client_id=\<your client ID\>_ deviendra _client_id=0123456_ si par un incroyable hasard votre client id est 0123456  😉

```scope="<space-separated list of scopes>"``` pourra devenir ```scope="analytics:read:games channel:manage:polls"``` si vous souhaitez par la suite récupérer le nom des jeux streamés par quelqu'un et créer des sondages via votre application.

## Tester rapidement avec Postman

Pour ne pas perdre de temps à écrire du code sans avoir la certitude que votre votre requête fonctionne, il existe notamment un logiciel dédié à l'écriture de requêtes qui peut vous faire gagner beaucoup de temps : **[Postman](https://www.postman.com/)**

Voilà ce que ma demande d'access token donne dans Postman et quel résultat cela me renvoie.

<img src="https://github.com/Aqueuse/snippets/blob/main/ressources/twitch_app3.png" width="50%" height="auto" alt="postman access token">

Notez comme j'ai habilement caché mon secret et mon access token avec un crayon rouge sous paint 😎

Note : un access token a une durée de vie comme vous pouvez le voir. Régulièrement, il vous faudra le rafraichir en refaisant cette requête. Sa durée de vie est affichée dans la réponse, il s'agit de _expires_in_. À vous de gérer ça dans votre code.

## Mais quels scopes demander ? Comment je sais ?

La [documentation](https://dev.twitch.tv/docs/authentication/#scopes) est votre amie. Il vous faudra parfois tenter d'en ajouter un de plus pour décoincer des engrenages mal huilés. Tenez bon, vous y êtes presque !

# La suite

Maintenant que vous avez trouvé comment récupérer les bons **access token**, l'API vous ouvre grand les bras. À vous de jouer maintenant, écrivez vos requêtes selon votre langage en vous référant à la [documentation de l'API](https://dev.twitch.tv/docs/api/reference) et codez, codez, codez !

Faites bon usage de cette API, n'abusez pas de sa générosité et pensez bien à garder vos **secrets** et **access token** privés, hors de votre code si possible, dans un fichier que vous saurez protéger ❤
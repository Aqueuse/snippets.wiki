# C'est quoi l'API Twitch ?

Une API (**A**pplication **P**rogramming **I**nterface) pour interagir avec Twitch via du code plutôt que par l'interface Web ou les applications Twitch traditionnelles. 

Utile pour :

* automatiser des tâches (utiliser certaines fonctionnalités accessibles normalement via l'interface Web)
* intégrer Twitch dans des logiciels ou des applications web
* récupérer des informations sur l'écosystème Twitch (des informations sur les streamers, les follows, etc)

# Comment ça marche ?

Via des requêtes HTTP un peu costaudes car elles nécessitent un _access token_ afin de s'authentifier et d'aboutir à un résultat. C'est comme une clé d'accès, qui vous permet de montrer patte blanche (et à Twitch de lutter contre les excès). 

Pour obtenir cet _access token_, il faut créer une application ici : [https://dev.twitch.tv/console/apps/create](https://dev.twitch.tv/console/apps/create)

<img src="https://github.com/Aqueuse/snippets/blob/main/ressources/twitch_app1.png" width="50%" height="auto" alt="create application twitch page">

## Et mon access token dans tout ça ?

Une fois l'application créée en bonne et due forme, vous devriez arriver sur cette page. Cliquez en bas sur **nouveau secret** pour générer votre secret.

Ce secret vous permettra de demander un access token, en renseignant les scopes, cet à dire les autorisations dont vous avez besoin. Conservez ce secret en lieu sûr et ne le montrer à personne, c'est aussi sensible qu'un mot de passe.

<img src="https://github.com/Aqueuse/snippets/blob/main/ressources/twitch_app2.png" width="50%" height="auto" alt="twitch app page">

## Demander un access token

Il existe plusieurs méthodes d'autorisation selon les cas. Celle qui nous intéresse est l'**app access token**. En effet, nous ne voulons pas demander l'autorisation d'un utilisateur quand il utilise notre application, nous restons de machine à machine.

<sub>(si tel n'est pas votre cas, reportez vous à [cet article](https://dev.twitch.tv/docs/authentication#getting-tokens) pour trouver la méthode qu'il vous faut)</sub>

## Tester rapidement avec Postman

Pour ne pas perdre de temps à écrire du code sans avoir la certitude que votre access token et votre requête fonctionne, il existe notamment un logiciel dédié à l'écriture de requête qui peut vous faire gagner beaucoup de temps : **[Postman](https://www.postman.com/)**


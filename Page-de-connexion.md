# User stories et critères d'acceptation de la page "Connexion"

## 1. En tant que nouvel utilisateur, je crée un compte pour accéder à la plateforme Learn@Home.

> ### Scénario 1:
> Etant donné que je suis sur la page de connexion, lorsque je clique sur le lien "créer un compte", alors je suis suis dirigé vers la page de création de compte.
> ### Scénario 2:
> Etant donné que je suis sur la page de création de compte, lorsque je rentre et que je valide mon email comme identifiant, alors une vérification m'informe si celui-ci existe ou non.
>> ### Scénario 3:
>> Etant donné que mon identifiant n'existe pas, je dois rentrer mon mot de passe, alors une vérification m'informe si celui-ci n'est pas conforme au format attendu.
>>> ### Scénario 4:
>>> Etant donné que mon mot de passe est conforme au format attendu, un message m'informe que mon compte sur Learn@Home est créé, alors je suis redirigé vers la page de connexion où je peux me connecter.
>>> ### Scénario 5:
>>> Etant donné que mon mot de passe n'est pas conforme au format attendu, un message m'informe que mon mot de passe n'est pas correct, alors je reste reste sur la page de création de compte pour rentrer un nouveau mot de passe valide.
>> ### Scénario 6:
>> Etant donné que mon identifiant existe déjà, un message m'informe que mon email est enregistré et je suis invité à me connecter ou à récupérer mon mot de passe, alors je suis redirigé vers la page de connexion.

## 2. En tant qu'utilisateur, je rentre mon email et mon mot de passe pour me connecter.

> ### Scénario 7:
> Etant donné que je suis un utilisateur enregistré, je rentre mon email et mon mot de passe et je clique sur le bouton "Se connecter", alors mes identifiants sont vérifiés pour s'assurer qu'ils sont correctement saisis.
>> ### Scénario 8:
>> Etant donné que mon email n'est pas valide, mon mot de passe est conservé et un message m'informe que dois rentrer un email valide , alors je reste sur la page de connexion dans le champs incorrect et je dois à nouveau rentrer mon email avant de cliquer sur le bouton "Se connecter".
>> ### Scénario 9:
>> Etant donné que mon mot de passe n'est pas valide, mon email est conservé et un message m'informe que je dois rentrer un mot de passe valide, alors je reste sur la page de connexion dans le champs incorrect et je dois à nouveau rentrer mon mot de passe avant de cliquer sur le bouton "Se connecter".
>> ### Scénario 10:
>> Etant donné que ni mon mot de passe, ni mon email ne sont valides, un message m'informe que je dois rentrer un email et un mot de passe valides, alors je reste sur la page de connexion dans le champs email et je dois à nouveau rentrer mon email et mon mot de passe avant de cliquer à nouveau sur le bouton "Se connecter".
>> ### Scénario 11:
>> Etant donné que mon email et mon mot de passe sont valides, je suis connecté à mon compte Learn@Homme, alors la page de mon tableau de bord s'affiche.

## 1. En tant qu'utilisateur, je clique sur le lien "Récupérer mon mot de passe pour récupérer mon mot de passe oublié

> ### Scénario 12:
> Etant donné que je suis un utilisateur ayant oublié mon mot de passe, je clique sur le lien "Récupérer mon mot de passe", alors 
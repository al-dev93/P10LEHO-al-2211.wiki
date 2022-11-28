# User stories et critères d'acceptation de la page "Connexion"

## 1. En tant que nouvel utilisateur, je crée un compte pour accéder à la plateforme Learn@Home.

    > ### Scénario 1: créer un compte
    > Etant donné que je suis sur la page de connexion, lorsque je clique sur le lien "créer un compte", alors je suis redirigé vers la page de création de compte.
    >> ### Scénario 2: validation de mon email
    >> Etant donné que je suis sur la page de création de compte, lorsque je rentre et que je valide mon email pour créer mon identifiant, alors une vérification m'informe si celui-ci existe ou non.
    >>> ### Scénario 3: mon email existe je ne peux pas créer un nouveau compte
    >>> Etant donné que mon email existe déjà lorsque je valide mon identifiant, alors je suis redirigé vers la page de connexion et un message m'informe que mon email est enregistré et m'invite à me connecter ou à récupérer mon mot de passe si je l'ai oublié.
    >>> ### Scénario 4: identifiant créé, je rentre mon mot de passe
    >>> Etant donné que mon email n'existe pas lorsque je valide mon identifiant, alors je suis invité à rentrer mon mot de passe conformément au format indiqué.
    >> ### Scénario 5: validation de mon mot de passe
    >> Etant donné que sur la page création de compte je suis invité à renseigner mon mot de passe lorsque je le rentre et que je le valide, alors une vérification m'informe si celui-ci est conforme au format attendu.
>>> ### Scénario 6: le mot de passe n'est pas au format demandé
>>> Etant donné que mon mot de passe n'est pas conforme au format attendu lorsque je le valide, alors je reste sur la page de création de compte et un message m'informe que mon mot de passe n'est pas correct pour une nouvelle saisie.  
>>> ### Scénario 7: création de mon compte Learn@Home
>>> Etant donné que mon mot de passe est conforme au format attendu lorsque je le valide, alors je suis redirigé vers la page de connexion et un message m'informe que mon compte sur Learn@Home est créé.

## 2. En tant qu'utilisateur, je rentre mon email et mon mot de passe pour me connecter.

> ### Scénario 8: se connecter
> Etant donné que je suis sur la page de connexion, lorsque je rentre mon email et mon mot de passe et que je clique sur le bouton "Se connecter", alors une vérification m'informe si mes données de connexion sont correctes.
>> ### Scénario 9: email est incorrect
>> Etant donné que mon email n'est pas valide lorsque je clique sur le bouton "Se connecter", alors je reste sur la page de connexion, mon mot de passe est conservé, et un message m'informe que dois rentrer un email valide avant de cliquer sur le bouton "Se connecter".
>> ### Scénario 10: mot de passe est incorrect
>> Etant donné que mon mot de passe n'est pas valide lorsque je clique sur le bouton "Se connecter", alors je reste sur la page de connexion, mon email est conservé, et un message m'informe que je dois rentrer un mot de passe valide avant de cliquer sur le bouton "Se connecter".
>> ### Scénario 11: email et mot de passe sont incorrects
>> Etant donné que ni mon mot de passe, ni mon email ne sont valides lorsque je clique sur le bouton "Se connecter", alors je reste sur la page de connexion et un message m'informe que je dois rentrer un email et un mot de passe valides avant de cliquer sur le bouton "Se connecter".
>> ### Scénario 12: connexion à mon compte Learn@Home
>> Etant donné que mon email et mon mot de passe sont valides lorsque je clique sur le bouton "Se connecter", alors je suis redirigé sur mon tableau de bord de mon compte Learn@Home.

## 3. En tant qu'utilisateur, je clique sur le lien "Mot de passe oublié" pour réinitialisé mon mot de passe oublié.

> ### Scénario 13:
> Etant donné que je suis sur la page de connexion, lorsque je clique sur "Mot de passe oublié", alors je suis redirigé vers la page la page "Réinitialisation du mot de passe".
> ### Scénario 14:
> Etant donné que je suis sur la page "Réinitialisation du mot de passe", lorsque je rentre et que je valide mon identifiant, alors une vérification m'informe si mon email existe ou non.
>> ### Scénario 15:
>> Etant donné que mon email n'existe pas lorsque je valide mon identifiant, alors je reste sur la page "Réinitialisation du mot de passe" et un message m'informe que je dois rentrer un email valide ou que je dois créer un compte Learn@Home.
>> ### Scénario 16:
>> Etant donné que mon email existe lorsque je valide mon identifiant, alors je reçois par email mon nouveau mot de passe.
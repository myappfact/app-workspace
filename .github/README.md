# Espace de travail My App Factory

Un environnement prêt à l'emploi pour développer une app de la plateforme My App Factory **dans le navigateur**, sans rien
installer sur votre poste : Node 22, Docker, la commande `mf`, Claude Code et son plugin « myappfactory ».

## Démarrer

1. Sur la plateforme (https://maf.m42.be), dans l'application « Développement d'App » : réserver votre préfixe d'éditeur et
   créer un jeton personnel.
2. **Code → Codespaces → Create codespace** (ou le bouton « Ouvrir dans Codespaces » de « Premiers pas »). GitHub propose
   le secret `MF_DEV_TOKEN` : y coller le jeton. Il reste dans vos secrets Codespaces, jamais dans un fichier.
3. Dans le terminal du Codespace :

   ```sh
   mf app new <préfixe>.<app> -o . --name "Nom affiché"
   npm install
   ```

4. Ouvrir le panneau Claude Code, se connecter avec votre compte Claude, approuver le serveur `myappfactory`, et décrire
   l'app voulue. Ou suivre le guide : `mf guide`.

## Déposer et essayer

```sh
npm run image
mf app pack . --image <préfixe>/<app>:0.1.0 -o app.mfapp.zip
mf dev push app.mfapp.zip      # dans votre bac à sable
mf dev watch                   # ensuite : code poussé à chaque enregistrement, sans image
mf dev ui                      # écran avec rechargement à chaud dans le portail (port 5190 à rendre public)
```

## Garder son travail

Un Codespace ouvert depuis ce modèle n'a pas encore de dépôt : **Publish to GitHub** (panneau « Source Control ») le range
dans un dépôt à vous. GitHub supprime un Codespace inactif au bout de 30 jours.

# Pratique anglais et turc

**En ligne : https://pratique-anglais-turc.balthlarmada.workers.dev**

Application web pour s'entraîner en **anglais** et en **turc** depuis le français, du niveau A1 au niveau C2 du Cadre européen (CECR).

## Fonctionnalités

- **Questionnaire d'accueil** : langue, niveau ressenti, routine quotidienne (3, 10, 15 ou 30 min), pseudo, puis test de placement adaptatif.
- **Paliers A1 → C2** : un niveau se débloque quand 70 % des mots du niveau précédent sont maîtrisés, ou en réussissant un test de passage (8/10).
- **8 exercices** : cartes à répétition espacée, QCM, écriture (clavier turc ç ğ ı İ ö ş ü), dictée audio, phrases à remettre dans l'ordre, prononciation, conversation IA, lexique.
- **356 mots et 68 phrases** répartis en 29 thèmes, calés sur la difficulté réelle du CECR (les accents comptent à partir du B2).
- Objectif du jour, série de jours, astuces de grammaire, bulle de profil, papillons en fin de série.

## Structure

```
public/index.html   l'application complète (HTML, CSS et JavaScript, sans dépendance)
wrangler.toml       configuration Cloudflare Workers (fichiers statiques)
```

## Lancer en local

Ouvrez `public/index.html` dans un navigateur, ou :

```
npx wrangler dev
```

## Déployer sur Cloudflare

```
npx wrangler login
npx wrangler deploy
```

## À savoir hors de Claude

L'application a d'abord été conçue comme un artifact Claude. Hébergée ailleurs (Cloudflare, fichier local) :

- la progression est enregistrée dans le navigateur (localStorage), pas synchronisée entre appareils ;
- la voix utilise la synthèse vocale du navigateur (la voix turque dépend de l'appareil) ;
- la conversation IA et la dictée au micro ne sont disponibles que dans la version Claude ; l'exercice « Parler » passe alors en auto-évaluation.

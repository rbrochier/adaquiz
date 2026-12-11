# Gastronomiquizz 🍽️

Un quiz pour tester ses connaissances sur la gastronomie française et internationale !

## Fonctionnalités

- 20 questions dans la banque de questions
- 10 questions tirées au sort à chaque partie
- 4 réponses proposées par question
- Indication de la bonne réponse après chaque choix
- Barre de progression et score final
- Possibilité de rejouer

## Lancer le quiz

Aucune installation n’est nécessaire : le quiz fonctionne directement dans un navigateur.

1. Clonez le dépôt :

   ```bash
   git clone https://github.com/rbrochier/adaquiz.git
   ```

2. Ouvrez le dossier du projet.
3. Ouvrez `index.html` dans votre navigateur.

## Ajouter une question

Ajoutez un objet dans le tableau `questions` du fichier `questions.js` :

```javascript
{
  id: 21,
  question: "Quelle ville est célèbre pour ses quenelles ?",
  reponses: ["Lille", "Nice", "Lyon", "Brest"],
  bonne_reponse: 2
}
```

`bonne_reponse` correspond à l’index de la bonne réponse, en commençant à `0` : ici, `2` désigne la troisième proposition.

## Structure du projet

- `index.html` — structure des écrans du quiz
- `style.css` — styles de l’interface
- `script.js` — déroulement du quiz, tirage des questions et calcul du score
- `questions.js` — banque de questions et réponses
- `accueil.jpeg` — visuel de la page d’accueil

## Technologies

HTML, CSS et JavaScript.

## Auteurs

Sarah Fiaty et Richard Brochier — octobre 2026

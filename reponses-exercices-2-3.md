# Réponses - Exercices 2 et 3

## Exercice 2

### 1. Méthodologie et Git

#### Question A - User Story
En tant qu'utilisateur, je veux souscrire à un abonnement Premium afin d'accéder à des fonctionnalités avancées et à une meilleure expérience sur DevOpsGPT.

#### Question B - Commandes Git exactes
1. Créer la feature et faire un commit :

```bash
git checkout -b feature-premium-subscription
git add .
git commit -m "feat: add premium subscription deliverables"
```

2. Une fois le travail terminé et fusionné sur `main`, créer un tag de version :

```bash
git checkout main
git merge feature-premium-subscription
git tag v1.0.0
```

3. Pousser ce tag sur GitHub :

```bash
git push origin main
git push origin v1.0.0
```

## Exercice 3

### 2. Sécurité et Secrets

#### Question A - Où enregistrer le secret sur GitHub
Dans l'interface web du dépôt GitHub :

1. Ouvrir le dépôt.
2. Cliquer sur `Settings`.
3. Dans le menu latéral, cliquer sur `Secrets and variables`.
4. Cliquer sur `Actions`.
5. Cliquer sur `New repository secret`.
6. Saisir le nom `OPENAI_API_KEY`, coller la valeur, puis cliquer sur `Add secret`.

#### Question B - Syntaxe exacte dans le workflow
Exemple d'injection du secret comme variable d'environnement dans une étape :

```yaml
env:
  OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

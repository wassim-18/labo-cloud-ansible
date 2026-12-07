# Labo cloud : Apache avec Ansible

Déploiement reproductible d’un serveur Web sur une VM Ubuntu temporaire de GitHub Actions, sans compte Azure ou AWS. Apache écoute uniquement sur `127.0.0.1:8081` : aucun port public, aucune clé SSH et aucun secret.

## Lancer le labo

1. Dans [Actions](../../actions), ouvre **Labo cloud - Apache avec Ansible**.
2. Clique sur **Run workflow** sur la branche `main`.
3. Ouvre le résumé de l’exécution. Le premier passage configure Apache; le second doit afficher `changed=0`. Le test vérifie aussi le code HTTP 200 et le contenu de la page.

Le [workflow](.github/workflows/labo.yml) contient le scénario Ansible. GitHub supprime la VM après le test : ce labo montre un déploiement, pas un hébergement permanent.

[Portfolio de Wassim Benyounes](https://wassim-18.github.io/Portfolio/)

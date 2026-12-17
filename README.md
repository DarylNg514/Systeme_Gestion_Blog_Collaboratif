# VeriWrite : plateforme de blog collaboratif pour une publication de qualité

VeriWrite est une plateforme de blog collaboratif qui vise à garantir la crédibilité et la qualité des contenus publiés en ligne. Seuls les auteurs authentifiés peuvent publier, et les articles des étudiants passent par un processus de validation académique avant d'être publiés.

## Problème

La liberté de publication sur Internet a fait apparaître une grande quantité de contenus non vérifiés. Il devient difficile de distinguer une information fiable d'une fausse information, surtout dans les domaines académiques et professionnels.

## Fonctionnalités prévues

- **Authentification des auteurs :** les auteurs doivent prouver leur expertise par des brevets ou des certifications.
- **Validation académique :** les articles soumis par les étudiants sont examinés par un comité d'experts.
- **Gestion des rôles :** contrôle des accès et des permissions selon le rôle de chaque utilisateur (auteur, étudiant, comité, lecteur).
- **Interface intuitive :** navigation, publication d'articles et gestion des interactions entre auteurs, étudiants et lecteurs.
- **Sécurité des données :** protocoles de sécurité pour protéger les données des utilisateurs et la confidentialité.

## Intégration de l'IA

- **Authentification IA :** analyse des informations des auteurs pour repérer les certificats et brevets associés.
- **Validation IA :** détection du plagiat, vérification de la cohérence des informations et suggestions d'amélioration, en appui au comité de validation.
- **Sécurité IA :** surveillance continue de la plateforme pour détecter les anomalies et les menaces.

## Modèle économique envisagé

- Abonnements pour les auteurs certifiés (fonctionnalités avancées et visibilité accrue)
- Abonnements institutionnels pour les établissements académiques et professionnels
- Partenariats avec des établissements pour la validation et la publication d'articles étudiants
- Publicité ciblée pour les entreprises et organisations des domaines académiques et professionnels

## Démo en ligne

Le site est déployé sur Render : https://systeme-gestion-blog-collaboratif.onrender.com/

Pour tester les fonctionnalités, Coordonnées de connexion : Auteur : Francois2/dada0000, Éditeur : Idriss/dada0000, Étudiant : Idriss2/dada0000 
Evrivez-moi pour recevoir un accès de démonstration pour admin. Les comptes de démonstration n'ont pas de droits d'administration.

## Fonctionnalités

- Soumission, validation et gestion des publications
- Gestion des commentaires
- Gestion des rôles : administrateur, auteur, éditeur et étudiant

## Installation locale

```bash
git clone https://github.com/DarylNg514/Systeme_Gestion_Blog_Collaboratif.git
cd [nom-du-depot]
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

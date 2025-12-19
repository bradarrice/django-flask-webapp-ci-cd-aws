# cicdaws
# Django/Flask WebApp + CI/CD sur AWS

Projet d'application web statique développée en **Django/Flask** avec un pipeline **CI/CD automatisé sur AWS**.  
Le déploiement final est réalisé sur un **bucket S3**, permettant une mise en ligne rapide et sécurisée.

---

## Technologies utilisées

- Python 3.x  
- Django / Flask  
- AWS : CodeBuild, CodeDeploy, CodePipeline, S3  
- CI/CD automatisé  
- Nginx / Gunicorn (local ou staging)  

---

## Fonctionnalités

- Application web statique accessible via S3  
- Pipeline CI/CD automatique à chaque push sur GitHub  
- Build, test et déploiement automatisés avec AWS CodeBuild et CodePipeline  
- Gestion des configurations et des dépendances via `requirements.txt`  

---

## Installation locale (pour développement)

1. Cloner le repo
```bash
git clone git@github.com:bradarrice/terraform-aws-infrastructure.git
cd terraform-aws-infrastructure


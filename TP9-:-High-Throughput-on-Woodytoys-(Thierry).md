# Rapport de TP : Woodytoys sur Swarm et Mise en Place du Cache fait par Thierry (seconde session)

## Groupe 
| NOMS                      | MATRICULE |
|---------------------------|-----------|
| NOEL JUNIOR YANDO FOTSO   | HE202321  |
| Wilfried Zanmo            | HE202047  |
| Thierry Laloux            | HE202119  |

## Objectif 
- Déployer Woodytoys sur Docker Swarm
- Mettre en place un système de cache avec Redis
- Identifier et améliorer les limitations de performance

# Introduction 
L'objectif de ce TP est de déployer l'application Woodytoys sur Docker Swarm et d'optimiser ses performances en mettant en place un cache. Docker Swarm permet de gérer facilement des conteneurs en mode cluster, assurant ainsi la haute disponibilité et la scalabilité des services. En complément, l'utilisation de Redis comme cache peut considérablement améliorer les temps de réponse des services.
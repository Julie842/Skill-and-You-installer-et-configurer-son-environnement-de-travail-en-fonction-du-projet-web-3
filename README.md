# Skill-and-You-installer-et-configurer-son-environnement-de-travail-en-fonction-du-projet-web-3

Atelier : faire un menu d'accueil pour notre projet sandbox

🤝 Sandbox

Espace personnel d'expérimentation, de stockage et de navigation vers mes différents travaux web (Ateliers, Évaluations, Projets et Documents).

✨ Aperçu du projet

Cette page d'accueil sert de point d'entrée centralisé grâce à un menu de navigation simple, réactif et accessible.

Navigation principale : accès rapide aux 4 rubriques (ATELIERS, EVALUATIONS, PROJETS, DOCUMENTS).

Interface responsive : mise en page fluide basée sur Flexbox, adaptée aux grands écrans comme aux mobiles.

Accessibilité : utilisation d'un label ARIA sur la navigation (aria-label="Navigation principale") et gestion des états de focus (:focus-visible).

Thème visuel sobre : variables CSS (:root) pour gérer facilement les couleurs, bordures, rayons et polices (Plus Jakarta Sans + polices système).

📁 Structure du dépôt

sandbox/
├── index.html          # Page d'accueil et menu de navigation
├── style.css           # Feuille de styles principale (à vérifier selon le nom de fichier)
├── css/
│   └── default.css     # Feuille de styles par défaut / reset
├── ateliers/           # Exercices et ateliers pratiques
├── evaluations/        # Travaux et évaluations
├── projets/            # Projets personnels ou de formation
└── documents/          # Ressources et documentation

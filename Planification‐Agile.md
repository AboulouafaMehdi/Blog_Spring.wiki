Voici une planification adaptée à votre projet Blog Spring Boot actuel:

# 📅 Planification Agile - Projet Blog Spring Boot

## 1. Rôles Scrum Adaptés
| Rôle | Responsabilités | Assignation |
|------|-----------------|-------------|
| **Product Owner** | Priorisation du backlog, validation des fonctionnalités | Mehdi |
| **Scrum Master** | Animation des cérémonies, résolution des blocages | Abdelah |
| **Équipe Dev** | Implémentation technique | Mehdi + Abdelah |

*Note*: Rotation des rôles à chaque sprint pour équilibrer les responsabilités.

## 2. Product Backlog (Priorisé)

### Thème: Base de l'application
- **US1**: En tant qu'utilisateur, je peux m'inscrire avec username/mot de passe *(5 pts)*
- **US2**: En tant qu'utilisateur, je peux me connecter à mon compte *(3 pts)*
- **US3**: En tant qu'utilisateur, je peux me déconnecter via une confirmation *(2 pts)*

### Thème: Gestion du blog
- **US4**: En tant qu'utilisateur connecté, je peux créer un article *(8 pts)*
- **US5**: En tant que visiteur, je peux consulter la liste des articles *(3 pts)*
- **US6**: En tant qu'auteur, je peux modifier/supprimer mes propres articles *(5 pts)*

*Estimation avec la suite de Fibonacci (1, 2, 3, 5, 8, 13...)*

## 3. Découpage en Sprints (1 semaine/sprint)

### Sprint 1 - Authentification
**Goal**: Système d'authentification complet
- US1 (Inscription)
- US2 (Connexion)
- US3 (Déconnexion)
- Configuration Spring Security

```mermaid
gantt
    title Sprint 1 - Authentification
    dateFormat YYYY-MM-DD
    section Configuration
    Setup Spring Security :a1, 2023-10-01, 2d
    section US1-3
    Inscription :a2, after a1, 3d
    Connexion/Déconnexion :a3, after a2, 2d
```

### Sprint 2 - Blog MVP
**Goal**: Gestion basique des articles
- US4 (Création articles)
- US5 (Liste articles)
- US6 (CRUD articles)

## 4. Sprint Backlog (Sprint 1)
| Tâche | Estim. | Assigné | Statut |
|-------|--------|---------|--------|
| Configuration Spring Security | 4h | Abdelah | Done |
| Modèle User et UserService | 3h | Mehdi | Done |
| Formulaire d'inscription | 2h | Abdelah | Done |
| Validation côté serveur | 3h | Mehdi | Done |
| Page de login | 2h | Abdelah | Done |
| Page de déconnexion | 1h | Mehdi | Done |
| Tests unitaires UserService | 4h | Abdelah | Done |

## 5. Planification des Releases
| Version | Date | Contenu |
|---------|------|---------|
| v0.1 | 2023-10-07 | Authentification complète |
| v0.2 | 2023-10-14 | Blog MVP (CRUD articles) |
| v1.0 | 2023-10-21 | Système commentaires + UI améliorée |

## 6. Outils Utilisés
### GitHub
1. **Repository**: https://github.com/abou57mehdi/Blog_Spring
2. **Issues**: Utilisation pour le suivi des US et bugs
3. **Branches**: 
   - `master`: code stable
   - `feature/xxx`: développement de fonctionnalités

### Outils d'intégration
1. **Spring Boot**: Framework principal
2. **Thymeleaf**: Moteur de templates
3. **Bootstrap**: UI responsive

## 7. Gestion du Temps
### Calendrier de travail
- **Sessions de code**: 3 fois par semaine (2h)
- **Code review**: Avant chaque merge
- **Planning**: Dimanche soir (30min)

*Suivi d'avancement:*
```mermaid
journey
    title Progression Sprint 1
    section Semaine 1
      Configuration: 5: Mehdi, Abdelah
      Modèle User: 5: Mehdi, Abdelah
      Formulaires: 4: Mehdi, Abdelah
    section Semaine 2
      Tests: 3: Mehdi
      UI Finale: 4: Abdelah
```
Here's a comprehensive **2ème rendu** solution for your two-person team (Mehdi & Abdelah) using GitHub Wiki format:

---

# **📅 Planification Agile - Projet Blog Spring Boot**  
*(Scrum pour équipe de 2 personnes)*  

## **1. Rôles Scrum Adaptés**  
| Rôle               | Responsabilités                          | Assignation          |  
|--------------------|------------------------------------------|----------------------|  
| **Product Owner**  | Prioriser le backlog, valider les US     | Abdelah              |  
| **Scrum Master**   | Faciliter les cérémonies, résoudre blocages | Mehdi               |  
| **Équipe Dev**     | Implémentation technique                 | Mehdi + Abdelah      |  

*Note* : Vous alternerez les rôles PO/SM chaque sprint.

---

## **2. Product Backlog** *(Priorisé)*  
### **Thème : Authentification**  
- **US1** : En tant qu'utilisateur, je peux m'inscrire avec email/mot de passe *(5 pts)*  
- **US2** : En tant qu'utilisateur, je peux me connecter via JWT *(3 pts)*  
- **US3** : En tant qu'utilisateur, je peux réinitialiser mon mot de passe *(8 pts)*  

### **Thème : Articles**  
- **US4** : En tant qu'auteur, je peux créer un article en Markdown *(13 pts)*  
- **US5** : En tant que visiteur, je peux filtrer les articles par catégorie *(5 pts)*  

*Estimation avec la suite de Fibonacci (1, 2, 3, 5, 8, 13...)*

---

## **3. Découpage en Sprints** *(2 semaines/sprint)*  
### **Sprint 1 - MVP Authentification**  
**Goal** : Livrer un système d'authentification fonctionnel  
- US1 (Inscription)  
- US2 (Connexion)  
- Setup CI/CD  

```mermaid
gantt
    title Sprint 1 - Authentification
    dateFormat  YYYY-MM-DD
    section US1
    Inscription Frontend :a1, 2025-05-01, 5d
    Inscription Backend  :after a1, 4d
    section US2
    Connexion JWT       :2025-05-06, 6d
```

### **Sprint 2 - Contenu de Base**  
**Goal** : Livrer la gestion CRUD des articles  
- US4 (Création articles)  
- US5 (Filtres)  

---

## **4. Sprint Backlog Exemple** *(Sprint 1)*  
| Tâche                          | Estim. | Assigné   | Statut   |  
|--------------------------------|--------|-----------|----------|  
| Maquette page inscription      | 2h     | Abdelah   | Done     |  
| API POST /register             | 3h     | Mehdi     | In Progress |  
| Tests unitaires JWT            | 4h     | Mehdi     | Todo     |  

---

## **5. Planification des Releases**  
| Version | Date       | Contenu                          |  
|---------|------------|-----------------------------------|  
| v0.1    | 2025-05-15 | Authentification                 |  
| v0.2    | 2025-05-29 | Gestion articles                 |  
| v1.0    | 2025-06-12 | Intégration complète             |  

---

## **6. Outils Recommandés**  
### **Option Gratuite (GitHub)**  
1. **Projects** :  
   ```markdown
   ![Board](https://docs.github.com/assets/cb-80327/images/help/projects/board-view.png)
   ```
   - Colonnes : Backlog → Sprint → In Progress → Done  
   - Automatisation avec GitHub Actions  

2. **Diagrammes** :  
   - Mermaid pour Gantt (exemple ci-dessus)  
   - Exporter en PNG via [Mermaid Live Editor](https://mermaid.live)  

### **Option Premium**  
- Jira (gratuit pour étudiants)  
- ClickUp (Gantt + Scrum intégrés)  

---

## **7. Gestion du Temps**  
### **Calendrier Scrum**  
- **Daily Standup** : 10 min chaque matin (discord)  
- **Sprint Planning** : 1h en début de sprint (discord)  
- **Rétrospective** : 30 min en fin de sprint (discord)  

*Exemple de routine :*  
```mermaid
journey
    title Journée Type
    section Daily
      Réunion standup: 5: Mehdi
      Réunion standup: 5: Abdelah
    section Travail
      Développement: 45: Mehdi
      Revue code: 15: Abdelah
```

---



```markdown
## 4ème Rendu - Codage

### 1. Configuration du dépôt
**Lien GitHub** : [Blog_Spring](https://github.com/abou57mehdi/Blog_Spring)  
**Collaborateurs** :
- abou57mehdi (propriétaire)
- Abdelah (collaborateur)

### 2. Workflow Git
#### Historique des commits
```bash
* 5483347 (HEAD -> master) fix: amélioration de l'interface des commentaires
* b26fdc0 feat: implémentation initiale du blog
```

#### Stratégie de branches
```mermaid
gitGraph
    commit
    branch master
    checkout master
    commit id: "b26fdc0" tag: "Initial commit"
    commit id: "5483347" tag: "Fix UI"
```

### 3. Gestion des environnements
| Environnement | Fichier de configuration | Base de données |
|---------------|--------------------------|-----------------|
| Développement | application.properties | H2 (mémoire) |


**Exemple de configuration** :
```yaml
# application-prod.properties
spring.jpa.show-sql=false
```

### 4. Résolution de conflits
**Fichier** : `src/main/resources/templates/post/view.html`  
**Problème** : Message de commentaire dupliqué  
**Solution** :
```diff
- <div th:if="${empty comments}">Aucun commentaire</div>
- <div th:if="${empty comments}">Aucun commentaire</div>
+ <div th:if="${empty comments}">Aucun commentaire</div>
```

### 5. Bonnes pratiques et améliorations
**Implémentées** :
- [x] Messages de commit descriptifs
- [x] Structure MVC claire

**À améliorer** :
- [ ] Implémenter Git Flow (branches feature/develop)
- [ ] Ajouter un environnement de test
- [ ] Configurer la protection des branches

---
*Dernière mise à jour : 2025-04-19*
```





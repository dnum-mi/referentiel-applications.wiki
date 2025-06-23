# Filtres de recherche

Plusieurs champs de recherche sont disponibles et fonctionnent ensemble selon une logique de **ET** : les applications retournées doivent répondre à **toutes** les conditions sélectionnées.

Par défaut, les résultats sont triés par ordre alphabétique du **nom de l'application**, mais d'autres critères de tri sont possibles.

---

### 🔍 Nom de l'application  
Recherche textuelle sur les champs *"label"* et *"short name"* de la table `application`.  
➡️ La recherche peut porter sur une **partie** du nom.

---

### 🏷️ Tag  
Recherche textuelle sur le champ *"tags"* de la table `application`.  
➡️ La recherche peut porter sur une **partie** du contenu.

---

### 🔗 Lien externe  
Recherche textuelle sur le champ *"link"* de la table `External Resource`.  
➡️ La recherche peut porter sur une **partie** du lien.

---

### 🧑‍💼 Organisation et acteurs  
Ces deux champs fonctionnent ensemble :

- ✅ Organisation **et** type d’acteur renseignés :  
  → Recherche des applications ayant un acteur de ce type **dans** l’organisation spécifiée.
  
- ✅ Organisation seule renseignée :  
  → Recherche des applications ayant **au moins un acteur** appartenant à cette organisation (quel que soit le type).
  
- ✅ Type seul renseigné :  
  → Recherche des applications ayant **au moins un acteur** de ce type (quelle que soit l’organisation).

---

### ⚡ Priorité de redémarrage  
- Si **aucune priorité** n’est cochée : **aucun filtre** n’est appliqué.  
- Sinon : seules les applications correspondant aux **niveaux de priorité sélectionnés** sont affichées.

---

### 🏠 Hébergement  
Recherche textuelle sur le champ *"label"* de la table `Hosting`.  
➡️ La recherche peut porter sur une **partie** du nom.

---

### 🔄 Cycle de vie *(à confirmer)*  
Par défaut, les applications :

- en cours de **construction**  
- **supprimées** (*light*)  
- **décommissionnées**

... sont **filtrées**.  
Cependant, elles peuvent être rendues visibles si nécessaire.

---

### 🌟 Qualité *(à confirmer)*   
Par défaut, les applications ayant un niveau de qualité égal à **0** ne sont **pas affichées**.  
➡️ Il est possible de définir une **plage de qualité** (*minimum et maximum inclus*) pour filtrer les résultats.

---

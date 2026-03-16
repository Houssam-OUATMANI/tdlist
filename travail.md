### Brief – Exercice JavaScript : Todo List

**Durée : 30 minutes**

Vous disposez d’une **structure HTML et d’un style CSS déjà fournis**. Votre objectif est d’implémenter la **logique JavaScript** permettant de gérer une petite **Todo List**.

L’utilisateur doit pouvoir **ajouter des tâches via le formulaire** et **voir la liste des tâches apparaître dynamiquement sur la page**.

---

## Objectif

Implémenter un script JavaScript qui :

1. **Intercepte la soumission du formulaire**
2. **Récupère les valeurs des champs :**

   * titre
   * contenu
3. **Crée un objet représentant la tâche**
4. **Stocke les tâches dans un tableau JavaScript**
5. **Affiche dynamiquement la liste des tâches dans la page**

---

## Comportement attendu

Lorsqu’un utilisateur remplit le formulaire et clique sur **"Ajouter la tache"** :

* la page **ne doit pas se recharger**
* une **nouvelle tâche est ajoutée**
* la tâche doit apparaître dans la section `.tasks`
* chaque tâche doit afficher :

  * le **titre**
  * le **contenu**
  * la **date et l'heure d'ajout**

---

## Structure d’une tâche (suggestion)

Une tâche peut être représentée par un objet JavaScript :

```js
{
  title: "Titre de la tâche",
  content: "Description",
  date: Date
}
```

---

## Contraintes

* Utiliser **JavaScript vanilla**
* Manipuler le **DOM**
* Gérer l'événement **submit du formulaire**
* Générer dynamiquement le **HTML des tâches**

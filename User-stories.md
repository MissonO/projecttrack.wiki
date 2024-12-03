# Gestionnaire de Tâches Collaboratif - User Stories

## Épic : Authentification et Gestion des Utilisateurs
1. **En tant qu’utilisateur**, je veux pouvoir créer un compte avec mon adresse email et un mot de passe pour accéder à l’application.  
   - **Critères d’acceptation :**  
     - Formulaire de création de compte avec validation des champs.  
     - Enregistrement dans Firebase Authentication.

2. **En tant qu’utilisateur**, je veux me connecter avec mon compte existant pour accéder à mes tâches.  
   - **Critères d’acceptation :**  
     - Page de connexion avec vérification des identifiants via Firebase Auth.  
     - Gestion des erreurs (email ou mot de passe incorrect).

3. **En tant qu’utilisateur**, je veux pouvoir réinitialiser mon mot de passe en cas d’oubli.  
   - **Critères d’acceptation :**  
     - Envoi d’un lien de réinitialisation par email via Firebase.

4. **En tant qu’utilisateur**, je veux pouvoir me déconnecter pour sécuriser mes données.  
   - **Critères d’acceptation :**  
     - Bouton "Déconnexion" qui redirige vers la page de connexion.

---

## Épic : Gestion des Tâches
1. **En tant qu’utilisateur**, je veux créer une nouvelle tâche avec un titre, une description, une priorité et une date limite pour organiser mon travail.  
   - **Critères d’acceptation :**  
     - Formulaire de création connecté à Firestore.  
     - Les champs obligatoires doivent être validés.  
     - Enregistrement de la tâche dans Firestore sous l’utilisateur actuel.

2. **En tant qu’utilisateur**, je veux afficher une liste de mes tâches triées par statut (À faire, En cours, Terminé).  
   - **Critères d’acceptation :**  
     - Liste dynamique récupérée depuis Firestore.  
     - Séparation visuelle des tâches par statut.

3. **En tant qu’utilisateur**, je veux pouvoir modifier ou supprimer une tâche existante.  
   - **Critères d’acceptation :**  
     - Page ou modal pour modifier les champs d’une tâche.  
     - Suppression confirmée par une alerte.

4. **En tant qu’utilisateur**, je veux déplacer une tâche entre les colonnes (par exemple, de "À faire" à "En cours").  
   - **Critères d’acceptation :**  
     - Fonctionnalité de drag-and-drop sur le tableau Kanban.  
     - Mise à jour automatique du statut dans Firestore.

---

## Épic : Collaboration
1. **En tant qu’utilisateur**, je veux pouvoir inviter un autre utilisateur à collaborer sur un projet.  
   - **Critères d’acceptation :**  
     - Envoi d’une invitation par email.  
     - Mise à jour de la liste des collaborateurs dans Firestore.

2. **En tant qu’utilisateur**, je veux assigner des tâches à des collaborateurs pour clarifier les responsabilités.  
   - **Critères d’acceptation :**  
     - Champ de sélection dans la tâche pour choisir un utilisateur assigné.  
     - Les collaborateurs doivent voir uniquement les tâches qui leur sont assignées.

3. **En tant qu’utilisateur**, je veux voir les modifications apportées aux tâches en temps réel par mes collaborateurs.  
   - **Critères d’acceptation :**  
     - Synchronisation via Firebase Firestore.  
     - Les mises à jour (ajouts, modifications, suppressions) apparaissent sans recharger la page.

---

## Épic : Notifications et Rappels
1. **En tant qu’utilisateur**, je veux recevoir une notification lorsqu’une tâche me concernant est créée ou modifiée.  
   - **Critères d’acceptation :**  
     - Notifications en temps réel via Firebase Cloud Messaging.

2. **En tant qu’utilisateur**, je veux recevoir un rappel pour une tâche approchant sa date limite.  
   - **Critères d’acceptation :**  
     - Notification push un jour avant la deadline.

---

## Épic : Personnalisation et Améliorations
1. **En tant qu’utilisateur**, je veux pouvoir appliquer des filtres (par statut, priorité, collaborateur) pour mieux organiser mes tâches.  
   - **Critères d’acceptation :**  
     - Options de filtre avec rafraîchissement instantané des tâches affichées.

2. **En tant qu’utilisateur**, je veux pouvoir changer le thème de l’application (clair/sombre) pour améliorer mon confort visuel.  
   - **Critères d’acceptation :**  
     - Sélecteur de thème stocké dans les préférences utilisateur (Firestore).

3. **En tant qu’utilisateur**, je veux consulter des statistiques sur mes tâches (par exemple, le pourcentage de tâches terminées).  
   - **Critères d’acceptation :**  
     - Graphiques affichés sur une page de résumé, calculés à partir des données Firestore.

---

## Organisation et Priorisation
- **Sprint 1** : Authentification et base de données Firestore.  
- **Sprint 2** : Gestion des tâches (CRUD + Kanban).  
- **Sprint 3** : Collaboration (invitation, assignation, temps réel).  
- **Sprint 4** : Notifications, rappels et statistiques.  
- **Sprint 5** : Tests, optimisation et déploiement.

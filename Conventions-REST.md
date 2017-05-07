- node.js ne garde pas de données dans sa mémoire (seule la bd gère les données)


- Requêtes: 

  POST : /users/ Ajout d'un utilisateur 

  GET  : /users/ : tous les utilisateurs , /user/{id} : 1 utilisateur  

  PUT  : /users/{id} : modification d'un utilisateur

  DELETE : /users/{id} : supprimer un utilisateur



- Codes retour en cas d'erreur :  

   Si il y a une erreur : res.status(CODE_RETOUR).send({"status": "error", "description": "DESCRIPTION_ERREUR"});

       404 : l'élément n'est pas dans la base de données

       401 : Unauthorized (mauvais mot de passe ou page inaccessible) 

       500 : erreur interne au serveur (impossible de se connecter à la bd,opération de màj impossible ..)

       400 : bad request (le client a mal formaté sa requête )

   Si tout se passe bien : res.status(200).send({"status": "success"});


**Le format de retour est JSON (pas de html)**


## Description de la route
### Création de compte;
    POST /users/register  
       req.body : { email: <email>, name: <name>, password: <password>}
La réponse en cas de succès sera un token à conserver sur le téléphone pour une authentification ultérieure.
Sinon un message d'erreur.

### Connexion au compte
    POST /users/login 
       headers* : { "authorization" : <token> }
       req.body* : { email: <email>, name: <name>, password: <password>}
(*) : paramètres de requête optionnels ; le req.body est là en cas de login avec email / mot de passe si Le token ne permet pas l'identification ou si non renseigné.
La réponse en cas de succès sera un token (actualisé si nécessaire).
Sinon un message d'erreur.

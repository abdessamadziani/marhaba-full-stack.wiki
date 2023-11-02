 # BrowserRouter 
Description : BrowserRouter est un composant de react-router-dom qui fournit un wrapper pour les routes de l'application. Il utilise l'historique du navigateur pour synchroniser l'URL avec les composants de l'application.

# Routes 
Description : Routes est un composant de react-router-dom qui définit les différentes routes de l'application. Chaque route est définie à l'aide du composant Route.

# Route 
Description : Route est un composant de react-router-dom qui définit une route spécifique dans l'application. Il associe un chemin d'URL à un composant spécifique qui doit être rendu lorsque l'URL correspond au chemin donné.

# path
Description : L'attribut path de la route spécifie le chemin d'URL correspondant pour rendre le composant associé. Par exemple, path='/login' signifie que le composant Login sera rendu lorsque l'URL correspond à '/login'.

# element
Description : L'attribut element de la route spécifie le composant à rendre lorsque l'URL correspond au chemin donné. Par exemple, element={} signifie que le composant Login sera rendu lorsque l'URL correspond au chemin spécifié.

# AuthMiddleware 
Description : AuthMiddleware est un composant personnalisé qui sert de middleware pour la route '/dashboard'. Il vérifie si l'utilisateur est authentifié avant de rendre le composant Index. Si l'utilisateur n'est pas authentifié, il est redirigé vers une page de connexion.
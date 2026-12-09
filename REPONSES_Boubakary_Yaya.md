# Rapport Final - API Hébergée

**Étudiant :** Boubakary Yaya
**Compte GitHub :** yayaboubakary245-afk
**Rôle :** Étudiant B

---

## Partie A - Explorer l'API avant de coder

**Tableau des routes :**

| Méthode | URL | Corps envoyé (JSON) | Code HTTP | Réponse (JSON) |
|---|---|---|---|---|
| GET | `/api/sante` | (Aucun) | 200 | `{"statut": "ok"}` |
| GET | `/api/modele` | (Aucun) | 200 | `{"algorithme": "Naive Bayes", "exactitude": 0.98, ...}` |
| POST | `/api/analyser` | `{"texte": "..."}` | 200 | `{"spam": true, "label": "spam", "probabilite_spam": 0.97}` |

**Fichiers correspondants dans le projet Android :**
*   **Interface décrivant les appels :** `network/ApiService.java`
*   **Classe correspondant à `/api/analyser` :** `model/ReponseAnalyse.java`

---

## Partie D - Comprendre les erreurs réseau

**Tableau des erreurs provoquées :**

| # | Situation provoquée | Méthode appelée | Message ou exception obtenue | Explication en une phrase |
|---|---|---|---|---|
| 1 | Téléphone en mode avion | `onFailure` | `UnknownHostException` | Le téléphone n'a pas de connexion réseau pour résoudre l'adresse du serveur. |
| 2 | Faute de frappe dans le domaine | `onFailure` | `UnknownHostException` | Le DNS (Domain Name System) ne trouve aucune adresse IP correspondant à ce nom de domaine. |
| 3 | URL en `http://` au lieu de `https://` | `onFailure` | `SSLHandshakeException` | Le serveur sécurisé refuse une connexion non chiffrée. |
| 4 | Chemin erroné (`api/sant`) | `onResponse` (Code 404) | `Erreur 404` | Le serveur est joignable, mais la route demandée n'existe pas. |
| 5 | Texte composé uniquement d'espaces | `onResponse` (Code 422) | `Le texte doit contenir entre 1 et 1000 caractères.` | Le serveur (FastAPI) rejette la requête car elle ne respecte pas les règles de validation (Pydantic). |

---

## Questions de compréhension

**1. Pour passer de l'API locale à l'API hébergée, une seule ligne Java a changé. Pourquoi le reste du code (modèles, ViewModel, écrans) n'a-t-il pas eu besoin d'être modifié ?**
Le code respecte le pattern Repository et utilise Retrofit. L'URL de l'API est centralisée dans une seule constante (`BASE_URL`) située dans la classe `RetrofitClient`. En changeant cette constante, toutes les requêtes réseau de l'application pointent automatiquement vers le nouveau serveur sans affecter la logique métier (ViewModel) ou l'affichage (Activity).

**2. Pourquoi l'adresse 10.0.2.2 fonctionnait-elle dans l'émulateur, mais pas sur un vrai téléphone ?**
L'adresse `10.0.2.2` est une adresse IP spéciale réservée à l'émulateur Android. Elle fait le lien avec le `localhost` de la machine hôte. Sur un vrai téléphone connecté au réseau, cette adresse n'existe pas. Il faut utiliser une adresse IP publique ou un nom de domaine accessible depuis Internet.

**3. Quelle est la différence entre un appel qui arrive dans onFailure et une réponse 404 ou 422 qui arrive dans onResponse ?**
`onFailure` est déclenché lorsqu'une erreur empêche la requête d'aboutir (problème d'infrastructure réseau : pas d'Internet, DNS introuvable, certificat SSL invalide, timeout). `onResponse` est déclenché lorsque le serveur a bien reçu la requête et a répondu, mais avec un code HTTP d'erreur (404 : la ressource n'existe pas, 422 : les données envoyées sont invalides). C'est une erreur applicative.

**4. Pourquoi n'avez-vous plus besoin du fichier network_security_config.xml ?**
Ce fichier servait à autoriser le trafic HTTP non sécurisé (cleartext) vers le serveur local de test. Le serveur hébergé utilise désormais le protocole HTTPS, qui est sécurisé et autorisé par défaut par Android. Le fichier est donc devenu inutile.
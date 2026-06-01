# Lab 15 - Analyse dynamique Android avec Frida et Burp Suite

## Présentation

Ce dépôt contient le compte rendu d'un lab de sécurité mobile réalisé sur **InsecureBankv2**, une application Android volontairement vulnérable utilisée dans un cadre pédagogique.

L'objectif est de mettre en place un environnement d'analyse dynamique afin de :

- repérer l'application cible depuis Frida ;
- vérifier l'injection d'un script JavaScript simple ;
- faire passer le trafic Android par Burp Suite ;
- installer le certificat CA de Burp dans l'émulateur ;
- démarrer le serveur backend d'InsecureBankv2 ;
- observer les requêtes HTTP émises par l'application ;
- charger un script Frida de contournement du SSL pinning.

> Ce travail doit rester limité à un environnement de test contrôlé. Les captures et commandes ci-dessous concernent une application volontairement vulnérable.

## Environnement utilisé

| Élément | Rôle |
| --- | --- |
| Windows / PowerShell | Système hôte et terminal de travail |
| Android Studio Emulator | Émulateur Android utilisé pour lancer l'application |
| ADB | Communication avec l'émulateur |
| Frida 17.8.0 | Instrumentation dynamique de l'application |
| frida-server | Agent Frida exécuté côté Android |
| Burp Suite Community Edition | Proxy d'interception HTTP/HTTPS |
| Python 2.7 | Exécution du backend AndroLabServer |
| InsecureBankv2 | Application Android cible |

## Application cible

- **Nom de l'application :** InsecureBankv2
- **Package Android :** `com.android.insecurebankv2`
- **Backend :** AndroLabServer
- **Port du backend :** `8888`
- **Port du proxy Burp :** `8080`

## 1. Détection de l'application avec Frida

La première vérification consiste à confirmer que Frida communique correctement avec l'émulateur et voit l'application cible dans la liste des processus et applications Android.

Commande exécutée :

```powershell
frida-ps -Uai
```

Dans la sortie, l'application **InsecureBankv2** apparaît avec son identifiant :

```text
com.android.insecurebankv2
```

![Détection de l'application InsecureBankv2 avec Frida](screenshots/01-frida-detection.png)

Cette étape valide la connexion entre l'hôte Windows, Frida et l'émulateur Android.

## 2. Test d'injection Frida

Avant d'utiliser un script plus avancé, un script minimal est injecté dans l'application. Le but est simplement de vérifier que Frida peut démarrer le processus Android et exécuter du code JavaScript dans son contexte.

Exemple de script `hello.js` :

```javascript
Java.perform(function () {
  console.log("[+] Injection Frida active dans l'application");
});
```

Commande utilisée :

```powershell
frida -U -f com.android.insecurebankv2 -l hello.js
```

![Injection simple d'un script Frida](screenshots/02-frida-injection-simple.png)

Le lancement de Frida confirme que l'application peut être instrumentée depuis l'hôte.

## 3. Configuration du proxy Burp Suite

Burp Suite est configuré pour écouter sur le port `8080`. Le listener est placé sur **All interfaces** afin que l'émulateur Android puisse joindre le proxy via l'adresse IP de la machine Windows.

Paramètres utilisés :

| Paramètre | Valeur |
| --- | --- |
| Bind to port | `8080` |
| Bind to address | `All interfaces` |

![Configuration du listener Burp Suite](screenshots/03-burp-listener.png)

Cette configuration permet de centraliser dans Burp le trafic émis par l'application mobile.

## 4. Proxy réseau côté Android

Dans les paramètres Wi-Fi de l'émulateur, le proxy est défini en mode manuel.

Configuration appliquée :

| Champ | Valeur |
| --- | --- |
| Proxy hostname | `192.168.11.130` |
| Proxy port | `8080` |

![Configuration du proxy dans l'émulateur Android](screenshots/04-proxy-android.png)

L'adresse IP correspond à la machine Windows qui exécute Burp Suite.

## 5. Installation du certificat CA de Burp

Pour que l'émulateur fasse confiance aux certificats générés par Burp Suite, le certificat CA est récupéré depuis le navigateur Android à l'adresse :

```text
http://burp
```

![Page de téléchargement du certificat CA Burp](screenshots/05-telechargement-certificat-burp.png)

Le certificat est ensuite installé depuis les paramètres Android :

```text
Settings > Security > Encryption & credentials > Install a certificate > CA certificate
```

![Installation du certificat CA dans Android](screenshots/06-installation-certificat-ca.png)

Après cette opération, l'émulateur peut établir des connexions interceptées par Burp sans bloquer automatiquement le certificat du proxy.

## 6. Démarrage du backend InsecureBankv2

L'application Android dépend du serveur **AndroLabServer**. Celui-ci est lancé avec Python 2.7, car le projet utilise une syntaxe ancienne non compatible directement avec Python 3.

Commande de lancement :

```powershell
py -2 app.py
```

Résultat observé :

```text
The server is hosted on port: 8888
```

![Lancement du serveur backend sur le port 8888](screenshots/07-serveur-backend.png)

Le backend est donc accessible depuis l'émulateur via :

```text
http://192.168.11.130:8888
```

## 7. Configuration de l'application mobile

Dans InsecureBankv2, l'écran de configuration permet de renseigner l'adresse du serveur backend.

Paramètres saisis :

| Champ | Valeur |
| --- | --- |
| Server IP | `192.168.11.130` |
| Server Port | `8888` |

![Configuration de l'adresse du serveur dans InsecureBankv2](screenshots/08-configuration-serveur-app.png)

Une fois le serveur configuré, la connexion à l'application aboutit à l'écran principal.

![Écran principal après authentification](screenshots/09-ecran-post-login.png)

L'affichage des options de l'application confirme que le client Android communique correctement avec le backend.

## 8. Contournement SSL pinning avec Frida

Un script Frida de bypass SSL est ensuite injecté dans l'application. Il installe plusieurs hooks liés à la validation TLS, notamment autour de `SSLContext`, `TrustManagerImpl` et `WebViewClient`.

Commande utilisée :

```powershell
frida -U -f com.android.insecurebankv2 -l sslpin_bypass_universal.js
```

![Chargement du script de bypass SSL pinning](screenshots/10-bypass-ssl-frida.png)

Le message indiquant que `okhttp3.CertificatePinner` n'est pas trouvé n'empêche pas le test : il signifie seulement que cette classe n'est pas présente dans l'application analysée. Les autres hooks sont bien chargés.

## 9. Observation du trafic dans Burp Suite

Une fois le proxy, le certificat et le backend configurés, Burp Suite reçoit les requêtes émises par l'émulateur.

![Historique HTTP dans Burp Suite](screenshots/11-historique-http-burp.png)

La requête de connexion peut être inspectée dans l'onglet **Proxy > HTTP history**.

Extrait de la requête observée :

```http
POST /login HTTP/1.1
Host: 192.168.11.130:8888
Content-Type: application/x-www-form-urlencoded
User-Agent: Apache-HttpClient/UNAVAILABLE (java 1.4)

username=jack&password=********
```

![Détail de la requête login dans Burp Suite](screenshots/12-requete-login-burp-masquee.png)

La capture a été masquée volontairement afin de ne pas publier de mot de passe dans le README.

## Résultats obtenus

À la fin du lab, les points suivants ont été validés :

- Frida détecte l'application Android cible.
- L'injection d'un script Frida simple fonctionne.
- Burp Suite écoute sur le port `8080`.
- L'émulateur Android utilise Burp comme proxy réseau.
- Le certificat CA de Burp est installé côté Android.
- Le backend InsecureBankv2 démarre sur le port `8888`.
- L'application se connecte au serveur local.
- Les requêtes HTTP sont visibles et analysables dans Burp Suite.
- Le script Frida de bypass SSL pinning se charge correctement.

## Problèmes rencontrés

### Certificat CA difficile à sélectionner

Le certificat téléchargé depuis `http://burp` n'était pas toujours directement sélectionnable depuis le gestionnaire de fichiers. Le passage par le menu Android d'installation d'un certificat CA a permis de finaliser l'installation.

### Backend incompatible avec Python 3

Le serveur AndroLabServer utilise une syntaxe Python 2. Avec Python 3, une erreur de type `SyntaxError: Missing parentheses in call to 'print'` peut apparaître. La solution utilisée est de lancer le serveur avec :

```powershell
py -2 app.py
```

### Dépendances installées avec la mauvaise version de Python

Les dépendances doivent être installées avec l'interpréteur Python 2 si le serveur est lancé avec Python 2 :

```powershell
py -2 -m pip install -r requirements.txt
```

### Page d'accueil du backend inexistante

L'ouverture directe de `http://192.168.11.130:8888` peut afficher `Not Found`. Ce comportement est normal : le backend répond surtout aux routes utilisées par l'application, comme `/login`.

## Conclusion

Ce lab montre comment combiner **Frida** et **Burp Suite** pour analyser dynamiquement une application Android vulnérable. La chaîne complète a été mise en place : instrumentation de l'application, configuration du proxy, installation du certificat, lancement du backend, interception du trafic et chargement d'un script de bypass SSL pinning.

L'analyse confirme que l'application InsecureBankv2 peut être observée et instrumentée dans un environnement local, ce qui permet d'étudier concrètement le comportement réseau d'une application mobile Android.

# SOA Project - Instructions de Démarrage

Ce projet contient trois composants principaux :
1. **SOAP Service** (Java/Spring Boot) - Service météo sur le port 8080
2. **REST Service** (Node.js/Express) - Service ESB sur le port 3000
3. **Web Interface** (HTML/CSS/JS) - Interface utilisateur

## Prérequis

- **Java 17** ou supérieur
- **Maven** 3.6+ (pour le service SOAP)
- **Node.js** 14+ et **npm** (pour le service REST)

## Démarrage des Services

### 1. Démarrer le Service SOAP (Port 8080)

**Option 1: Utiliser le script (Recommandé)**
```bash
./run-soap.sh
```

**Option 2: Utiliser le chemin complet vers Maven**
```bash
cd soap-service
/Users/ahmedafif/soa-project/tools/maven/bin/mvn spring-boot:run
```

**Option 3: Si Maven est installé globalement**
```bash
cd soap-service
mvn clean install
mvn spring-boot:run
```

Ou après la compilation, vous pouvez exécuter le JAR :
```bash
java -jar target/soap-service-1.0.0.jar
```

Le service SOAP sera disponible sur : `http://localhost:8080/ws`

### 2. Démarrer le Service REST (Port 3000)

Ouvrez un **nouveau terminal** et exécutez :

```bash
cd rest-service
npm install
npm start
```

Le service REST sera disponible sur : `http://localhost:3000`

Endpoints disponibles :
- `GET http://localhost:3000/trajets` - Liste des trajets
- `GET http://localhost:3000/esb/trajets` - Proxy ESB pour trajets
- `GET http://localhost:3000/esb/meteo?city=<ville>` - Proxy ESB pour météo

### 3. Ouvrir l'Interface Web

Ouvrez le fichier `web-interface/index.html` dans votre navigateur, ou servez-le avec un serveur HTTP simple :

```bash
cd web-interface
# Option 1: Ouvrir directement dans le navigateur
open index.html

# Option 2: Utiliser Python (si installé)
python3 -m http.server 8000
# Puis ouvrir http://localhost:8000 dans le navigateur
```

## Ordre de Démarrage Recommandé

1. **D'abord** : Démarrer le service SOAP (port 8080)
2. **Ensuite** : Démarrer le service REST (port 3000)
3. **Enfin** : Ouvrir l'interface web dans le navigateur

## Vérification

- Service SOAP : `http://localhost:8080/ws` (WSDL disponible)
- Service REST : `http://localhost:3000/trajets`
- Interface Web : Ouvrir `web-interface/index.html`

## Notes

- Assurez-vous que les ports 3000 et 8080 ne sont pas déjà utilisés
- Le service REST fait appel au service SOAP, donc le service SOAP doit être démarré en premier
- Les données des trajets sont stockées dans `rest-service/data/trajets.json`




pkill -f "node.*server.js" && pkill -f "spring-boot:run" && pkill -f "mvn.*spring-boot" && sleep 2 && lsof -ti:3000,8080 2>/dev/null | xargs kill -9 2>/dev/null; echo "All services stopped"


cd /Users/ahmedafif/soa-project/soap-service && /Users/ahmedafif/soa-project/tools/maven/bin/mvn spring-boot:run

cd /Users/ahmedafif/soa-project/rest-service && npm start

sleep 8 && echo "=== Service Status ===" && (lsof -ti:3000 >/dev/null 2>&1 && echo "✓ REST Service (port 3000): RUNNING" || echo "⏳ REST Service (port 3000): Starting...") && (lsof -ti:8080 >/dev/null 2>&1 && echo "✓ SOAP Service (port 8080): RUNNING" || echo "⏳ SOAP Service (port 8080): Starting...")

curl -s http://localhost:3000/trajets 2>&1 | head -3 && echo "---" && curl -s "http://localhost:3000/esb/meteo?city=Tunis" 2>&1 | head -3

open /Users/ahmedafif/soa-project/web-interface/index.html 2>/dev/null || echo "Web interface: web-interface/index.html"
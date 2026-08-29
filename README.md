Voici un fichier `README.md` professionnel et complet pour votre projet **SendMoney** sur GitHub :

---

```markdown
# 💰 SendMoney - Transfert d'argent international

![Java](https://img.shields.io/badge/Java-17%2B-blue.svg)
![Jakarta EE](https://img.shields.io/badge/Jakarta%20EE-10-red.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg)
![Tomcat](https://img.shields.io/badge/Tomcat-10-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📌 Présentation

**SendMoney** est une application web de transfert d'argent international développée dans le cadre d'un projet académique. Elle permet aux utilisateurs d'envoyer de l'argent entre différents pays avec conversion automatique des devises, calcul des frais et notification par email.

### ✨ Fonctionnalités principales

- ✅ **Gestion des clients** (CRUD complet)
- ✅ **Transferts internationaux** (pays différents uniquement)
- ✅ **Conversion automatique des devises** (taux de change dynamique)
- ✅ **Calcul des frais d'envoi** (par tranche de montant)
- ✅ **Historique des transactions**
- ✅ **Génération de relevé PDF** (par client et par mois)
- ✅ **Notifications par email** (envoyeur et récepteur)
- ✅ **Statistiques et tableaux de bord**
- ✅ **Recette totale de l'opérateur** (somme des frais)

---

## 🏗️ Architecture technique

```
┌─────────────────────────────────────────────────────────────┐
│                      NAVIGATEUR (Client)                    │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTP
                          ↓
┌─────────────────────────────────────────────────────────────┐
│                   TOMCAT 10 (Serveur)                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              SERVLETS (Contrôleurs)                  │   │
│  │    ClientServlet, TransfertServlet, FraisServlet    │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                 │
│  ┌─────────────────────────↓───────────────────────────┐   │
│  │              SERVICES (Logique métier)               │   │
│  │    TransfertService, EmailService, PdfGenerator      │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                 │
│  ┌─────────────────────────↓───────────────────────────┐   │
│  │                  DAO (Accès données)                 │   │
│  │    ClientDAO, EnvoiDAO, TauxDAO, FraisDAO           │   │
│  └─────────────────────────┬───────────────────────────┘   │
│                            │                                 │
│  ┌─────────────────────────↓───────────────────────────┐   │
│  │              POSTGRESQL (Base de données)            │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 📂 Structure du projet

```
SendMoney/
├── src/main/java/
│   ├── controller/          # Servlets (points d'entrée HTTP)
│   │   ├── ClientServlet.java
│   │   ├── TransfertServlet.java
│   │   ├── FraisServlet.java
│   │   ├── TauxServlet.java
│   │   └── ReleveServlet.java
│   ├── dao/                 # Accès base de données
│   │   ├── ClientDAO.java
│   │   ├── EnvoiDAO.java
│   │   ├── FraisDAO.java
│   │   ├── TauxDAO.java
│   │   └── PaysDAO.java
│   ├── model/               # Classes métier
│   │   ├── Client.java
│   │   ├── Envoi.java
│   │   ├── Frais.java
│   │   ├── Taux.java
│   │   └── Pays.java
│   ├── service/             # Logique métier
│   │   ├── TransfertService.java
│   │   ├── EmailService.java
│   │   ├── ConversionService.java
│   │   └── CalculFraisService.java
│   └── utils/               # Utilitaires
│       ├── DBConnection.java
│       ├── PdfGenerator.java
│       └── MailSender.java
├── src/main/webapp/
│   ├── index.jsp            # Page d'accueil
│   ├── clients/             # Gestion clients
│   ├── envoi/               # Transferts
│   ├── frais/               # Gestion frais
│   ├── taux/                # Gestion taux
│   ├── rapport/             # Relevés PDF
│   └── WEB-INF/web.xml      # Configuration
├── pom.xml                  # Dépendances Maven
└── README.md
```

---

## 🗄️ Modèle de données

```sql
-- Pays et devises
CREATE TABLE pays (
    id_pays SERIAL PRIMARY KEY,
    nom_pays VARCHAR(100) NOT NULL,
    code_devise VARCHAR(3) NOT NULL
);

-- Clients
CREATE TABLE client (
    numtel VARCHAR(20) PRIMARY KEY,
    nom VARCHAR(100) NOT NULL,
    sexe CHAR(1) CHECK (sexe IN ('M', 'F')),
    pays VARCHAR(100) NOT NULL,
    solde DECIMAL(15,2) DEFAULT 0,
    mail VARCHAR(100) NOT NULL,
    date_inscription TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (pays) REFERENCES pays(nom_pays)
);

-- Taux de change
CREATE TABLE taux (
    id_taux SERIAL PRIMARY KEY,
    devise_source VARCHAR(3) NOT NULL,
    devise_cible VARCHAR(3) NOT NULL,
    montant_source DECIMAL(15,2) NOT NULL,
    montant_cible DECIMAL(15,2) NOT NULL,
    date_taux DATE DEFAULT CURRENT_DATE
);

-- Frais d'envoi
CREATE TABLE frais_envoi (
    id_frais SERIAL PRIMARY KEY,
    montant_min DECIMAL(15,2) NOT NULL,
    montant_max DECIMAL(15,2) NOT NULL,
    frais DECIMAL(15,2) NOT NULL,
    devise VARCHAR(3) NOT NULL
);

-- Transferts
CREATE TABLE envoyer (
    id_env VARCHAR(50) PRIMARY KEY,
    num_envoyeur VARCHAR(20) NOT NULL,
    num_recepteur VARCHAR(20) NOT NULL,
    montant_envoye DECIMAL(15,2) NOT NULL,
    montant_recu DECIMAL(15,2) NOT NULL,
    frais_appliques DECIMAL(15,2) NOT NULL,
    date_envoi TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    raison VARCHAR(255),
    statut VARCHAR(20) DEFAULT 'COMPLETED',
    FOREIGN KEY (num_envoyeur) REFERENCES client(numtel),
    FOREIGN KEY (num_recepteur) REFERENCES client(numtel)
);
```

---

## 🚀 Installation et déploiement

### Prérequis

- **Java 17+** ([Télécharger](https://adoptium.net/))
- **Apache Maven 3.8+** ([Télécharger](https://maven.apache.org/))
- **PostgreSQL 14+** ([Télécharger](https://www.postgresql.org/))
- **Apache Tomcat 10** ([Télécharger](https://tomcat.apache.org/))

### 1. Cloner le projet

```bash
git clone https://github.com/votre-utilisateur/SendMoney.git
cd SendMoney
```

### 2. Configurer la base de données

```bash
# Créer la base de données
sudo -u postgres psql -c "CREATE DATABASE sendmoney;"
sudo -u postgres psql -c "CREATE USER sendmoney_user WITH PASSWORD 'sendmoney123';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE sendmoney TO sendmoney_user;"

# Créer les tables
sudo -u postgres psql -d sendmoney -f schema.sql
```

### 3. Configurer les identifiants

Modifier `src/main/java/utils/DBConnection.java` :

```java
private static final String URL = "jdbc:postgresql://localhost:5432/sendmoney";
private static final String USER = "sendmoney_user";
private static final String PASSWORD = "votre_mot_de_passe";
```

### 4. Compiler le projet

```bash
mvn clean package
```

### 5. Déployer sur Tomcat

```bash
# Copier le WAR
cp target/Sendmoney.war /opt/tomcat/webapps/

# Démarrer Tomcat
/opt/tomcat/bin/startup.sh
```

### 6. Accéder à l'application

Ouvrez votre navigateur : [http://localhost:8080/Sendmoney/](http://localhost:8080/Sendmoney/)

---

## 🔧 Commandes utiles

| Action | Commande |
|--------|----------|
| Compiler | `mvn clean package` |
| Lancer Tomcat | `/opt/tomcat/bin/startup.sh` |
| Arrêter Tomcat | `/opt/tomcat/bin/shutdown.sh` |
| Voir les logs | `tail -f /opt/tomcat/logs/catalina.out` |
| Déployer le WAR | `cp target/Sendmoney.war /opt/tomcat/webapps/` |

---

## 📸 Captures d'écran

### Page d'accueil

<!-- Ajoutez une image ici -->
![Page d'accueil](screenshots/home.png)

### Gestion des clients

<!-- Ajoutez une image ici -->
![Liste des clients](screenshots/clients.png)

### Transfert d'argent

<!-- Ajoutez une image ici -->
![Nouveau transfert](screenshots/transfert.png)

### Relevé PDF

<!-- Ajoutez une image ici -->
![Relevé PDF](screenshots/releve.png)

---

## 📧 Configuration email

Pour les notifications par email, plusieurs options sont disponibles :

### Option 1 : Mailtrap (développement)

```java
// utils/MailSender.java
private static final String SMTP_HOST = "sandbox.smtp.mailtrap.io";
private static final String SMTP_PORT = "587";
private static final String USERNAME = "votre_username";
private static final String PASSWORD = "votre_password";
```

### Option 2 : Gmail (mot de passe d'application)

```java
// utils/MailSender.java
private static final String EMAIL = "votre.email@gmail.com";
private static final String APP_PASSWORD = "votre_mot_de_passe_application";
```

⚠️ **Pour Gmail** : utiliser un [mot de passe d'application](https://myaccount.google.com/apppasswords) (pas votre mot de passe principal).

---

## 📋 Règles métier

1. **Transfert international uniquement** : L'envoyeur et le récepteur doivent être dans des pays différents.
2. **Conversion automatique** : Le montant est converti selon le taux de change en vigueur.
3. **Frais progressifs** : Calculés selon le montant et la devise de l'envoyeur.
4. **Notifications** : Emails envoyés à l'envoyeur ET au récepteur.
5. **Recette opérateur** : Somme des frais de toutes les transactions.

---

## 🧪 Tests

### Lancer les tests unitaires

```bash
mvn test
```

### Lancer les tests de base de données

```bash
# Tester la connexion
java -cp target/classes utils.TestConnexion

# Tester les DAO
java -cp target/classes dao.TestClientDAO
```

---

## 🛠️ Technologies utilisées

| Catégorie | Technologies |
|-----------|--------------|
| **Langage** | Java 17 |
| **Framework** | Jakarta EE 10 (Servlets, JSP) |
| **Base de données** | PostgreSQL 16 |
| **Serveur** | Apache Tomcat 10 |
| **Gestion de projet** | Maven 3.8 |
| **PDF** | OpenPDF 1.3.30 |
| **Email** | Jakarta Mail 2.0.1 |
| **JSON** | Gson 2.10.1 |
| **Style** | CSS, Bootstrap 5 |

---

## 👥 Auteurs

- **Votre Nom** - *Développeur principal* - [GitHub](https://github.com/votre-utilisateur)

---

## 📄 Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## 🙏 Remerciements

- Encadrants du projet
- Documentation Jakarta EE
- Communauté Open Source

---

## 📞 Contact

Pour toute question : ericasarobidy01@gmail.com

---

**Made with ❤️ for the SendMoney project**
```

---

## 📝 Instructions pour l'utilisation

1. **Créez un fichier `README.md`** à la racine de votre projet
2. **Copiez-collez** le contenu ci-dessus
3. **Modifiez** les informations personnelles (nom, email, URL GitHub)
4. **Ajoutez des captures d'écran** dans un dossier `screenshots/`
5. **Ajoutez un fichier `LICENSE`** (MIT) si vous le souhaitez

---

## 🖼️ Pour les captures d'écran

Créez un dossier `screenshots/` à la racine du projet et ajoutez des images comme :

```
screenshots/
├── home.png
├── clients.png
├── transfert.png
└── releve.png

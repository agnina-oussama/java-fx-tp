#  JavaFX Multithreaded Chat App (Client / Server)

## 📌 Description

Une application de chat en **Java** avec interface **JavaFX**, utilisant des **sockets TCP multithreads** côté serveur. Chaque client peut :

- Envoyer et recevoir des messages en temps réel  
- Voir les messages alignés selon l’auteur (gauche/droite)  
- Visualiser les logs dans la console (connexions, déconnexions, messages)  
- Recevoir un message système lorsqu’un utilisateur rejoint ou quitte  

---

## 📷 Scénarios et captures d’écran

### 1️⃣ Simple Server ↔ Simple Client
- Communication **un client à la fois**  
- Logs côté serveur : connexions, messages, déconnexions  

**Screenshots :**  
![Server Console](screenshots/simple_server.png)  
![Client Console](screenshots/simple_client.png)  

---

### 2️⃣ Simple Server ↔ GUI Client
- Serveur console simple (`Server.java`)  
- Client avec interface JavaFX (`Chat.java`)  
- Messages du client GUI s’affichent dans la console du serveur et dans la fenêtre du client  

**Screenshot :**  
![GUI Client with Simple Server](screenshots/Gui-client.png)  

---

### 3️⃣ Multithread Server ↔ GUI & Simple Client
- Serveur multiclients (`ServerMultiThread.java`)  
- Clients multiples possibles : GUI (`Chat.java`) et console (`Client.java`)  
- Chaque client a son propre thread (`SocketThread.java`)  
- Messages synchronisés pour tous les clients  

**Screenshot :**  
![GUI & Simple Client with Multithread Server](screenshots/multi_threaded_server.png)  

---

## ⚙️ Fonctionnalités principales

- 🧵 **Multithread Server** : Chaque client connecté fonctionne dans son propre thread  
- 💬 **Interface JavaFX côté client** : Messages stylisés, alignés selon l’auteur  
- 📜 **Logs serveur** : Connexions, messages et déconnexions visibles dans la console  
- 🎨 **Messages alignés** :  
  - Gauche : messages des autres  
  - Droite : messages envoyés par soi-même  
- 🔌 **Communication via Socket** : Utilisation de `BufferedReader` et `PrintWriter`  

---


## 📁 Structure du projet
```
📦 src
 └── 📁 net.example.chatappwebsockets
     └── 📁 app
         ├── 📄 Chat.java             # Interface graphique Chat(fenêtre utilisateur)
         ├── 📄 Client.java           # Classe de démarrage du client
         ├── 📄 Server.java           # Classe principale du serveur (écoute les sockets)
         ├── 📄 ServerMultiThread.java# Lance le serveur multiclients avec threads
         └── 📄 SocketThread.java     # Thread individuel pour chaque client connecté
```
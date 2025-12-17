\# TP 8 : Blockchain et Application Décentralisée (DApp)



\## 📋 Description



Application décentralisée (DApp) développée avec \*\*Flutter\*\* et \*\*Ethereum\*\* utilisant \*\*Truffle\*\* et \*\*Ganache\*\*. L'application permet d'interagir avec un smart contract pour stocker et récupérer un nom d'utilisateur sur la blockchain.



\## 🛠️ Technologies



\- \*\*Flutter\*\* - Interface mobile

\- \*\*Solidity\*\* - Smart contract

\- \*\*Truffle\*\* - Framework de développement

\- \*\*Ganache\*\* - Blockchain locale

\- \*\*Web3dart\*\* - Interaction blockchain/Flutter



\## 🚀 Installation



```bash

\# Cloner le projet

git clone https://github.com/ZinebSaidi12/Blockchain\_TP8.git

cd Blockchain\_TP8



\# Installer les dépendances

npm install

flutter pub get



\# Compiler et déployer le smart contract

truffle compile

truffle migrate



\# Lancer l'application

flutter run

```



\## ⚙️ Configuration



1\. Lancer \*\*Ganache\*\* sur le port 7545

2\. Récupérer une clé privée depuis Ganache

3\. Mettre à jour la clé privée dans `lib/contract\_linking.dart`



\## 🧪 Tests



```bash

truffle test

```



1. To start the backend:
```bash
cd server
npm install
node main.js
```
2. To start the frontend:
```bash
cd client
npm install
npm start
```
Note: Please have the MongoDB ready. You can either install it or use docker.
```bash
# for example for MacOS:
~ % brew services start mongodb-community
# check if it is up and running:
~ % brew services list
# incase error:
~ % brew services restart mongodb-community
```
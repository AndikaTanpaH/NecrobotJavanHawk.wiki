### Getting Started
JavanHawk like a Pokemon Manager, integrated with some Windows Bot (Necrobot Forked, PokeMobBot etc). And support snipe mode, using msniper protocol.

### Download
Download bin code from [Release Page](https://github.com/AndikaTanpaH/NecrobotJavanHawk/releases), at now just support operating system windows (.exe). Maybe later will support mac (.pkg) or linux debian/ubuntu (.deb).

JavanHawk with 2 base code, very recomended to use release after v1.0.0 :+1: 
- [Release v1.0.0++](https://github.com/AndikaTanpaH/NecrobotJavanHawk/releases/download/v1.0.0/JavanHawk-v1.0.0.zip)
- [Release v0.8.20-v0.9.26](https://github.com/AndikaTanpaH/NecrobotJavanHawk/releases/download/v0.8.20/InstallerJavanHawk-v0.8.20.zip) (Old version not maintenance again)

### How to Run
After you [download](https://github.com/AndikaTanpaH/NecrobotJavanHawk/wiki#download), extracted the .zip file. And find JavanHawk.exe click to run it (no need install to your computer). For how to use JavanHawk you can read from this [GUI Menu Information](https://github.com/AndikaTanpaH/NecrobotJavanHawk/wiki/GUI).

Make sure to enable UseWebsocket on necrobot config.json
> "UseWebsocket": true,
>
> "WebSocketPort": 14251,

Note:
> In the JavanHawk, the url on the config page should match the port you configured on bot side (both have the same default).

For snipe dont forget to disable HumanWalkingSnipe on necrobot config.json

### How to Update
For update to latest version download UpdateOnlyJavanHawk-vX.X.X.zip, extract to main directory JavanHawk and run UpdaterJavanHawk-vXXX.exe. "Updater only" mean no need download a full file of JavanHawk, just need download the update main source/patch file.

### Run from source code
Now you can run from source without simple web server, just go folder /app/index.html and open it to your browser (I just maintenance webkit browser like chrome family)

####A. Node.js
1. Install [Node.js](https://nodejs.org/en/download/)
2. Start the node command line
3. Navigate to your NecrobotJavanHawk folder
4. To install enter: ```npm install```
5. To start enter: ```npm start```
6. Will launch electron application

####B. Python
1. Install [Python](https://www.python.org/downloads/)
2. Start command line
3. Navigate to your NecrobotJavanHawk/app folder
4. Type ```python -m SimpleHTTPServer 8000``` 8000 = Port
5. Open Browser and type http://localhost:8000
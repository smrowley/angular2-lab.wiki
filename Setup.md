This setup guide is for installing an IDE for developing angular 2 applications and configuring a quickstart project in preparation for the tech talk lab. The setup will take about 15 minutes.

**Install Node.js**

We will be using using npm (Node Package Manager) to install Angular 2 and other dependencies. It is included with node.js.

http://nodejs.org

Once you have node installed, run the following to verify npm has been installed properly:

```
sudo npm -version
```

If you do not have the latest version, ``3.9.2``, then run the following:

```
sudo npm install -g npm
```

Now, install the <a href="https://www.npmjs.com/package/typescript">Typescript compiler</a> with the following:

```
sudo npm install -g typescript
```

This package is used to compile typescript into javascript.

<br/>
**Install IDE**

Download and install Atom, an open source editor from GitHub:<br/>
https://atom.io/

Once installed, run the following command to install the atom-typescript plugin:
```
sudo apm install atom-typescript
```

Alternatively, you can install Visual Studio Code, which is an open source editor from Microsoft. It has built in support for TypeScript.<br/>
http://code.visualstudio.com/

<br/>
**Project Setup**

Clone the repo to your working directory with the following command:

```
git clone https://github.com/smrowley/angular2-lab.git
```

Once you've done that, cd to angular2-seed, and run the following command to install dependencies. This will download and install dependencies for the project. There will be some warnings which you can ignore. It should only take a couple minutes.

```
sudo npm install
```

Now we need to install some typing dependencies. These dependencies can be found in the project's typings.json file. Particularly, core-js allows typing to be compatible with ecmascript5. Run the following to install them, and you should see the libraries listed as global.

```
sudo npm run typings install
```

Now that all the dependencies are satisfied, we will start the application:
```
sudo npm start
```

Your default browser should pop up with a page saying "My First Angular 2 App".
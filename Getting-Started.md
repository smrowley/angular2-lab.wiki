Take a moment to update and start the quickstart application. Do a git pull from the main directory, and then install any new dependencies with the following command from the angular2-lab/angular2-seed directory:

```
sudo npm install
```

Then go ahead and start with the following:

```
sudo npm start
```

Now, let's look at ``package.json`` to get a better understanding of what ``npm start`` is doing. This is a config file for ``npm`` that lists out the dependencies that we will be using in our app. You will also see a "scripts" attribute that has a "start" attribute. This is what we are invoking with ``npm start``. You'll see that we are concurrently running ``tsc`` with the w option along with starting a lite node server.

``tsc`` is the typescript compiler/transpiler. We are running it in watch mode so that it will transpile our changes real time.
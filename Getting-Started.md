Take a moment to update and start the quickstart application. Do a git pull from the main directory, and then install any new dependencies with the following command from the angular2-lab/angular2-seed directory:

```
sudo npm install
```

Then go ahead and start with the following:

```
sudo npm start
```

<br/>
**package.json**

Now, let's look at ``package.json`` to get a better understanding of what ``npm start`` is doing. This is a config file for ``npm`` that lists out the dependencies that we will be using in our app. ``npm install`` uses this config. You will also see a "scripts" attribute that has a "start" attribute. This is what we are invoking with ``npm start``. You'll see that we are concurrently running ``tsc`` with the w option along with starting a lite node server.

``tsc`` is the typescript compiler/transpiler. We are running it in watch mode so that it will transpile our changes real time.

<br/>
**tsconfig.json**

This config is for the typescript transpiler. This biggest item to note is the ``target`` attribute in ``compilerOptions``. We have it set to es5. This will tell the transpiler to transpile the typescript source to ecmascript5 source.

We can also specify es6, but many browsers don't fully support es6.

**typings.json**
Also, since we are using es5, we've included a typings.json, which is needed for es5-shims for proper transpiling. We installed these with ``sudo npm run typings install`` in the setup.

It's important to note that if we decided to switch to es6, we would have to uninstall these typings, or we'd have dependency conflicts.

<br/>
**Bootstrapping**

There are mainly options for bootstrapping an Angular 2 application. We are using SystemJS. You can see the SystemJS config in ``systemjs.config.js``. You'll notice in the packages variable that we are specifying the app with ``main.js``.

The bootstrapping is done in this file, and we have it defined with ``main.ts``. You'll see that we are bootstrapping our main app component:

```typescript
import { bootstrap }    from '@angular/platform-browser-dynamic';
import { AppComponent } from './app.component';
bootstrap(AppComponent);
```

In our ``index.html``, we're importing our SystemJS config, and importing our Angular 2 application:

```html
<script src="systemjs.config.js"></script>
    <script>
      System.import('app').catch(function(err){ console.error(err); });
    </script>
```
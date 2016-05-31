With Angular 2, we create web apps using components. Components most easily created with TS classes that are annotated with meta data to describe the component behavior. Components can build on top of other components to create more complex ones. The entire angular app is actually a component. The benefit of components is they are modular and reusable. As Angular 2 grows, expect to see libraries of nifty components to use in your application.

**Defining A Component**
Go to ``app/app.component.ts`` in your IDE to see our main component. You will notice the following import statement in the first line:

```typescript
import {Component} from '@angular/core';
```

This statement tells TS to import the Component annotation from the @angular/core dependency that was downloaded into node_modules.

Next, look at the following snippet of code:

```typescript
@Component({
  selector: 'my-app',
  template: '<h1>My First Angular 2 App</h1>'
})
export class AppComponent { }
```

This is how we create a class in TS, and we are using the @Component annotation that we imported. You'll see two attributes of the component: selector and template. The template 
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

This is how we create a class in TS, and we are also using the @Component annotation that we imported on line 1. You'll see two attributes of the component: selector and template. Selector is what we name the component to use within HTML. If you look at index.html, you'll see a <my-app> tag in the body. Angular 2 replaces this with the component markup. The component markup is defined with the template attribute.

**Making A Movie DB App**

It's time to make something useful with our app. Go ahead and change the title in the h1 tag, and save your changes. If you go to your browser, you'll notice the changes have taken affect. We can also add multi line templates with the back tick:

```typescript
template: `<h1>Movie Database</h1>
  <h3>I love popcorn</h3>`
```
<br/>
**Object Oriented Approach**

Let's add a new model object to store details about a movie. We'll create a new file in app/model called ``movie.ts``, and populate it with the following TS code to create a new Movie class.

```typescript
export class Movie {
  id: number;
  name: string;
  year: number;
  desc: string;
  rating: string;
  genre: string;
}
```

You can see that we have three fields defined that each have a type. Now let's use the new Movie class. Go back to ``app.component.ts``, and let's add a field to the component class to store an instance of Movie:

```typescript
movie: Movie;
```

Once you hit save, you'll probably notice a compilation error. Specifically that it doesn't recognize the type Movie. We can import the class with an import statement that specifies the path (omitting the .ts).

```typescript
import {Movie} from './model/movie';
```

Now, we'll want to initialize the movie object, so let's create a constructor in the app component to do it.

```typescript
constructor() {
    this.movie = {
      id: 1,
      name: 'The Martian',
      year: 2015,
      desc: 'A movie about a space pirate.',
      rating: 'PG-13',
      genre: 'Adventure|Drama|Sci-Fi'
    };
  }
```
<br/><br/>
**Templates and Styling**

To display our movie, we could add markup to the component's template attribute, but it would be cleaner to include a separate template file. I provided one for you: ``templates/movie.html``. Inspect this file, and you will see simple html markup. However, you may notice a couple sets of double curly brackets with the properties from our component. These work like expression language with JSF and JSP, interpolating the values from the fields.

Let's go ahead and use this template with our component. Replace the template attribute with the following:

```typescript
templateUrl: 'templates/movie.html'
```

Hit save, and you will notice our page now shows the new template with our movie. However, it looks a little ugly. Let's add some style by including a style sheet I prepared. Add the following attribute to the component:

```typescript
styleUrls: ['styles/movies.css']
```

That should make the app look a little better. The benefit of including styles on components is that you can encapsulate them specifically for the component, as opposed to making them globally available.

We probably want to add a few more movies. For now, let's statically add an array in ``app.component.ts``. Place it below the AppComponent class for now.

```typescript
var MOVIES: Movie[] = [
  {id: 1, name: 'Back To The Future', year: 1985, desc: 'Great Scott!!!', rating: 'PG', genre: 'Adventure|Comedy|Sci-Fi'},
  {id: 2, name: 'The Martian', year: 2015, desc: 'A movie about a space pirate.', rating: 'PG-13', genre: 'Adventure|Drama|Sci-Fi'},
  {id: 3, name: 'The Good, The Bad And The Ugly', year: 1966, desc: 'Clint Eastwood. Wild West. Epic duel.', rating: 'Not Rated', genre: 'Western'},
  {id: 4, name: 'The Notebook', year: 2004, desc: 'For when you did something wrong.', rating: 'PG-13', genre: 'Drama|Romance'},
  {id: 5, name: 'The Shawshank Redemption', year: 1994, desc: 'Same old sh*t, different day.', rating: 'R', genre: 'Crime|Drama'},
  {id: 6, name: 'Iron Man', year: 2008, desc: 'A genius, billionaire, playboy, philanthropist with a bad ass suit.', rating: 'PG-13', genre: 'Action|Adventure|Sci-Fi'},
  {id: 7, name: 'Star Wars', year: 1977, desc: 'Space... and lightsabers!', rating: 'PG', genre: 'Action|Adventure|Fantasy'}
];
```

Now, we want a field in the component to reference our array. We can define it with ``movie: Movie[];``, but it isn't necessary. Instead we can use the following snippet. Typescript is smart enough to infer the type from the assign value.

```typescript
public movies = MOVIES;
```

> Note: You'll notice the ``public`` access modifier for movies. You can also use ``private``, and ``protected``. I tested using the ``private`` modifier, and it still seems to be accessible by the template. I'm not sure if this is by design, or a bug.

<br/><br/>
**Directives**

Directives are the bread and butter of Angular. There are three kinds of directives, and you've already learned one: Components.

* Components - directives with templates and controller functionality.
* Attribute Directives - directives that change the appearance or behavior of elements.
* Structural Directives - directives that manipulate the DOM by adding or removing elements.

Now that we have our movies object array, let's go to the ``movies.html`` template. We'll need a way to iterate through the movies and create and ``<li>`` element for each one. This can be done with the ``nfFor`` attribute. Add the following attribute to the ``<li>`` element:

```html
*ngFor="let movie of movies"
```

The ``ngFor`` attribute is a _structural directive_ that will iterate over an array or list, and create an element for each instance. The ``*``, asterisk leading the attribute tells Angular that you want to include all children of the defined element as part of a master template to replicate.

You'll see the value passed to ``ngFor`` is basically a for-each loop. ``let`` is a reserved keyword in ES6 and TypeScript that is similar to ``var``. The main difference is that ``var`` has a global scope, even if it is defined within a loop. We only want to use the movie variable in our loop, so we use ``let`` instead.

You might also notice that the local variable is named the same as the movie variable in the component. The movie variable defined in the for loop takes precedence.

<br/>
**Pipes**

You've probably been waiting to make use of the search box in the app. We want something that will only show movies that match the name typed in the search box. If you have used Angular 1.x, you are probably familiar with filters. Angular 2 has the same concept, but now they are called Pipes. We'll need to create a pipe for filtering the content from the search. Under the app directory, create a new file called ``search.pipe.ts``.

This will be a new class, so create one with the following:

```typescript
export class SearchPipe {
  
}
```

Now we'll need to make use of some imports, so add these at the top:

```typescript
import {Pipe} from '@angular/core';
import {PipeTransform} from '@angular/core';
import {Movie} from './model/movie';
```

You'll notice that we need two new classes and our Movie class. Go ahead and annotate the class with the @Pipe annotation, giving the pipe a name:

```typescript
@Pipe({
  name: 'searchFilter'
})
```

Now, we want the pipe class to implement PipeTransform.

```typescript
export class SearchPipe implements PipeTransform {
```

You'll see an error in your IDE showing that SearchPipe needs to implement the transform method. So we'll add it. We're going to accept two parameters: an array of movies to filter, and the search value.

```typescript
transform(movies: Movie[], searchValue: string) {

}
```

Now for the filter logic. Array has a filter method that takes in a closure/function as a parameter. So we'll use that, only we can pass an inline lambda/arrow expression to be more convenient.

```typescript
return movies.filter(movie => movie.name.toLowerCase().indexOf(searchValue.toLowerCase()) !== -1);
```

With the lambda, we are basically saying this:

```typescript
function(movie) {
  return movie.name.toLowerCase().indexOf(searchValue.toLowerCase()) !== -1;
}
```

The left side of the arrow is parameter definition of our anonymous function. The right side is the statement inside the function. Typescript is smart enough to know that the parameter named movie is of type Movie based on what the parameter signature of the filter function is.

<br/>
**Events**

We have our pipe class created, so now we want to use it. First, let's add some functionality to the search box. Go to the ``<input>`` element, and add an attribute called ``#movieSearch``. This is basically a shortcut that Angular provides for giving the element the id of movieSearch. Now we want the search button to do something with the input value. We'll need to define an event for this. We'll add an attribute to the button like so:

```html
(click)="searchMovie(movieSearch.value)"
```

This may look a little funky at first. Angular allows you to handle events by defining them as attributes with a parenthesis. Think of the DOM events but without the "on", eg. onclick, onkeyup, onmouseover. This syntax allows us to invoke a function on the component from our markup. You'll see that we are calling the searchMovie function, and passing the input element's value.

Now we need to go back to our component at ``app.component.ts`` and add the function for the event. Let's create a property of the function called searchValue, which will be initialized to an empty string.

```typescript
searchValue: string = '';
```

And now we create a function that the event will invoke.

```typescript
searchMovie(searchValue: string) {
    this.searchValue = searchValue;
  }
```


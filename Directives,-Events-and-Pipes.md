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

> Note: You'll notice the ``public`` access modifier for movies. You can also use ``private``, and ``protected``. These modifiers don't exist in Javascript, so they can only be enforced in Typescript code.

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

We have our pipe class created, so now we want to use it. Go back to the template, ``movie.html``. First, let's add some functionality to the search box. Go to the ``<input>`` element, and add an attribute called ``#movieSearch``. This is basically a shortcut that Angular provides for giving the element the id of movieSearch. Now we want the search button to do something with the input value. We'll need to define an event for this. We'll add an attribute to the button like so:

```html
(click)="onSearchMovie(movieSearch.value)"
```

This may look a little funky at first. Angular allows you to handle events by defining them as attributes by using a parenthesis. Think of the DOM events but without the "on", eg. onclick, onkeyup, onmouseover ([DOM Events](http://www.w3schools.com/jsref/dom_obj_event.asp)). This syntax allows us to invoke a function on the component from our markup. You'll see that we are calling a searchMovie function, and passing the input element's value.

Now we need to go back to our component at ``app.component.ts`` and add the function for the event. Let's create a property of the function called searchValue, which will be initialized to an empty string.

```typescript
searchValue: string = '';
```

And now we create a function that the event will invoke.

```typescript
onSearchMovie(searchValue: string) {
    this.searchValue = searchValue;
  }
```

Go back to the template, specifically to the ``*ngFor`` directive on our ``<li>`` element. We will change it to use our pipe, like this:

```html
*ngFor="let movie of movies|searchFilter:searchValue"
```

Basically, we are piping the movies array to our ``searchFilter`` pipe that we defined. We are also passing our component's ``searchValue`` property as a parameter.

Save everything and see what you get.

Loading...

Something went wrong. Our component doesn't understand what ``searchFilter`` is, so we need to include it somehow. Go back to the component class and let's import the pipe.

```typescript
import {SearchPipe} from './search.pipe';
```

We also need to specify it as part of our component. In the @Component annotation, add the following attribute:

```typescript
pipes: [SearchPipe]
```

This attribute takes an array of pipes, so you can specify as many as you want. Save your changes, and the search feature should be working pretty well now.

<br/>
**Data Binding**

Up to this point, we've used one-way data binding with our curly brackets in the template. What this means is if the properties of the component change, they will also be reflected real-time in our markup. But let's say we want two way data binding on our ``<input>`` element so that we can update our search real-time. We can do this with a couple of attributes on the ``<input>`` element.

```html
[value]="searchValue"
(input)="searchValue=$event.target.value"
```

The first attribute is defined with square brackets. This is an Angular shortcut for referencing a DOM attribute of an element. In this case, we are saying that we want the ``input.value`` to be the same as searchValue property of the component.

The second attribute is a special event for typing input on the input box. This event is triggered whenever the input value changes. We are saying that we want searchValue to equal the value from the event target (input box).

If you hit save, you will now see that typing a movie name in the search box will update results real time. But remembering both of those attributes can be a pain, so Angular has yet another shortcut, using ``ngModel``. You can replace the two attributes with the following:

```html
[(ngModel)]="searchValue"
```

``ngModel`` is a special reserved word for binding form controls to a domain model. You can also use ``ngControl`` for binding radio buttons and check boxes.
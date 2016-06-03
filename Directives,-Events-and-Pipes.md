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

Now that we have our movies object array, let's go to the ``movies.html`` template. We'll need a way to iterate through the movies and create and ``<li>`` element for each one. This can be done with the ``nfFor`` attribute. Add the following attribute to the ``<li>`` element:

```html
*ngFor="let movie of movies"
```

The ``ngFor`` attribute is an Angular directive that will iterate over an array or list, and create an element for each instance. The ``*``, asterisk leading the attribute tells Angular that you want to include all children of the defined element as part of a master template to replicate.

You'll see the value passed to ``ngFor`` is basically a for each loop. ``let`` is a reserved keyword in ES6 and TypeScript that is similar to ``var``. The main difference is that ``var`` has a global scope, even if it is defined within a loop. We only want to use the movie variable in our loop, so we use ``let`` instead.

You might also notice that the local variable is named the same as the movie variable in the component. The movie variable defined in the for loop takes precedence.
When creating applications, we'll often reuse the same data within many of our components. Instead of managing separate sets of data, it makes sense to expose that data through a service. For our application, we have our movies array data that is a perfect candidate for a service.

<br/>
**Creating A Service**

Under the app directory, let's create a new file called ``movie.service.ts``. This service will provide us with all our movie data. In the file, create a new class:

```typescript
import {Injectable} from '@angular/core';

@Injectable()
export class MovieService {
}
```

We need to annotate the class as ``@Injectable``. It's important to note that unlike Java, Typescript needs the annotation parenthesis even if there are no attributes specified. Omitting them can result in an error that is hard to diagnose.

Now, let's add a function in our service to getting the movies. With Typescript, we can even specify a return type of Movie[]!

```typescript
getMovies(): Movie[] {
    return null;
  }
```

To keep the lab simple, we will keep our mock movie data. But let's move it to a separate file for usage. Create a file under the app directory called ``mock-movies.ts``. Now go to AppComponent and cut the var MOVIES snippet out, and paste it in our new file with the keyword ``export`` prepended before the ``var`` keyword. This allows our variable to be publicly accessible. 

The transpiler warns you about Movie not existing, so go ahead and import it.

```typescript
import {Movie} from './model/movie';
```

Let's go back to our service and import our new global MOVIES variable.

```typescript
import {MOVIES} from './mock-movies';
```

Now, instead of returning null in our function, we will simply return the movies array.

Let's go back to AppComponent, and you will notice the transpiler error where MOVIES no longer exists. Let's replace this with just a type declaration for the movies property, like so:

```typescript
movies: Movie[];
```

Now we need to access our MovieService somehow. First, import it:

```typescript
import {MovieService} from './movie.service';
```

Then we could just create a new instance of the service like so:

```typescript
movieService = new MovieService();
```

But anybody who works with me knows I love my dependency injection. And it's actually the preferred way to handle services. So, instead, we will inject it in the constructor, like this:

```typescript
constructor(private movieService: MovieService) {
    
  }
```

But this still won't work. That's because we have to register the service with the Component as a provider by adding the following attribute to the ``@Component`` annotation:

```typescript
providers: [MovieService]
```

The providers array tells Angular to create a new instance of the MovieService when it creates a new AppComponent. The AppComponent can use that service to get heroes and so can every child component of its component tree.

So we still need to assign the movies property from the service. We could easily do this in the constructor, but this is a big design issue. We want to keep complex logic out of our constructor.

Instead, we'll create a separate function for setting the movies property:

```typescript
getMovies() {
  this.movies = this.movieService.getMovies();
}
```

We are able to hook into the component's lifecycle by implementing an interface. Import ``OnInit`` so we can hook into the initialization phase of the component.

```typescript
import { OnInit } from '@angular/core';
```

Now let's have the component implement this interface. You'll see an error saying that AppComponent hasn't properly implemented OnInit. We'll add the interface function, and call our getMovies() function.

```typescript
ngOnInit() {
    this.getMovies();
  }
```

We now have our app working with our service!
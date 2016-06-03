Components can be used within each other to create powerful functionality. In our app, we are going to create a movie detail component for displaying the details of movies.

First, let's add a click event for selecting a movie. Go to the ``templates/movie.html``. We'll add a new click event to the ``<li>`` element and pass in the movie associated with the element.

```html
(click)="onSelectMovie(movie)"
```

Now, let's go back to ``app.component.ts`` and add the onSelectMovie function. We'll repurpose the ``movie`` property and call it selectedMovie. Let's remove the movie assignment from the constructor since we don't want a movie preselected. And now we'll add the onSelectMovie function:

```typescript
onSelectMovie(selectedMovie: Movie) {
    this.selectedMovie = selectedMovie;
  }
```

<br/>
**Creating A New Component**

Now we'll create a new component. Create a file under the app directory called ``movie-detail.component.ts``, and add the following:

```typescript
import {Component} from '@angular/core';

@Component({
  selector: 'movie-detail',
  templateUrl: 'templates/detail.html',
  styleUrls: ['styles/movies.css']
})
export class MovieDetailComponent {
}
```

Now we'll created the ``detail.html`` template under the templates directory. Add the following:

```html
<div *ngIf="movie" class="movielist moviedetail">
    <h2>{{movie.name}} <span class="year">{{movie.year}}</span> details!</h2>
    <div>
      <label>id: </label>{{movie.id}}<br/>
      <label>rating: </label>{{movie.rating}}<br/>
      <label>genre: </label>{{movie.genre}}<br/>
      <label>description: </label>{{movie.desc}}<br/>
      <br/>
    </div>
  </div>
```

You can see the ``<div>`` element has a structural directive, ``*ngIf``, which will only show the div if movie exists. Now we need to add the movie property to the component. Import the Movie class, and add a property.

```typescript
import {Movie} from './model/movie';
```

```typescript
movie: Movie;
```

Now let's go to our movie.html template file so we can add our new detail component. At the bottom of the template, add the following element to reference our component.

```html
<movie-detail [movie]="selectedMovie"></movie-detail>
```

You can see that we used the selector name of our component. We also have an attribute to bind movie with the selectedMovie property from AppComponent. But this won't work just yet, because the binding requires that movie be an input type. We can do that easily by going back to MovieDetailComponent, and annotating the property like so:

```typescript
@Input()
  movie: Movie;
```

We also need to import the @Input annotation:

```typescript
import {Input} from '@angular/core';
```

When you save, you'll notice that clicking on a movie doesn't show the detail. As with the Pipe, AppComponent doesn't know what to do with the ``<movie-detail>`` directive. Go to AppComponent and import our detail component:

```typescript
import {MovieDetailComponent} from './movie-detail.component';
```

Also, we need to specify the child component. Don't forget that it is a directive! So in the @Component annotation, we will specify the following:

```typescript
directives: [MovieDetailComponent]
```

After saving, you should now get movie details when clicking on a movie!
# Component Driven Development
Just as important as the way the application is written, is how to structure and organize the application.  This section covers general conventions for designing and architecting a web application that builds around Web Components and the [App Shell Model](https://developers.google.com/web/fundamentals/architecture/app-shell).

## Project Structure
Setting up our workspace is a good first step for starting any application.  Let's take a look at what makes up a typical directory structure:
```shell
.
├── src
│   ├── app
│   │   ├── app.css
│   │   └── app.js
│   ├── components
│   │   ├── footer
│   │   │   ├── footer.css
│   │   │   ├── footer.js
│   │   │   └── footer.spec.js
│   │   └── header
│   │       ├── images
│   │       │   └── banner.jpg
│   │       ├── header.css
│   │       ├── header.js
│   │       └── header.spec.js
│   ├── pages
│   │   └── home
│   │       ├── home.css
│   │       └── home.js
│   └── services
│       ├── validation.js
│       └── validation.spec.js
│   ├── index.html
│   ├── index.js
│   └── favicon.png
├── .babelrc
├── .editorconfig
├── .eslintrc
├── .gitattributes
├── .gitignore
├── README.md
├── package.json
├── postcss.config.js
├── webpack.config.common.js
├── webpack.config.develop.js
├── webpack.config.prod.js
└── yarn.lock
```

* `/` - at the root of the project are our configuration files i.e. _.eslintrc, _.babelrc_, webpack config
* `src/app/` - main application module
* `src/components/` - resusable UI component modules
* `src/services/` - non UI functions / classes for handling / wrapping backend REST or browser APIs calls, typically not tied to the UI
* `src/pages/` - routable "views" / states, also defined as components (Custom Elements)
* `src/index.html` - main layout of the application, the "app shell"
* `src/index.js` - main entry point into the application, responsible for using `import` to load the app module
* `test/` - integration, E2E tests

## Web Components
The core building blocks of a modern web application, "Web Components" help encapsulate business and rendering logic using a set of complimentary Web APIs (Custom Elements, Shadow DOM, HTML Templates).  

By subclassing the `HTMLElement` base class and combining that with [**lit-html**](https://github.com/Polymer/lit-html), we can create our own reusable HTML tags and glue that to a `class` or `function`.

### Example Component
So let's take a look at one now!  The component belows renders a list of "Todo" items and shows how an event can be setup to add a new "todo" to the list when a button in the template is clicked.

Code for deleting a "todo" is also showcased.

```javascript
import { html, render } from 'lit-html';
import css from './todo-list.css';

class TodoList extends HTMLElement {
  
  constructor() {
    super();

    // our todo "list"
    this.todos = [];

    // setup Shadow DOM
    this.root = this.attachShadow({ mode: 'closed' });
    
    // render the result of this.template() to this.root
    render(this.template(), this.root);
    
    // setup "static" event handlers after initial render
    this.root.getElementById('add-todo').addEventListener('click', this.addTodo.bind(this));
  }

  addTodo() {
    const newTodoValue = this.root.getElementById('todo-input').value;

    if (newTodoValue && newTodoValue !== '') {
      this.todos.push({
        completed: false,
        task: newTodoValue,
        id: this.todos.length,
        created: new Date().getTime()
      });

      // reset the value of our <input> element and then re-render the element
      this.root.getElementById('todo-input').value = '';
      render(this.template(), this.root);
    } else {
      console.warn('invalid input, please try again');
    }
  }

  deleteTodo(todoId) {    
    this.todos = this.todos.filter((todo) => {
      return todo.id !== todoId;
    });

    render(this.template(), this.root);
  }

  renderTodoListItems() {
    return this.todos.map((todo) => {
      return html`
        <li>
          ${todo.task}
              
          <span class="delete-todo">X</span>
        </li>
      `;
    });
  }

  template() {
    return html`
      <style>
        ${css}
      </style>
      
      <div>
        <h3>My Todo List 📝</h3>

        <input id="todo-input" type="text" placeholder="Food Shopping" required/>
        <button id="add-todo">+ Add</button>

        <ol>
          ${ this.renderTodoListItems() }
        </ol>
    
      </div>
    `;
  }
}

customElements.define('todo-list', TodoList);
```

With tools like [**Babel**](https://babeljs.io/), we can safely use all these modern features and let the [Build Pipeline](https://github.com/ProjectEvergreen/project-evergreen/wiki/Build-Pipeline) take care of the rest.

## CSS
Although a lot of attention gets paid to JavaScript, CSS has come a long way too. Although spec work is still ongoing to mature a lot of the developer experience features valued in tools like [**Less**](http://lesscss.org/) and [**Sass**](https://sass-lang.com/),  luckily we have [**PostCSS**](https://postcss.org/) to help us out. 👍

Let's take a look at some modern CSS, as in this example for a `<Card>` component.
```css
/* :host psuedo-selector to scope CSS specifically to an element */
:host {

  /* & lets us nest selectors */
  & .card {
    width: 70%;
    margin: 0 auto 35px;
    max-width: 1024px;
    min-width: 320px;
    border: 2px solid #020202;
    border-radius: 5px;
    padding: 10px;
  }

  /* using CSS Grid within our .wrapper classes */
  & .wrapper {
    display: grid;
    grid-template-columns: repeat(12, [col-start] 1fr);
    grid-gap: 20px;
  }

  & .wrapper > * {
    grid-column: col-start / span 12;
  }

  & .card-header, .card-content {
    text-align: left;
  }

  /* custom media queries */
  & @media (min-width: 500px) {
    .card-header-icon {
      display: none;
    }

    .card {
      border: none;
    }
  }

  & @media (min-width: 700px) {
    .card {
      border: 2px solid #020202;
    }
    
    .card-header-icon {
      display: inline;
      grid-column: col-start / span 2;
      grid-row: 1 / 6;
    }

    .card-header {
      grid-column: col-start 3 / span 10;
      grid-row: 1 / 6;
    }
  }
}
```

## Routing
TODO

## Unit testing
TODO
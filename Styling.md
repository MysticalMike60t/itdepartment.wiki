# Styling System

Colors used In our code:
>```sass
>$main-it-color: #a71624;
>$primary-1-dark: #941723;
>$primary-1: $main-it-color;
>$primary-1-light: #e7c7ca;
>$primary-yellow: #f4e108;
>$primary-2: #5386E4;
>$primary-3: #6F58C9;
>$dark-1: rgb(50,50,50);
>$light-1: rgb(240,240,240);
>$green-1: rgba(64, 197, 121, 0.95);
>$green-1-t: rgba(90, 241, 155, 0.705);
>$green-2: #0b4223;
>$red-1: #D64550;
>$red-2: #ff7e89a2;
>$red-3: #c74953bb;
>$red-4: #571a1f;
>```

# Languages Used
## SASS

I felt that CSS was too plain for this project, so I wrote my code using ***SASS***. SASS is a compiled language, which is compiled into CSS. SASS makes writing CSS way faster and easier to read. It allows you to write less code than if you were using plain CSS.

For Example...
> In index.css (CSS):
> ```css
> body {
>   background: red;
> }
> body > .header {
>   background: green;
> }
> ```

> In index.scss (SASS):
> ```sass
> body {
>   background: red;
>   .header {
>      background: green;
>   }
>}
> ```

That is just the basic syntax of SASS. There is a lot of functionality inside of SASS.

<!--

## Bootstrap

We do not use this in our project at this time.

### How to make a full-width container
>```html
><div class="container-fluid"></div>
>```
### Add padding
>```html
><div class="container-fluid pt-5"></div>
>```
### Buttons
>```html
><button type="button" class="btn">Basic</button>
><button type="button" class="btn btn-primary">Primary</button>
><button type="button" class="btn btn-secondary">Secondary</button>
><button type="button" class="btn btn-success">Success</button>
><button type="button" class="btn btn-info">Info</button>
><button type="button" class="btn btn-warning">Warning</button>
><button type="button" class="btn btn-danger">Danger</button>
><button type="button" class="btn btn-dark">Dark</button>
><button type="button" class="btn btn-light">Light</button>
><button type="button" class="btn btn-link">Link</button>
><button type="button" class="btn btn-outline-primary">Primary</button>
><button type="button" class="btn btn-outline-secondary">Secondary</button>
><button type="button" class="btn btn-outline-success">Success</button>
><button type="button" class="btn btn-outline-info">Info</button>
><button type="button" class="btn btn-outline-warning">Warning</button>
><button type="button" class="btn btn-outline-danger">Danger</button>
><button type="button" class="btn btn-outline-dark">Dark</button>
><button type="button" class="btn btn-outline-light text-dark">Light</button>
><button type="button" class="btn btn-primary btn-lg">Large</button>
><button type="button" class="btn btn-primary btn-sm">Small</button>
><button type="button" class="btn btn-primary active">Active Primary</button>
><button type="button" class="btn btn-primary" disabled>Disabled Primary</button>
>
><div class="d-grid">
>  <button type="button" class="btn btn-primary btn-block">Full-Width Button</button>
></div>
>
><div class="d-grid gap-3">
>  <button type="button" class="btn btn-primary btn-block">Full-Width Button</button>
>  <button type="button" class="btn btn-primary btn-block">Full-Width Button</button>
>  <button type="button" class="btn btn-primary btn-block">Full-Width Button</button>
></div>
>
><button class="btn btn-primary">
>  <span class="spinner-border spinner-border-sm"></span>
></button>
>
><button class="btn btn-primary">
>  <span class="spinner-border spinner-border-sm"></span>
>  Loading..
></button>
>
><button class="btn btn-primary" disabled>
>  <span class="spinner-border spinner-border-sm"></span>
>  Loading..
></button>
>
><button class="btn btn-primary" disabled>
>  <span class="spinner-grow spinner-grow-sm"></span>
>  Loading..
></button>
>```
### Badges
>```html
><h1>Example heading <span class="badge bg-secondary">New</span></h1>
>
><span class="badge bg-primary">Primary</span>
><span class="badge bg-secondary">Secondary</span>
><span class="badge bg-success">Success</span>
><span class="badge bg-danger">Danger</span>
><span class="badge bg-warning">Warning</span>
><span class="badge bg-info">Info</span>
><span class="badge bg-light">Light</span>
><span class="badge bg-dark">Dark</span>
><span class="badge rounded-pill bg-primary">Primary</span>
><span class="badge rounded-pill bg-secondary">Secondary</span>
><span class="badge rounded-pill bg-success">Success</span>
><span class="badge rounded-pill bg-danger">Danger</span>
><span class="badge rounded-pill bg-warning">Warning</span>
><span class="badge rounded-pill bg-info">Info</span>
><span class="badge rounded-pill bg-light">Light</span>
><span class="badge rounded-pill bg-dark">Dark</span>
>
><button type="button" class="btn btn-primary">
>  Messages <span class="badge bg-danger">4</span>
></button>
>```

-->
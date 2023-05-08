# 

# Packages

### Install all packages used in this project
>```cmd
>npm i react-router-dom jquery sass firebase @mui/material @emotion/react @emotion/styled
>```

## react-router-dom
![React Router Dom Logo](https://reactrouter.com/_brand/react-router-stacked-color-inverted.png)
>```cmd
>npm i react-router-dom
>```
### Imports
>```js
>import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
>```

### Basic Structure
>```html
><Router>
>   <Routes path="/">
>      <Route path="home" element={<HomeElement />} />
>   </Routes>
></Router>
>```

### Other Common Imports
>```js
>import { Link, Navigate } from "react-router-dom"; 
>```
#### Link
>```html
><Link to="/pathname">Link Text</Link>
>```
#### Navigate
>```js
>const navigate = Navigate();
>navigate("/");
>```

### Links
Their site : [reactrouter.com](https://reactrouter.com)

## jquery
![jQuery Logo](https://avatars.githubusercontent.com/u/70142?s=280&v=4)
>```cmd
>npm i jquery
>```

### Imports
>```js
>import $ from "jquery";
>```
### Basic Start
>```js
>$(document).ready(function(){
>   // Code here
>})
>```

### Links
Their site : [jquery.com](https://jquery.com)

## sass
![SASS Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/9/96/Sass_Logo_Color.svg/640px-Sass_Logo_Color.svg.png)
>```cmd
>npm i sass
>```

### How to use
>Make file with ".scss" at the end
>```
>index.scss
>```

### Links
Their site : [SASS](https://sass-lang.com)

## firebase
![Firebase Logo](https://cdn.dribbble.com/users/528264/screenshots/3140440/media/5f34fd1aa2ebfaf2cd548bafeb021c8f.png?compress=1&resize=400x300&vertical=top)
>```cmd
>npm i firebase
>```
### How to initiate
#### Install Firebase CLI
>```cmd
>npm i -g firebase-tools
>```
#### Login Through Firebase CLI
>```cmd
>firebase login
>```

#### Initialize Firebase Project Inside of current directory
>```cmd
>firebase init
>```

### Links
Their site : [firebase](https://firebase.google.com)

## mui
![MUI Logo](https://seeklogo.com/images/M/mui-logo-56F171E991-seeklogo.com.png)
>```cmd
>npm i @mui/material @emotion/react @emotion/styled
>```

### Links
Their site : [mui.com](https://mui.com)
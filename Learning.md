# Getting Started
Make sure to complete [Development Environment Setup](https://github.com/Monash-FIT3170/2025W1-Beastly-Brawl-Showdown/wiki/Development-Environment-Setup) to have the proper setup.
# Learning the Tech Stack
## Overview
To ensure that you understand the technology stack consisting of primarily:
- [React](https://react.dev/)
- [Meteor](https://www.meteor.com/)
- [ECMAScript](https://ecma-international.org/technical-committees/tc39/)
	- [TypeSript](https://www.typescriptlang.org/)
## Tutorial
> The following is adapted from: https://docs.meteor.com/tutorials/react/
### 1.0: Creating the app

#### 1.1: Navigate to Project
Make a folder where you wish for the project to exist (somwhere inside the VM that **IS NOT** `home` or `root`)
```sh
cd <project parent path>
mkdir <project name>
```

#### 1.2: Create Meteor Project 
The easiest way to setup Meteor with React is by using the command `meteor create` with the option `--react` and your project name (you can also omit the `--react` option since it is the default):
```sh
meteor create simple-todos-react
```
Meteor will create all the necessary files for you.

The files located in the `client` directory are setting up your client side (web), you can see for example `client/main.jsx` where Meteor is rendering your App main component into the HTML.

Also, check the `server` directory where Meteor is setting up the server side (Node.js), you can see the `server/main.js` is initializing your MongoDB database with some data. You don't need to install MongoDB as Meteor provides an embedded version of it ready for you to use.

You can now run your Meteor app using:
```sh
meteor run
```
Don't worry, Meteor will keep your app in sync with all your changes from now on.

Your React code will be located inside the `imports/ui` directory, and `App.jsx` file is the root component of your React To-do app.

Take a quick look at all the files created by Meteor, you don't need to understand them now but it's good to know where they are.

#### 1.3: Create Task Component
You will make your first change now. Create a new file called `Task.jsx` in your `ui` folder.

This file will export a React component called `Task` that will represent one task in your To-Do list.
> `imports/ui/Task.jsx`
```tsx
import React from "react";

export const Task = ({ task }) => {
  return <li>{task.text}</li>;
};
```

As this component will be inside a list you are returning a `li` element.

#### 1.4: Create Sample Tasks
As you are not connecting to your server and your database yet let's define some sample data which will be used shortly to render a list of tasks. It will be an array, and you can call it `tasks`.
> `imports/ui/App.jsx`
```tsx
import React from 'react';

const tasks = [
  {_id: 1, text: 'First Task'},
  {_id: 2, text: 'Second Task'},
  {_id: 3, text: 'Third Task'},
];

export const App = () => ...
```

### 2.0: STEP 2
### 3.0: STEP 3..
# Using Git
## Overview
Proper usage of Git is required and will be enforced. To ensure compliance, complete the following.
## Tutorial
### 1.0: STEP 1
### 2.0: STEP 2
### 3.0: STEP 3..
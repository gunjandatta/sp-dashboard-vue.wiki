# Create Project

We will be using [Node Package Manage](https://www.npmjs.com/) to manage our libraries.

### Create the project

Create the project folder, and navigate to it in your console. Below is the command to create the project. We will use "--y" to auto-select the default options.

```
npm init --y
```

#### Example

[[https://github.com/gunjandatta/sp-dashboard-vue/blob/master/images/createProject.png|alt=create project]]

### Download Libraries

Open the project in VS Code. Press ctrl+` to display the terminal, which will be used to install the libraries using npm.

#### Required for Application

- [DataTables](https://datatables.net/) - A plugin for tables.
  - [jquery](https://jquery.com/) - Required for the datatables.net library.
  - [Bootstrap 4 Plugin](https://datatables.net/examples/styling/bootstrap4) - Styles the table using Bootstrap classes.
- [gd-sprest-bs](https://github.com/gunjandatta/gd-sprest-bs) - The [gd-sprest-bs](https://gunjandatta.github.io/extras/bs) library is used to interact with the SharePoint REST API and provide Bootstrap components designed for SharePoint.
  - [gd-sprest-bs-vue](https://github.com/gunjandatta/gd-sprest-bs-vue) - The [gd-sprest-bs-vue](https://github.com/gunjandatta/gd-sprest-bs-vue) VueJS components.
- [VueJS](https://vuejs.org/) - JavaScript framework we will be using to build this application.
  - [Vue Router](https://router.vuejs.org/) - The official router for VueJS.
  - [Vuex](https://vuex.vuejs.org/) - A state management pattern for VueJS.

```
npm i --save datatables.net datatables.net-bs4 jquery gd-sprest-bs gd-sprest-bs-vue vue vue-router vuex
```
_The 'i' is for "install"_
_The '--save' will update the package.json file's "dependencies" property._

[[https://github.com/gunjandatta/sp-dashboard-vue/blob/master/images/installLibs.png|alt=install libs]]

#### Required for Packaging Solution

We will be using [webpack](https://webpack.js.org/) and [babel](https://babeljs.io/) to compile and bundle the solution.

```
npm i --save-dev @babel/core @babel/preset-env webpack webpack-cli webpack-dev-server ts-loader babel-loader vue-loader vue-template-compiler style-loader css-loader sass-loader node-sass
```
_The '--save-dev' will update the package.json file's "devDependencies" property._

##### Babel

Babel is used to compile the code into javascript. We will utilize the environment preset to ensure the solution will work in the current browser standards.

```
npm i --save-dev @babel/core @babel/preset-env
```

##### Webpack

Webpack is used to bundle the assets into a single file. We will use plugins to pass the files to babel through the webpack configuration file, created in the next step.

```
npm i --save-dev webpack webpack-cli webpack-dev-server ts-loader babel-loader vue-loader vue-template-compiler
```

##### SASS

As an option, you can bundle CSS or SASS. We will use plugins to pass the files defined in the webpack configuration file, created in the next step.

```
npm i --save-dev style-loader css-loader sass-loader node-sass
```

[[https://github.com/gunjandatta/sp-dashboard-vue/blob/master/images/installDevLibs.png|alt=install dev libs]]

### [[Next Step|Step 2]]
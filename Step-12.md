### [[Previous Step|Step 11]]

# Demo

### Build the Solution
Run `npm run build` to build the `vue-demo-app.js` output file.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/build-solution.png|alt=build solution]]

### Copy the Assets
Access the SharePoint site, based on our configuration we will go to the `/sites/dev` site collection. Access the `Site Assets` library, and create a `sp-dashboard-vue` folder. Copy the files to this folder.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/copy-assets.png|alt=copy assets]]

_Note - The size of the dev build will be MUCH larger then the production build. The minified version is ~1.79MB._

### Create the Dashboard Page
Access the "Pages" library and add a new "Web Part Page". Store it in the "Site Assets" library, and use the "Move To" function to place it under the sp-dashboard-vue folder. We will need this added prior to installing the solution.

### Deploy the Solution
Ensure you are in `Classic Mode`, if you are testing this in a SharePoint Online environment.

Press `F-12` to access the browser's developer tools, and access the `Console` tab. First we will reference the library, next we will install the core library and finally add the list.

1. `var s = document.createElement("script"); s.src = "/sites/dev/siteassets/sp-dashboard-vue/sp-dashboard-vue.js"; document.head.appendChild(s);`
2. `SPDashboard.Configuration.install();`
3. `SPDashboard.Configuration.addToPage("/sites/dev/siteassets/sp-dashboard-vue/dashboard.aspx");`

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/install.png|alt=install]]

### Demo

#### Create an Item
Type in `VueDemo.RibbonLink.install()` to install the ribbon link.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/ribbon-link-install.png|alt=ribbon link install]]

Refresh the page and you will see the ribbon link in the top bar.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/ribbon-link.png|alt=ribbon link]]

Clicking on the ribbon link will display the app in a modal dialog.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/ribbon-link-dialog.png|alt=ribbon link dialog]]

#### View Dashboard
Type in `VueJSDemo.Configuration.WebPart.install()` to install the webpart.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/wp-install.png|alt=install webpart]]

Access the `Site Pages` library, and create a new webpart page. Edit the page and add the `VueJS Demo App` webpart in the `Apps (Custom)` group to the page.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/wp-add.png|alt=add webpart]]

Save the page to view the app.

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/wp.png|alt=webpart]]

### Uninstall the Solution
To uninstall the solution, run the following commands in the console browser:

1. `VueJSDemo.Configuration.CoreLib.uninstall()`
2. `VueJSDemo.Configuration.List.uninstall()`
3. `VueJSDemo.Configuration.RibbonLink.uninstall()`
4. `VueJSDemo.Configuration.WebPart.uninstall()`

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/uninstall.png|alt=uninstall]]

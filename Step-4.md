### [[Previous Step|Step 3]]

# SharePoint Assets

### Content Editor Reference File (./assets/index.html)

We will be using the SharePoint Content Editor webpart to display the solution. Below is the index.html file that will be referenced.

```html
<!-- The element to render the solution to -->
<div id="sp-dashboard-vue" class="bs"></div>

<!-- Reference the solution script -->
<script src="./sp-dashboard-vue.js"></script>
```

The `id` and `src` properties must match the project `name` property defined in `package.json`.

### Global Strings (./src/strings.ts)

Any static values will be stored here. This will allow for simpler reuse of the solution.

```ts
/**
 * Global Constants
 */
export default {
    AppElementId: "sp-dashboard",
    GlobalVariable: "SPDashboard",
    Lists: {
        Main: "Dashboard"
    },
    ProjectName: "SP Dashboard",
    ProjectDescription: "Created using the gd-sprest-bs-vue library.",
    SolutionUrl: "/sites/dev/siteassets/sp-dashboard-vue/index.html"
}
```

### [[Next Step|Step 5]]
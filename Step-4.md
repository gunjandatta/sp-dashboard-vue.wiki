### [[Previous Step|Step 3]]

# SharePoint Assets

### Content Editor Reference File (assets/index.html)

We will be using the SharePoint Content Editor webpart to display the solution. Below is the index.html file that will be referenced.

```html
<!-- The element to render the solution to -->
<div id="sp-dashboard-vue" class="bs"></div>

<!-- Reference the solution script -->
<script src="./sp-dashboard-vue.js"></script>
```

The `id` and `src` properties must match the project `name` property defined in `package.json`.

### [[Next Step|Step 5]]
### [[Previous Step|Step 5]]

# Router

This application will display a dashboard and an item form. We will configure these views with Vue components.

## Views

### Dashboard (./src/views/dashboard.vue)

```vue
<template>
  <div class="dashboard">
    <div class="row">
      <div class="col">
        <Navigation />
      </div>
    </div>
    <div class="row">
      <div class="col">
        <TableFilter />
      </div>
    </div>
    <div class="row">
      <div class="col">
        <DataTable />
      </div>
    </div>
  </div>
</template>

<script>
import DataTable from "../components/table.vue";
import TableFilter from "../components/filter.vue";
import Navigation from "../components/navigation.vue";
export default {
  components: { DataTable, Navigation, TableFilter }
}
</script>
```

#### Components

We will create components for the dashboard, but implement them in a later step.

##### Navigation (./src/components/navigation.vue)

```vue
<template>
  <div>
    Navigation
  </div>
</template>

<script>
export default {};
</script>
```

##### Filter (./src/components/filter.vue)

```vue
<template>
  <div>
    Filter
  </div>
</template>

<script>
export default {};
</script>
```

##### Table (./src/components/table.vue)

```vue
<template>
  <div>
    Table
  </div>
</template>

<script>
export default {};
</script>
```

### Item (./src/views/item.vue)

```vue
<template>
  <div>
    <ItemForm />
  </div>
</template>

<script>
import ItemForm from "../components/itemForm.vue";
export default {
  components: { ItemForm }
};
</script>
```

#### Components

We will create components for the dashboard, but implement them in a later step.

##### Item Form (./src/components/itemForm.vue)

```vue
<template>
  <div>
    Item Form
  </div>
</template>

<script>
export default {};
</script>
```

### Router (./src/router.ts)

```ts
import Vue from "vue";
import VueRouter from "vue-router";
import Dashboard from "./views/dashboard.vue"
import Item from "./views/item.vue";

// Available Views
export const Views = {
    Home: () => { router.push("/"); },
    Item: (id) => { router.push({ name: "item", params: { id } }); }
}

// Use the router
Vue.use(VueRouter);

// Create the router
const router = new VueRouter({
    routes: [
        { name: "home", path: "/", component: Dashboard },
        { name: "item", path: "/item:id", component: Item }
    ]
});
export default router;
```

#### Main Source (./src/index.ts)

Now that the router has been defined, we need to reference it. Simply import it, and add it to the Vue initialization.

```ts
import Vue from "vue";
import App from "./app.vue";
import router from "./router";

// Render the app
new Vue({
    router,
    el: "#sp-dashboard-vue",
    render: h => h(App)
});
```

#### App Template (./src/app.vue)

The app template will need to be updated to render the router views.

```vue
<template>
  <div class="bs">
    <router-view></router-view>
  </div>
</template>

<script>
export default {};
</script>
```

#### Dev Server

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/blankApp.png|alt=blank app]]

### [[Next Step|Step 7]]
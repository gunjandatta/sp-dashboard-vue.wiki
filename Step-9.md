### [[Previous Step|Step 8]]

# Filter

### Template (./src/components/filter.vue)

```vue
<template>
  <div class="card">
    <div class="card-body">
      <CheckboxGroup v-bind="cbProps" />
    </div>
  </div>
</template>

<script src="./filter.ts"></script>
```

### Source Code (./src/components/filter.ts)

- Filter Text
  - We will define a computed property for the filter text to reference the value from the store
  - An onChange method will be defined to update the filterText property in the store

```ts
import Vue from "vue";
import { Components } from "gd-sprest-bs";
import { CheckboxGroup, Navbar } from "gd-sprest-bs-vue";

export default Vue.extend({
    components: { CheckboxGroup, Navbar },
    computed: {
        filterText() { return this.$store.state.filterText; }
    },
    data() {
        return {
            cbProps: {
                isInline: true,
                items: [
                    { label: "Draft" },
                    { label: "Submitted" },
                    { label: "Rejected" },
                    { label: "Pending Approval" },
                    { label: "Approved" },
                    { label: "Archived" }
                ],
                onChange: (item: Components.ICheckboxGroupItem) => {
                    // Update the filter text
                    this.$store.commit("setFilter", item ? item.label : "");
                },
                type: Components.CheckboxGroupTypes.Switch,
                value: "filterText"
            } as Components.ICheckboxGroupProps
        }
    }
});
```

### Dev Server

[[https://github.com/gunjandatta/sp-dashboard-vue/wiki/images/filter.png|alt=filter]]

### [[Next Step|Step 10]]
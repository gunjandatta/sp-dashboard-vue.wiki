### [[Previous Step|Step 8]]

# Filter

```ts
import { Helper, SPTypes } from "gd-sprest";
import Cfg from "./strings";

/**
 * Configuration
 */
export const Configuration = {
    // Register the library w/ SP SOD (SharePoint Script-on-Demand)
    CoreLib: Helper.SPConfig({
        CustomActionCfg: {
            Web: [{
                Name: "vue-app-lib",
                Title: "VueJS Demo App Library",
                Description: "Registers the demo VueJS app library with SP.SOD.",
                Location: "ScriptLink",
                Sequence: 10000,
                ScriptBlock: "SP.SOD.registerSod('vue-demo-app', '/sites/demo/vuejs/vue-demo-app.js');"
            }]
        }
    }),

```

### [[Next Step|Step 10]]
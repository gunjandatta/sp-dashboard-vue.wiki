### [[Previous Step|Step 5]]

# Router
Now that we have our dev environment setup and configured, we will create vue templates to separate the various components that make up the application.

### App Template (./src/app.vue)
We will update the app template to separate the current header/main/footer elements to be their own template/component.

```vue
<template>
    <div class="bs">
        <Header />
        <Main />
        <Footer />
    </div>
</template>

<script>
import Footer from "./components/footer.vue";
import Header from "./components/header.vue";
import Main from "./components/main.vue";
export default {
    components: {
        Footer, Header, Main
    }
}
</script>
```

### [[Next Step|Step 7]]
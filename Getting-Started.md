### HTML

Include path of ckeditor in `index.html` page

```js
<script src="//cdn.ckeditor.com/4.6.2/full/ckeditor.js"></script>
```

or 

```js
<script src="/path/to/ckeditor.js"></script>
```

### .vue Component 

```vue
<template>
  <div class="app">
    <ckeditor v-model="content" :config="config"></ckeditor>
  </div>
</template>

<script>
import Ckeditor from 'vue-ckeditor2'

export default {
  data () {
    return {
      content: '',
      config: {
        toolbar: [
          [ 'Bold', 'Italic', 'Underline', 'Strike', 'Subscript', 'Superscript' ]
        ],
        height: 300
      }
    }
  },
  components: { Ckeditor }
}
</script>
```
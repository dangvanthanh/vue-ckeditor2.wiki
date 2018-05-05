## Configuration multiple plugins with `extraPlugins`

In `vue-ckeditor2` if you want to add more plugins. The first you download your plugin you want to integrate. Below I use [Image2](https://ckeditor.com/cke4/addon/image2) plugin and [Autogrow](https://ckeditor.com/cke4/addon/autogrow) plugin then adding with `extraPlugins`

```vue
<template>
  <div>
    <ckeditor :config="config" v-model="content"></ckeditor>
  </div>
</template>

<script>
import Ckeditor from 'vue-ckeditor2'

export default {
  components: { Ckeditor },
  data: () => {
    content: 'Hello',
    config: {
      toolbar: [
        ['Bold', 'Italic', 'Underline', 'Strike', 'Subscript', 'Superscript', 'Image']
      ],
      height: 300,
      extraPlugins: 'image2,autogrow',
      autoGrow_minHeight: 200,
      autoGrow_maxHeight: 600
    }
  }
}

</script>
```

Demo: http://vue-ckeditor2.surge.sh/
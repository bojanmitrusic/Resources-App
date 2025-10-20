<template>
    <the-header></the-header>
    <the-resource :resources=" storedData" @add="onAdd" @delete="onDelete" ></the-resource>
</template>

<script>
import TheResource from "./components/learning-resource/TheResource";
import TheHeader from './components/layouts/TheHeader.vue'
export default {
  components: { TheResource,TheHeader },
  data() {
    return {
      storedData: [
        { id: 'official-guide', title: 'Official Guide', description: 'Learning Vue', link: 'https://vuejs.org' },
        { id: 'google', title: 'Google', description: 'Search engine', link: 'https://www.google.com' },
      ],
    }
  },
  methods: {
    onAdd(payload) {
      const newResource ={
        id:String(Date.now()) ,
        title: payload.title,
        description: payload.description,
        link: payload.link,
      };
      this.storedData.push(newResource);
    },
    onDelete(id) {
      this.storedData=this.storedData.filter(item => item.id !== id);
    }
  },
}
</script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

* {
  box-sizing: border-box;
}

html {
  font-family: 'Roboto', sans-serif;
}

body {
  margin: 0;
}
</style>

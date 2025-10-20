<template>
  <base-card>
    <base-button @click="setSelectedTab('stored-resource')" >Stored Resource</base-button>
    <base-button @click="setSelectedTab('add-resource')">Add Resource</base-button>
  </base-card>

  <stored-resource
    v-if="selectedTab==='stored-resource'"
    :resources="resources"
    @delete="this.$emit('delete',$event)"

  ></stored-resource>
  <add-resource
    v-else
    @add="$emit('add',$event)"
  ></add-resource>

</template>
<script>
import StoredResource from './StoredResource.vue';
import AddResource from './AddResource.vue';

export default {
  props:['resources'],
  emits: ['add','delete'],
  components:{StoredResource, AddResource},
  data(){
    return {
      selectedTab:"stored-resource",

    }
  },
  methods:{
    setSelectedTab(tab){
      this.selectedTab = tab
    }
  }
}
</script>
<style scoped>

</style>
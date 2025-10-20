<template>
  <base-card>
    <form @submit.prevent="submit">
      <div class="form-control">
      <label for="title">Insert title:</label>
      <input type="text" id="title" name="title" v-model.trim="title"/>
      </div>
      <div>
      <label for="description">Insert description:</label>
      <textarea  id="description" name="description" rows="3" v-model.trim="description"></textarea>
      </div>
      <div>
        <label for="link">Insert link:</label>
        <input type="url" id="link" name="link" v-model.trim="link"/>
      </div>
      <div>
        <base-button type="submit">Add Resource</base-button>
      </div>
    </form>
  </base-card>
</template>
<script>
export default {
  emits:['add'],
  data(){
    return{
      title:'',
      description:'',
      link:'',
    }
  },
  methods:{
    submit(){
      this.$emit('add',{
        title:this.title,
        description:this.description,
        link:this.link,
      })
      this.title = "";
      this.description = "";
      this.link = "";

      if(!this.title || !this.description || !this.link){
        alert("Please enter all the required fields")
      }
    }
  }
}
</script>


<style scoped>
label {
  font-weight: bold;
  display: block;
  margin-bottom: 0.5rem;
}

input,
textarea {
  display: block;
  width: 100%;
  font: inherit;
  padding: 0.15rem;
  border: 1px solid #ccc;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #3a0061;
  background-color: #f7ebff;
}

.form-control {
  margin: 1rem 0;
}
</style>
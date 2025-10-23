<script>
export default {
  data() {
    return {
      title: '',
      description: ''
    }
  },
  methods: {
    submitForm() {
      if (!this.title.trim()) return
      this.$emit('add-movie', {
        title: this.title,
        description: this.description || 'No description available',
        watched: false
      })
      this.title = ''
      this.description = ''
    }
  }
}
</script>

<template>
  <center>
  <form @submit.prevent="submitForm" class="d-flex gap-2">

    <input
      v-model="title"
      class="form-control"
      placeholder="Enter movie title"
    />
    <input
      v-model="description"
      class="form-control"
      placeholder="Enter short description"
    />
    <button class="btn btn-primary">Add</button>

  </form>
  </center>
</template>

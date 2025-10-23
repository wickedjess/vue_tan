<script>
export default {
  props: ['movie'],
  methods: {
    toggle() {
      this.$emit('toggle')
    },
    deleteMovie() {
      this.$emit('delete')
    }
  }
}
</script>

<template>
  <li
    class="list-group-item d-flex justify-content-between align-items-start"
    :class="{ 'list-group-item-success': movie.watched }"
  >
    <div class="ms-2 me-auto">
      <div
        class="fw-bold"
        :class="{ 'text-decoration-line-through': movie.watched }"
        @click="toggle"
        style="cursor:pointer;"
      >
        {{ movie.title }}
      </div>
      <small>{{ movie.description }}</small>
    </div>
    <button @click="deleteMovie" class="btn btn-danger btn-sm">X</button>
  </li>
</template>

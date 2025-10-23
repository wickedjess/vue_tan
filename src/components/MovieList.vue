<script setup>
import { ref, onMounted } from 'vue'
import MovieForm from './MovieForm.vue'
import MovieItem from './MovieItem.vue'

const movies = ref([])

onMounted(() => {
  const saved = localStorage.getItem('movies')
  movies.value = saved ? JSON.parse(saved) : []

  fetch('https://jsonplaceholder.typicode.com/posts?_limit=5')
    .then(res => res.json())
    .then(data => {
      if (movies.value.length === 0) {
        data.forEach(movie => {
          movies.value.push({
            title: movie.title,
            description: movie.body,
            watched: false
          })
        })
        saveMovies()
      }
    })
})

function addMovie(movie) {
  movies.value.push(movie)
  saveMovies()
}

function deleteMovie(index) {
  movies.value.splice(index, 1)
  saveMovies()
}

function toggleWatched(index) {
  movies.value[index].watched = !movies.value[index].watched
  saveMovies()
}

function clearAll() {
  if (confirm('Are you sure you want to clear all movies?')) {
    movies.value = []
    saveMovies()
  }
}

function saveMovies() {
  localStorage.setItem('movies', JSON.stringify(movies.value))
}
</script>

<template>
  <MovieForm @add-movie="addMovie" />

  <div class="d-flex justify-content-end mt-3">
    <button class="btn btn-outline-danger btn-sm" @click="clearAll">Clear All</button>
  </div>

  <ul class="list-group mt-4">
    <MovieItem
      v-for="(movie, index) in movies"
      :key="index"
      :movie="movie"
      @delete="deleteMovie(index)"
      @toggle="toggleWatched(index)"
    />
  </ul>
</template>

<template>
  <div class="container">
    <h1>Demo App</h1>
    <p>Backend says: {{ message }}</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const message = ref('Loading...')

onMounted(async () => {
  try {
    const res = await fetch('/api/hello')
    const data = await res.json()
    message.value = data.message
  } catch {
    message.value = 'Failed to fetch from backend'
  }
})
</script>

<style>
.container {
  max-width: 600px;
  margin: 100px auto;
  text-align: center;
  font-family: sans-serif;
}
h1 { color: #42b883; }
</style>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const handleLoginSuccess = () => {
  router.push('/menu')
}
</script>

<template>
  <div class="app-container">
    <RouterView />
  </div>
</template>


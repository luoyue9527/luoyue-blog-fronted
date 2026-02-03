<script setup>
import Navbar from './components/Navbar.vue'  
</script>

<template>
  <Navbar />
  <main>
    <router-view />
  </main>
</template>

<style  scoped>
main {
  margin-top: 80px; /* 为固定导航栏留出空间 */
}
</style>
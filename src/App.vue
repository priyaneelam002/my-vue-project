<template>
  <div>
    <nav class="bg-white text-blue-800 p-4 flex justify-between">
      <h1 class="font-bold text-2xl">🌈 Artora</h1>
      <div class="space-x-4">
                <router-link to="/" class="hover:underline font-bold text-1.5xl">Home</router-link>
        <router-link to="/login" class="hover:underline font-bold text-1.5xl">Login</router-link>
        <router-link to="/register" class="hover:underline font-bold text-1.5xl">Register</router-link>
      </div>
    </nav>
    <router-view></router-view>
  </div>
</template>

<script setup>
</script>

<template>
  <div class="relative h-screen flex items-center justify-center bg-gradient-to-br from-pink-100 via-yellow-200 to-green-100">

    <div class="bg-white p-8 rounded-2xl shadow-md w-full max-w-sm">
    <h2 class ="text-2xl font-extrabold text-gray-900 mb-6 text-center">Login</h2>
    <form @submit.prevent="Login" class="space-y-4">
      <div>
      <input type="email" placeholder="Enter Email" v-model="email"
      class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-300"
      />
      </div>

      <div>
      <input type="password" placeholder="Enter Password" v-model="password"
      class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-300"
      />
      </div>

      <button type="submit" class="w-full bg-indigo-500 text-white py-2 rounded-lg hover:bg-indigo-600 transition duration-300 font-semibold">Login</button>
    </form>
    <p v-if="message" class="text-center text-sm mt-4 text-blue-700">{{ message }}</p>

    <div class="text-center mt-4 text-sm">
      <a href="#" class="text-blue-700 hover:underline">Forgot Password</a>
    </div>

    <div class="text-center mt-4 text-sm">
    <p>Don't have an account? <a href="#" class="text-blue-700 hover:underline">Sign Up</a></p>
    </div>


    </div>
    </div>
</template>

<script setup>
defineOptions({ name: 'LoginForm' });

import { ref } from 'vue';

const email = ref('');
const password = ref('');
const message = ref('');

const Login = () => {
  if (email.value && password.value) {
    message.value = 'Login Successful';
  } else {
    message.value = 'Invalid Credentials';
  }
};
</script>

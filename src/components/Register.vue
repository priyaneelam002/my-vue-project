<template>
  <div class="relative h-screen flex items-center justify-center bg-gradient-to-br from-pink-100 via-yellow-200 to-green-100">
    <div class="bg-white p-8 rounded-2xl shadow-md w-full max-w-sm">
      <h2 class="text-2xl font-extrabold text-gray-900 mb-6 text-center">Register</h2>
      <form @submit.prevent="Register" class="space-y-4">
        <div>
          <input type="text" placeholder="Enter Name" v-model="name" class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-300"/>
        </div>

        <div>
          <input type="email" placeholder="Enter Email" v-model="email" class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-300"/>
        </div>

        <div>
          <input type="password" placeholder="Enter Password" v-model="password" class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-300"/>
        </div>

        <div>
          <input type="password" placeholder="Confirm Password" v-model="confirmPassword" class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-300"/>
        </div>

        <div>
          <button type="submit" class="w-full bg-indigo-500 text-white py-2 rounded-lg hover:bg-indigo-600 transition duration-300 font-semibold">Register</button>
        </div>
      </form>

      <p class="text-center mt-4 text-sm">Already have an account? <a href="#" class="text-blue-700 hover:underline">Login</a></p>

      <p v-if="message" class="text-center text-sm mt-4 text-blue-700">{{ message }}</p>
    </div>
  </div>
</template>

<script setup>
defineOptions({ name: 'RegisterForm' });

import { ref } from 'vue';

const name = ref('');
const email = ref('');
const password = ref('');
const confirmPassword = ref('');
const message = ref('');

const Register = () => {
  if (name.value && email.value && password.value&& confirmPassword.value) {
    message.value = "Registration successful!";
  } else {
    message.value = "Please fill in all fields";
  }
};
</script>

<template>
  <div class="min-h-screen bg-black text-yellow-300 flex flex-col justify-center items-center text-center p-8 animate-fade-in">
    <h1 class="text-3xl md:text-5xl
 font-extrabold text-yellow-400 mb-4 animate-bounce-slow">🌅 Goodbye, Healthy Soul!</h1>
    <p class="max-w-2xl text-yellow-200 text-lg mb-6">
      You’ve reached the end of your wellness journey for now — but remember, 
      every ending is the start of a stronger beginning. 🌻<br>
      Stay consistent, stay kind to yourself, and keep growing!
    </p>

    <div class="mt-6 flex flex-col sm:flex-row gap-4">
      <NuxtLink 
        to="/" 
        class="bg-yellow-500 text-black px-4 md:px-8 py-3 rounded-xl font-semibold hover:bg-yellow-400 transition duration-300">
        Back Home 🏠
      </NuxtLink>

      <NuxtLink 
        to="/trial" 
        class="border border-yellow-500 text-yellow-300 px-4 md:px-8 py-3 rounded-xl hover:bg-yellow-600 hover:text-black transition duration-300">
        Start Again 🔁
      </NuxtLink>
    </div>

    <div class="mt-10 text-yellow-400 opacity-80 animate-pulse-slow">
      <p class="italic">✨ "Small steps every day lead to big changes." ✨</p>
    </div>
  </div>
</template>

<script setup>
// optional animation utility
</script>

<style scoped>
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fadeIn 1.5s ease-out;
}

@keyframes bounceSlow {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-bounce-slow {
  animation: bounceSlow 2s infinite;
}

@keyframes pulseSlow {
  0%, 100% { opacity: 0.8; }
  50% { opacity: 1; }
}
.animate-pulse-slow {
  animation: pulseSlow 3s infinite;
}
</style>

<template>
  <div class="min-h-screen bg-black text-yellow-300 p-8">
    <NuxtLink to="/trial" class="text-yellow-400 hover:text-yellow-200">← Back to Free Trial</NuxtLink>
    <div class="max-w-3xl mx-auto mt-8 bg-zinc-900 border border-yellow-600 rounded-2xl p-8 shadow-xl">
      <h1 class="text-4xl font-extrabold text-yellow-400 mb-3">Mini Home Workout 🏠</h1>
      <p class="text-yellow-200 text-lg mb-6 italic">Quick exercises without any gym equipment</p>
      <ul class="space-y-3 text-yellow-100 leading-relaxed">
        <li>• 3 rounds: 10 squats, 10 push-ups (knees if needed), 20s plank</li>
        <li>• Take 30s rest between rounds for recovery</li>
        <li>• Stretch arms, legs & back after workout</li>
        <li>• Track progress weekly for motivation</li>
      </ul>
      <div class="mt-8 text-sm text-yellow-300">⏱ Duration: 10–15 min</div>
      <div class="mt-8 flex gap-4">
        <NuxtLink to="/" class="bg-yellow-500 text-black px-6 py-2 rounded-lg font-semibold hover:bg-yellow-400 transition">Back Home</NuxtLink>
        <NuxtLink to="/trial" class="bg-zinc-800 border border-yellow-500 text-yellow-300 px-6 py-2 rounded-lg hover:bg-yellow-700 transition">More Tips</NuxtLink>
      </div>
    </div>
  </div>
</template>

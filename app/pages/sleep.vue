<template>
  <div class="min-h-screen bg-black text-yellow-300 p-8">
    <NuxtLink to="/trial" class="text-yellow-400 hover:text-yellow-200">← Back to Free Trial</NuxtLink>
    <div class="max-w-3xl mx-auto mt-8 bg-zinc-900 border border-yellow-600 rounded-2xl p-8 shadow-xl">
      <h1 class="text-4xl font-extrabold text-yellow-400 mb-3">Sleep & Recovery 🛌</h1>
      <p class="text-yellow-200 text-lg mb-6 italic">Repair while you rest — quality sleep matters</p>
      <ul class="space-y-3 text-yellow-100 leading-relaxed">
        <li>• Sleep 7–8 hours every night</li>
        <li>• Avoid screens 30–60 mins before bed</li>
        <li>• Dim the lights to relax your mind</li>
        <li>• Sleep & wake up at the same time daily</li>
      </ul>
      <div class="mt-8 text-sm text-yellow-300">⏱ Duration: Nightly</div>
      <div class="mt-8 flex gap-4">
        <NuxtLink to="/" class="bg-yellow-500 text-black px-6 py-2 rounded-lg font-semibold hover:bg-yellow-400 transition">Back Home</NuxtLink>
        <NuxtLink to="/trial" class="bg-zinc-800 border border-yellow-500 text-yellow-300 px-6 py-2 rounded-lg hover:bg-yellow-700 transition">More Tips</NuxtLink>
      </div>
    </div>
  </div>
</template>

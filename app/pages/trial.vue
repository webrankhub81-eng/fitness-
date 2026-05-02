<template>
  <div class="min-h-screen bg-black text-yellow-300 flex flex-col">
    <!-- Navbar -->
    <nav class="flex justify-between items-center px-6 py-4 bg-zinc-900 border-b border-yellow-500">
      <h1 class="text-2xl font-extrabold text-yellow-400 tracking-wide">NuxtFit</h1>
      <NuxtLink to="/" class="hover:text-yellow-500 transition text-lg">← Home</NuxtLink>
    </nav>

    <!-- Header -->
    <header class="text-center mt-10 px-6">
      <h2 class="text-4xl font-extrabold mb-3">
        Start Your <span class="text-yellow-500">Free Trial</span>
      </h2>
      <p class="text-yellow-200 text-lg max-w-2xl mx-auto">
        7-day trial — daily short practical tips for workouts, diet & recovery.
        No images required — just useful small steps you can start today.
      </p>
    </header>

    <!-- Cards grid -->
    <section
      class="grid gap-6 grid-cols-1 md:grid-cols-2 lg:grid-cols-3 p-6 mt-8 animate-fade-in-up"
    >
      <article
        v-for="(card, i) in trialCards"
        :key="i"
        class="relative overflow-hidden rounded-2xl p-6 border border-yellow-600 
               bg-gradient-to-br from-zinc-900/80 to-black hover:scale-102 transform 
               transition duration-300 shadow-lg"
      >
        <!-- icon / badge -->
        <div class="flex items-center gap-4">
          <div
            class="w-14 h-14 rounded-xl flex items-center justify-center text-2xl 
                   bg-yellow-500 text-black font-bold shadow-sm"
          >
            {{ card.icon }}
          </div>
          <div>
            <h3 class="text-xl font-semibold text-yellow-400">{{ card.title }}</h3>
            <p class="text-sm text-yellow-200 mt-1">{{ card.subtitle }}</p>
          </div>
        </div>

        <!-- detailed tips -->
        <div class="mt-4 text-sm text-yellow-200 leading-relaxed space-y-2">
          <p v-for="(p, idx) in card.points" :key="idx">• {{ p }}</p>
        </div>

        <!-- small CTA / note -->
        <div class="mt-6 flex items-center justify-between">
          <span class="text-xs text-yellow-300">Estimated time: {{ card.time }}</span>
          <NuxtLink
            :to="card.link"
            class="text-xs bg-yellow-500 text-black px-3 py-1 rounded-md font-semibold hover:bg-yellow-400 transition"
          >
            Learn More
          </NuxtLink>
        </div>
      </article>
    </section>

    <!-- Simple contact / join form -->
    <section
      class="max-w-2xl w-full mx-auto p-6 mt-8 bg-zinc-900 border border-yellow-600 rounded-xl shadow-lg"
    >
      <h3 class="text-2xl font-bold text-yellow-400 mb-3">
        Join Free Trial — Quick Sign up
      </h3>
      <p class="text-sm text-yellow-200 mb-4">
        Fill these details to get daily trial tips by email or WhatsApp (we will not spam).
      </p>

      <form @submit.prevent="joinTrial" class="space-y-3">
        <input
          v-model="joinName"
          required
          placeholder="Your name"
          class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none"
        />
        <input
          v-model="joinEmail"
          type="email"
          required
          placeholder="Email (for daily tips)"
          class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none"
        />
        <input
          v-model="joinPhone"
          placeholder="WhatsApp number (optional, e.g. 923001234567)"
          class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none"
        />

        <div class="flex gap-3">
          <button
            type="submit"
            class="flex-1 bg-yellow-500 text-black py-2 rounded-lg font-semibold hover:bg-yellow-400 transition"
          >
            Join Free Trial
          </button>
          <a
            :href="`https://wa.me/${whatsappNumber}?text=Hi%2C%20I%20want%20to%20join%20the%207-day%20trial!`"
            target="_blank"
            class="px-4 py-2 bg-green-600 text-black rounded-lg font-semibold hover:bg-green-500 transition flex items-center gap-2"
          >
            💬 WhatsApp
          </a>
        </div>
      </form>

      <p v-if="joined" class="mt-3 text-sm text-emerald-300">
        ✅ Done — you are signed up! Check your email or WhatsApp (if provided).
      </p>
    </section>

    <!-- back -->
    <div class="text-center mt-8 mb-12">
      <NuxtLink to="/" class="text-yellow-400 hover:text-yellow-300">
        ← Back to Home
      </NuxtLink>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

const trialCards = [
  {
    icon: "🧘",
    title: "Healthy Morning Routine",
    subtitle: "Start calm & energized",
    points: [
      "Wake up 15 minutes earlier for deep breathing",
      "Drink one glass of warm water + lemon",
      "5–10 minute gentle stretching sequence",
    ],
    time: "5–12 min",
    link: "/morning",
  },
  {
    icon: "🥤",
    title: "Hydration Habit",
    subtitle: "Keep energy high",
    points: [
      "Carry a water bottle; sip every 30–45 mins",
      "Add a pinch of salt or lemon for electrolytes",
      "Avoid sugary drinks between meals",
    ],
    time: "All day",
    link: "/hydration",
  },
  {
    icon: "🏠",
    title: "Mini Home Workout",
    subtitle: "No equipment needed",
    points: [
      "3 rounds: 10 squats, 10 push-ups, 20s plank",
      "Takes only 10–15 minutes",
      "Perfect for daily quick energy",
    ],
    time: "10–15 min",
    link: "workout",
  },
  {
    icon: "🍎",
    title: "Smart Eating",
    subtitle: "Simple balanced meals",
    points: [
      "Include protein in every meal (eggs, lentils)",
      "Half plate = veggies",
      "Avoid heavy carbs late at night",
    ],
    time: "Per meal",
    link: "/eating",
  },
  {
    icon: "🛌",
    title: "Sleep & Recovery",
    subtitle: "Repair while you rest",
    points: [
      "Aim 7–8 hours nightly",
      "No screens 30 min before bed",
      "Consistent sleep & wake time",
    ],
    time: "Nightly",
    link: "/sleep",
  },
  {
    icon: "📈",
    title: "Track & Improve",
    subtitle: "Celebrate progress",
    points: [
      "Write 3 fitness wins daily",
      "Track once a week, not daily",
      "Small wins = big results",
    ],
    time: "5 min/week",
    link: "/progress",
  },
];

// form state
const joinName = ref("");
const joinEmail = ref("");
const joinPhone = ref("");
const joined = ref(false);
const whatsappNumber = "923001234567"; // apna number yahan daal do

function joinTrial() {
  joined.value = true;
  joinName.value = "";
  joinEmail.value = "";
  joinPhone.value = "";
}
</script>

<style scoped>
.scale-102 {
  transform: scale(1.02);
}
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-fade-in-up {
  animation: fade-in-up 0.9s ease-out;
}
</style>

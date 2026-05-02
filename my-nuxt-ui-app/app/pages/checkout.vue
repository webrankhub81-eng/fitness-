<template>
  <div class="min-h-screen bg-zinc-950 text-yellow-300 flex flex-col">
    <!-- Navbar -->
    <nav class="flex justify-between items-center px-4 md:px-8
 py-4 bg-zinc-900 border-b border-yellow-500">
      <h1 class="text-3xl font-extrabold text-yellow-400 tracking-wide animate-pulse">NuxtFit</h1>
      <NuxtLink to="/tips" class="hover:text-yellow-500 transition text-lg">← Back</NuxtLink>
    </nav>

    <!-- Header -->
    <header class="text-center mt-12 animate-fade-in-down">
      <h2 class="text-3xl md:text-5xl
 font-extrabold mb-3 text-yellow-400">Checkout 💳</h2>
      <p class="text-yellow-200 text-lg">Complete your purchase securely and start your fitness journey!</p>
    </header>

    <!-- Checkout Form -->
    <form
      class="max-w-2xl mx-auto bg-zinc-900 mt-10 p-8 rounded-2xl shadow-lg space-y-6 animate-fade-in-up"
    >
      <!-- Personal Info -->
      <div>
        <label class="block text-yellow-400 mb-2">Full Name</label>
        <input
          type="text"
          placeholder="John Doe"
          class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
        />
      </div>

      <div>
        <label class="block text-yellow-400 mb-2">Email Address</label>
        <input
          type="email"
          placeholder="you@example.com"
          class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
        />
      </div>

      <!-- Plan Summary -->
      <div class="bg-black p-5 rounded-xl border border-yellow-500">
        <h3 class="text-2xl font-bold mb-2 text-yellow-400">Selected Plan</h3>
        <p>💪 <strong>Ultimate Fitness Plan</strong> — 30 Days Transformation</p>
        <p class="text-yellow-400 font-semibold mt-2">Rs. 2999 PKR</p>
      </div>

      <!-- Payment Info -->
      <div>
        <label class="block text-yellow-400 mb-2">Card Number</label>
        <input
          type="text"
          placeholder="4242 4242 4242 4242"
          maxlength="19"
          class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
        />
      </div>

      <div class="grid grid-cols-2 gap-4">
        <div>
          <label class="block text-yellow-400 mb-2">Expiry Date</label>
          <input
            type="text"
            placeholder="MM/YY"
            maxlength="5"
            class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
          />
        </div>
        <div>
          <label class="block text-yellow-400 mb-2">CVV</label>
          <input
            type="password"
            placeholder="123"
            maxlength="3"
            class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
          />
        </div>
      </div>

      <!-- Submit Button -->
      <NuxtLink
        to="/thankyou"
        class="block text-center bg-yellow-500 text-black font-semibold py-3 rounded-lg hover:bg-yellow-400 transition duration-300"
      >
        Pay Now
      </NuxtLink>
    </form>

    <!-- Footer -->
    <footer class="text-center py-6 border-t border-yellow-500 text-yellow-400 text-sm mt-auto">
      © 2025 NuxtFit | Secure Payments by Nuxt 🔒
    </footer>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
@keyframes fade-in-down {
  from { opacity: 0; transform: translateY(-20px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes fade-in-up {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in-down { animation: fade-in-down 1s ease-in-out; }
.animate-fade-in-up { animation: fade-in-up 1.2s ease-in-out; }
</style>

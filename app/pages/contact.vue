<template>
  <div class="min-h-screen bg-black text-yellow-300 flex flex-col items-center justify-center p-8">
    <h1 class="text-3xl md:text-5xl font-extrabold mb-4 animate-slide-down">
      Get in <span class="text-yellow-500">Touch</span>
    </h1>
    <p class="text-center text-lg mb-8 max-w-xl animate-fade-in">
      Have a question, feedback, or collaboration idea?  
      We’d love to hear from you 💬
    </p>

    <!-- Contact Form -->
    <form
      action="mailto:Mahambajwa614@gmail.com"
      method="post"
      enctype="text/plain"
      class="w-full max-w-md bg-slate-900 rounded-2xl shadow-lg p-6 space-y-4 animate-pop"
    >
      <input
        type="text"
        name="name"
        placeholder="Your Name"
        class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
        required
      />
      <input
        type="email"
        name="email"
        placeholder="Your Email"
        class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
        required
      />
      <textarea
        name="message"
        placeholder="Your Message"
        rows="4"
        class="w-full p-3 rounded-lg bg-black border border-yellow-500 focus:outline-none focus:ring-2 focus:ring-yellow-400"
        required
      ></textarea>

      <button
        type="submit"
        class="w-full bg-yellow-500 text-black font-semibold py-3 rounded-lg hover:bg-yellow-400 transition duration-300"
      >
        Send Message
      </button>
    </form>

    <!-- Contact Options -->
    <div class="flex flex-col md:flex-row gap-4 mt-10 animate-fade-in w-full max-w-md">
      <!-- WhatsApp -->
      <a
        href="https://wa.me/923041047968?text=Hi%20I%20want%20to%20connect%20with%20you%20from%20your%20website!"
        target="_blank"
        class="flex items-center justify-center gap-2 bg-green-600 text-white font-semibold py-3 rounded-lg hover:bg-green-500 transition w-full"
      >
        💬 Chat on WhatsApp
      </a>

      <!-- Gmail -->
      <a
        href="mailto:Mahambajwa614@gmail.com?subject=Fitness%20Website%20Inquiry&body=Hi,%20I%20would%20like%20to%20connect%20about..."
        class="flex items-center justify-center gap-2 bg-red-500 text-white font-bold py-3 rounded-lg hover:bg-red-400 transition w-full"
      >
        ✉️ Email Us
      </a>
    </div>

    <!-- Back Button -->
    <NuxtLink
      to="/"
      class="mt-10 inline-block text-yellow-400 hover:text-yellow-300 transition duration-300"
    >
      ← Back to Home
    </NuxtLink>
  </div>
</template>

<script setup lang="ts">
// no need for extra JS for this version — simple static working links
</script>

<style scoped>
@keyframes slide-down {
  from { opacity: 0; transform: translateY(-20px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes fade-in {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes pop {
  0% { transform: scale(0.9); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
.animate-slide-down { animation: slide-down 1s ease-out; }
.animate-fade-in { animation: fade-in 1.2s ease-in-out; }
.animate-pop { animation: pop 0.8s ease-in-out; }

/* ✅ Responsive Fix */
@media (max-width: 768px) {
  .text-3xl { font-size: 1.8rem; }
  form { padding: 1rem; }
  .flex { flex-direction: column; }
  button, a { font-size: 1rem; }
}
</style>

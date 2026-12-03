<script setup lang="ts">
const business = {
  "title": "Abelia Beauty Salon and Institute by sadia",
  "category": "Beauty salon",
  "address": "Lavish resturent, G-8 Markaz, Islamabad, 44000, Pakistan",
  "phone": "+92 307 5729000",
  "rating": 4.4,
  "review_count": 196,
  "hours": {
    "Friday": ["11 AM–8 PM"],
    "Monday": ["Closed"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["11 AM–8 PM"],
    "Thursday": ["11 AM–8 PM"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["Closed"]
  },
  "reviews": [
    {
      "Name": "samz Turk",
      "Rating": 5,
      "Description": "It was my 4th visit and like before their services are excellent.. staff is well trained & quick..."
    },
    {
      "Name": "Hafsa Tariq",
      "Rating": 5,
      "Description": "I had my Nikkah look done by Abelia Beauty Salon and I couldn't have asked for better!"
    },
    {
      "Name": "Nida Gul",
      "Rating": 5,
      "Description": "Loved my haircut. Services were extremely professional. Definitely coming back for more.."
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category}`,
  description: `Experience professional beauty services at ${business.title} in Islamabad. Offering haircuts, makeup, and premium salon treatments.`,
  ogTitle: business.title,
  ogDescription: `Professional beauty salon in G-8 Markaz, Islamabad. Book your appointment today!`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  width: 800,
  height: 800
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex items-center justify-between">
          <h1 class="text-xl font-bold text-gray-900 tracking-tight truncate">{{ business.title }}</h1>
          <nav class="hidden md:flex items-center gap-6">
            <a href="#about" class="text-sm font-medium text-gray-600 hover:text-gray-900">About</a>
            <a href="#services" class="text-sm font-medium text-gray-600 hover:text-gray-900">Services</a>
            <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-gray-900">Reviews</a>
            <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="text-sm font-semibold text-white bg-pink-600 px-4 py-2 rounded-full hover:bg-pink-700 transition">
              Call Now
            </a>
          </nav>
        </div>
      </header>

      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <span class="inline-block px-3 py-1 bg-pink-50 text-pink-700 text-xs font-semibold rounded-full mb-4 uppercase tracking-wider">{{ business.category }}</span>
          <h2 class="text-5xl md:text-6xl font-extrabold text-gray-900 mb-6 leading-tight">Expert Beauty Care in Islamabad</h2>
          <p class="text-lg text-gray-600 mb-8 max-w-lg">Dedicated to providing premium hair, makeup, and skin treatments. Experience the princess treatment in a professional, relaxing environment.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="bg-gray-900 text-white px-8 py-3 rounded-lg font-semibold hover:bg-gray-800 transition">Book Appointment</a>
            <div class="flex items-center gap-2">
              <div class="text-yellow-400">★★★★★</div>
              <span class="text-sm font-medium text-gray-700">{{ business.rating }} ({{ business.review_count }} reviews)</span>
            </div>
          </div>
        </div>
        <div class="bg-gray-100 rounded-3xl h-80 md:h-96 flex items-center justify-center text-gray-400">
          <!-- Placeholder for hero image -->
          <span>Salon Interior / Services</span>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="bg-gray-50 py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div class="bg-white rounded-3xl h-80 md:h-96 shadow-sm"></div>
          <div>
            <h3 class="text-3xl font-bold text-gray-900 mb-6">Welcome to Abelia Beauty Salon</h3>
            <p class="text-gray-600 mb-6 leading-relaxed">
              Led by Sadia, our institute provides expert hair treatments, highlights, manicure, pedicure, and bridal services. We are committed to using professional techniques to ensure our clients feel relaxed and beautiful.
            </p>
            <ul class="space-y-3">
              <li class="flex items-center gap-3"><span class="text-pink-600">✓</span> Highly trained staff</li>
              <li class="flex items-center gap-3"><span class="text-pink-600">✓</span> Premium products</li>
              <li class="flex items-center gap-3"><span class="text-pink-600">✓</span> Relaxing atmosphere</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h3 class="text-3xl font-bold text-gray-900 mb-12 text-center">What Our Clients Say</h3>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.Name" class="bg-white p-6 rounded-2xl border border-gray-100 shadow-sm">
            <div class="flex text-yellow-400 mb-3">★★★★★</div>
            <p class="text-gray-600 mb-4 text-sm leading-relaxed italic">"{{ review.Description }}"</p>
            <p class="font-bold text-gray-900 text-sm">- {{ review.Name }}</p>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-20 bg-gray-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12">
          <div>
            <h3 class="text-2xl font-bold mb-8">Visit Us</h3>
            <p class="mb-4 text-gray-300">{{ business.address }}</p>
            <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="text-pink-400 font-semibold text-lg">{{ business.phone }}</a>
          </div>
          <div>
            <h3 class="text-2xl font-bold mb-8">Opening Hours</h3>
            <div class="grid grid-cols-2 gap-y-2 text-sm text-gray-300">
              <template v-for="(hours, day) in business.hours" :key="day">
                <span class="font-medium">{{ day }}</span>
                <span>{{ hours[0] }}</span>
              </template>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="py-8 border-t border-gray-100 text-center text-sm text-gray-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </footer>
    </div>
  </UApp>
</template>

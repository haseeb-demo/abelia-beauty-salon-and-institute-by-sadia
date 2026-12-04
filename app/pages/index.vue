<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  title: "Abelia Beauty Salon and Institute by sadia",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Lavish resturent, G-8 Markaz, Islamabad, 44000, Pakistan",
  completeAddress: {
    borough: "G-8 Markaz",
    street: "Lavish Resturent area",
    city: "Islamabad",
    postalCode: "44000",
    country: "PK"
  },
  phone: "+92 307 5729000",
  plusCode: "M2XX+G6 Islamabad, Pakistan",
  rating: 4.4,
  reviewCount: 196,
  reviewsPerRating: {
    "5": 153,
    "4": 13,
    "3": 4,
    "2": 2,
    "1": 24
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdU-ueH2Dtnt8l_5xS9y7ioF4EcvlN22Cf0Ibe8xJEcKtQHtR3XGDaP1o0BerW8iM6DpW6aUMJhUf_lVCMpSEnc0w5DLan7fJlEEuyjyMHFtf5YZRqeVSMxYwM03_zZYmVLOcZf=w408-h611-k-no",
  mapLink: "https://www.google.com/maps/place/Abelia+Beauty+Salon+and+Institute+by+sadia/data=!4m7!3m6!1s0x38dfbfd402313df9:0x9d915da0567b2226!8m2!3d33.6988704!4d73.0480642!16s%2Fg%2F11gy29jzn7!19sChIJ-T0xAtS_3zgRJiJ7VqBdkZ0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  latitude: 33.6988704,
  longitude: 73.0480642,
  timezone: "Asia/Karachi",
  owner: "Sadia",
  about: [
    {
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  openHours: {
    "Monday": ["Closed"],
    "Tuesday": ["11 AM – 8 PM"],
    "Wednesday": ["Closed"],
    "Thursday": ["11 AM – 8 PM"],
    "Friday": ["11 AM – 8 PM"],
    "Saturday": ["11 AM – 8 PM"],
    "Sunday": ["11 AM – 8 PM"]
  },
  reviews: [
    {
      name: "samz Turk",
      profilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUG83IrEM5o7mzy38YWn7cJT9IRs0fQbuctjE_X1TSo1Pg9X_LO=s120-c-rp-mo-br100",
      rating: 5,
      text: "It was my 4th visit and like before their services are excellent.. staff is well trained & quick... The owner Sadia & staff welcome you with smile & gave you a princess treatment during your services...\nTheir manicure & pedicure is so good...\nIf you want lowlights & highlights this is the best place for it.. Sadia is expert in all hair treatments...rates of service are so economical... Highly recommend...",
      image: "https://lh3.googleusercontent.com/grass-cs/AABkmLexZwHvTORNxnpQubITesvekc8cS-L8QX8Mjmfa5JkYr9ijlcwRYY-bw8ConmX-qRQ4YTSLr-dzAQ2yng3SJs0r7rywseT5d3Y70Z2K8MZLUU2RsEkINQ6327Fo44VK8PvnmSc_Zaj3rz3q=k-no",
      when: "a month ago"
    },
    {
      name: "Hafsa Tariq",
      profilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ4DP4OAwlbyu2I87kdAgYF8MFhO-X8Tah0GGm9qE-vqdiDsA=s120-c-rp-mo-br100",
      rating: 5,
      text: "I had my Nikkah look done by Abelia Beauty Salon and I couldn't have asked for better! They gave me such a soft, elegant and natural glam that looked perfect in person and in pictures. My hair, makeup and dupatta setting stayed flawless throughout the event. The team was so polite, calm and professional, they made menu feel so relaxed on my big day. Highly recommended for brides who want a classy, timeless Nikkah look. Thank you Abelia Beauty Salon for making my day so special! ❤️",
      image: null,
      when: "2 weeks ago"
    },
    {
      name: "Nida Gul",
      profilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUw_asbOONJXNizMGLXiwgm_8pcyY0U9jSkkw14McfxmKGhw9o=s120-c-rp-mo-ba12-br100",
      rating: 5,
      text: "Loved my haircut . Took 2 deals from them. Services were extremely professional. Definitely coming back for more.. The owner was so sweet and explaining everything by herself. They definitely know what they are doing.\nAnita deserves a round of applause for giving me best ever haircut.. Love it. Keep it up.",
      image: null,
      when: "2 months ago"
    },
    {
      name: "Sundas Abbasi",
      profilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJuvMXXvX5R-AUBvvdn8kBMLf9kHNtBfGLIp-ahpZXdODy8_Q=s120-c-rp-mo-br100",
      rating: 5,
      text: "Had a wonderful experience at Abelia Salon! I got a haircut, blow-dry, and protein treatment, and I absolutely loved the results. ✨\nSadia and her staff are very professional, friendly, and welcoming. My hair feels so smooth, healthy, and beautifully styled. Really happy with the overall service and experience. Highly recommended! ❤️✨",
      image: null,
      when: "2 months ago"
    },
    {
      name: "Maria Riaz Yousafzai",
      profilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUHtL_uBX_ldEpQkMQLHnT-2_uFoLzxX8p1lAZLcArureyiETkheg=s120-c-rp-mo-br100",
      rating: 5,
      text: "Sadia and her entire staff are highly cooperative. I had to go to an important event and the MUA, I booked, ruined my makeup. I called Sadia, and she quickly did my makeup. She is highly skilled, Ma Shaa Allah. I got lots of compliments ☺️",
      image: null,
      when: "2 months ago"
    }
  ]
}

const services = [
  {
    title: "Bridal & Nikkah Makeup",
    description: "Soft, elegant, and natural glam with custom dupatta and hair setting. Specialized timeless looks that stay flawless throughout your special day.",
    icon: "i-lucide-sparkles",
    badge: "Most Popular"
  },
  {
    title: "Haircuts & Styling",
    description: "Expert precision haircuts, blow-drys, and signature styling tailored to your face structure and personal aesthetic by Sadia and top hair experts.",
    icon: "i-lucide-scissors",
    badge: "Customer Favorite"
  },
  {
    title: "Lowlights & Highlights",
    description: "Professional hair coloring, dimensional highlights, lowlights, and custom color transformation using premium hair care products.",
    icon: "i-lucide-palette",
    badge: "Expert Care"
  },
  {
    title: "Protein & Hair Treatments",
    description: "Nourishing protein treatments, deep conditioning, and hair repair services to restore shine, smoothness, and strength.",
    icon: "i-lucide-droplets",
    badge: "Restorative"
  },
  {
    title: "Manicure & Pedicure",
    description: "Relaxing pampering treatments for hands and feet featuring soothing scrubs, nail shaping, cuticle care, and polish.",
    icon: "i-lucide-heart-handshake",
    badge: "Pampering"
  },
  {
    title: "Beauty Institute & Training",
    description: "Hands-on beauty courses and personal masterclasses led by Sadia for aspiring makeup artists and hair stylists.",
    icon: "i-lucide-graduation-cap",
    badge: "Professional"
  }
]

const weekDaysOrder = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]

const isMobileMenuOpen = ref(false)

const imageError = ref(false)

function onImageError() {
  imageError.value = true
}

const formattedTel = computed(() => {
  return business.phone.replace(/\s+/g, '')
})

const daysList = computed(() => {
  return weekDaysOrder.map(day => {
    const hours = business.openHours[day as keyof typeof business.openHours]
    const isOpen = hours && hours[0] !== "Closed"
    return {
      day,
      hours: isOpen ? hours[0] : "Closed",
      isOpen
    }
  })
})

useSeoMeta({
  title: `${business.title} | Premium Beauty Salon in Islamabad`,
  description: `Experience princess treatment at ${business.title} in G-8 Markaz, Islamabad. Expert Bridal & Nikkah makeup, hair treatments, lowlights, manicure, and beauty training by Sadia.`,
  ogTitle: `${business.title} - G-8 Markaz, Islamabad`,
  ogDescription: `Top-rated beauty salon & institute in Islamabad. Call ${business.phone} to book your appointment.`,
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Header / Navbar -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-rose-100/80 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Logo -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-rose-500 to-pink-400 flex items-center justify-center text-white font-serif font-bold text-xl shadow-md shadow-rose-200 group-hover:scale-105 transition-transform">
            A
          </div>
          <div>
            <span class="font-serif font-semibold text-lg sm:text-xl text-gray-900 tracking-tight block leading-tight">
              Abelia Beauty Salon
            </span>
            <span class="text-xs text-rose-600 font-medium tracking-wide uppercase block">
              & Institute by Sadia
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-700 hover:text-rose-600 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-700 hover:text-rose-600 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-700 hover:text-rose-600 transition-colors">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-gray-700 hover:text-rose-600 transition-colors">Hours</a>
          <a href="#location" class="text-sm font-medium text-gray-700 hover:text-rose-600 transition-colors">Location</a>
        </nav>

        <!-- Header CTA Buttons -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="`tel:${formattedTel}`"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-rose-600 text-white font-medium text-sm shadow-md shadow-rose-200 hover:bg-rose-700 hover:shadow-lg hover:shadow-rose-300 transition-all active:scale-95"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-gray-700 hover:bg-rose-50 transition-colors"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          :aria-expanded="isMobileMenuOpen"
          aria-label="Toggle Navigation Menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6 text-gray-800" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div v-if="isMobileMenuOpen" class="md:hidden border-b border-rose-100 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg">
        <a
          href="#about"
          class="block py-2 text-base font-medium text-gray-800 hover:text-rose-600"
          @click="isMobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-gray-800 hover:text-rose-600"
          @click="isMobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-gray-800 hover:text-rose-600"
          @click="isMobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-gray-800 hover:text-rose-600"
          @click="isMobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-gray-800 hover:text-rose-600"
          @click="isMobileMenuOpen = false"
        >
          Location
        </a>
        <div class="pt-2">
          <a
            :href="`tel:${formattedTel}`"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-full bg-rose-600 text-white font-medium text-sm shadow-md"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative bg-gradient-to-b from-rose-50/60 via-white to-white pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
      <!-- Background subtle decorative shapes -->
      <div class="absolute top-0 right-0 -mr-24 -mt-24 w-96 h-96 rounded-full bg-rose-100/50 blur-3xl pointer-events-none"></div>
      <div class="absolute bottom-0 left-0 -ml-24 -mb-24 w-96 h-96 rounded-full bg-pink-100/40 blur-3xl pointer-events-none"></div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <!-- Hero Text Content -->
          <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
            <!-- Top Rating Badge -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 border border-rose-200 text-rose-800 text-xs font-semibold tracking-wide">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-400" />
                <span class="text-gray-900 font-bold">{{ business.rating }}</span>
              </div>
              <span class="text-rose-400">•</span>
              <span>{{ business.reviewCount }} Google Reviews</span>
              <span class="text-rose-400">•</span>
              <span>G-8 Markaz, Islamabad</span>
            </div>

            <!-- Main Heading -->
            <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-normal text-gray-900 tracking-tight leading-[1.15]">
              Experience the <span class="italic text-rose-600 font-medium">Princess Treatment</span> You Deserve
            </h1>

            <!-- Subtitle -->
            <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
              Welcome to Abelia Beauty Salon and Institute by Sadia. Islamabad’s premier sanctuary for soft Nikkah glam, expert hair transformations, lowlights, protein treatments, and professional beauty training.
            </p>

            <!-- Action Buttons -->
            <div class="pt-2 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <a
                :href="`tel:${formattedTel}`"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-full bg-rose-600 text-white font-medium text-base shadow-lg shadow-rose-200 hover:bg-rose-700 hover:shadow-xl hover:shadow-rose-300 transition-all active:scale-95"
              >
                <UIcon name="i-lucide-calendar-check" class="w-5 h-5" />
                <span>Book Appointment</span>
              </a>
              <a
                href="#services"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full bg-white text-gray-800 font-medium text-base border border-gray-200 shadow-sm hover:bg-rose-50/50 hover:border-rose-200 transition-all"
              >
                <span>View All Services</span>
                <UIcon name="i-lucide-arrow-down" class="w-4 h-4 text-gray-500" />
              </a>
            </div>

            <!-- Highlights Pill Row -->
            <div class="pt-4 flex flex-wrap items-center justify-center lg:justify-start gap-y-3 gap-x-6 text-sm text-gray-600 font-medium">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle2" class="w-4 h-4 text-rose-600" />
                <span>Bridal & Nikkah Specialist</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle2" class="w-4 h-4 text-rose-600" />
                <span>Personalized Care by Sadia</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle2" class="w-4 h-4 text-rose-600" />
                <span>Economical Packages</span>
              </div>
            </div>
          </div>

          <!-- Hero Image & Showcase Card -->
          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <!-- Backdrop Frame -->
              <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-rose-200 to-pink-100 rotate-2 blur-sm"></div>
              
              <!-- Main Card Container -->
              <div class="relative bg-white rounded-2xl shadow-xl overflow-hidden border border-rose-100">
                <div class="relative aspect-[4/5] bg-rose-50 overflow-hidden">
                  <img
                    v-if="!imageError && business.thumbnail"
                    :src="business.thumbnail"
                    :alt="business.title"
                    class="w-full h-full object-cover object-center transform hover:scale-105 transition-transform duration-700"
                    @error="onImageError"
                  />
                  <!-- Fallback visual if thumbnail is missing or fails -->
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-gradient-to-br from-rose-100 via-pink-50 to-white">
                    <div class="w-20 h-20 rounded-full bg-white shadow-md flex items-center justify-center text-rose-600 mb-4">
                      <UIcon name="i-lucide-sparkles" class="w-10 h-10" />
                    </div>
                    <h3 class="font-serif text-2xl font-semibold text-gray-900 mb-1">Abelia Beauty Salon</h3>
                    <p class="text-sm text-rose-700 font-medium">G-8 Markaz, Islamabad</p>
                  </div>

                  <!-- Overlay badge -->
                  <div class="absolute bottom-4 left-4 right-4 bg-white/90 backdrop-blur-md p-4 rounded-xl shadow-lg border border-white/60">
                    <div class="flex items-center justify-between">
                      <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-full bg-rose-600 text-white flex items-center justify-center font-bold text-lg">
                          S
                        </div>
                        <div>
                          <p class="text-xs text-gray-500 font-medium">Founder & Lead Stylist</p>
                          <p class="text-sm font-bold text-gray-900">Sadia & Trained Staff</p>
                        </div>
                      </div>
                      <div class="text-right">
                        <div class="flex items-center gap-0.5 text-amber-400">
                          <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-400" v-for="i in 5" :key="i" />
                        </div>
                        <p class="text-xs text-gray-600 font-medium">153+ 5-Star Reviews</p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Trust Stats Bar -->
    <section class="border-y border-rose-100 bg-rose-50/40 py-8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          
          <div class="p-3">
            <p class="font-serif text-3xl sm:text-4xl font-bold text-rose-600">4.4 ★</p>
            <p class="text-xs sm:text-sm text-gray-600 font-medium mt-1">Average Google Rating</p>
          </div>

          <div class="p-3">
            <p class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">196+</p>
            <p class="text-xs sm:text-sm text-gray-600 font-medium mt-1">Happy Clients Served</p>
          </div>

          <div class="p-3">
            <p class="font-serif text-3xl sm:text-4xl font-bold text-rose-600">100%</p>
            <p class="text-xs sm:text-sm text-gray-600 font-medium mt-1">Attentive Care by Sadia</p>
          </div>

          <div class="p-3">
            <p class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">G-8</p>
            <p class="text-xs sm:text-sm text-gray-600 font-medium mt-1">Prime Markaz Location</p>
          </div>

        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 lg:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
          
          <!-- Image/Feature Stack -->
          <div class="lg:col-span-5 order-2 lg:order-1">
            <div class="relative">
              <div class="bg-rose-100 rounded-3xl p-8 sm:p-10 space-y-6">
                <div class="inline-flex p-3 rounded-2xl bg-white shadow-sm text-rose-600">
                  <UIcon name="i-lucide-crown" class="w-8 h-8" />
                </div>
                <h3 class="font-serif text-2xl font-bold text-gray-900">
                  "Princess Treatment During Every Visit"
                </h3>
                <p class="text-gray-700 leading-relaxed text-sm sm:text-base">
                  From Nikkah brides seeking natural glam to clients wanting smooth protein treatments or chic haircuts, Sadia personally oversees every service to ensure perfection.
                </p>
                <div class="border-t border-rose-200 pt-6 space-y-3">
                  <div class="flex items-center gap-3 text-sm text-gray-800 font-medium">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-rose-600 shrink-0" />
                    <span>Polite, calm & quick professional team</span>
                  </div>
                  <div class="flex items-center gap-3 text-sm text-gray-800 font-medium">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-rose-600 shrink-0" />
                    <span>Highly economical & transparent rates</span>
                  </div>
                  <div class="flex items-center gap-3 text-sm text-gray-800 font-medium">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-rose-600 shrink-0" />
                    <span>Wheelchair accessible parking lot available</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- About Text -->
          <div class="lg:col-span-7 space-y-6 order-1 lg:order-2">
            <div>
              <span class="text-xs text-rose-600 font-bold uppercase tracking-wider block mb-2">About Our Salon</span>
              <h2 class="font-serif text-3xl sm:text-4xl text-gray-900 font-normal leading-tight">
                Dedicated to Enhancing Your Natural Beauty & Confidence
              </h2>
            </div>

            <p class="text-gray-600 text-base leading-relaxed">
              Located conveniently at G-8 Markaz near Lavish Restaurant in Islamabad, <strong>Abelia Beauty Salon and Institute by Sadia</strong> is a trusted destination for women who appreciate quality hair care, flawless event makeup, and soothing aesthetic services.
            </p>

            <p class="text-gray-600 text-base leading-relaxed">
              Whether you are preparing for your Nikkah, looking for expert lowlights & highlights, or needing an emergency makeup rescue before a major event, Sadia and her well-trained team greet every visitor with a welcoming smile and warm hospitality.
            </p>

            <!-- Key Features grid -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
              <div class="p-4 rounded-xl border border-rose-100 bg-rose-50/30">
                <div class="flex items-center gap-3 font-semibold text-gray-900 mb-1">
                  <UIcon name="i-lucide-sparkle" class="w-5 h-5 text-rose-600" />
                  <span>Nikkah & Bridal Glam</span>
                </div>
                <p class="text-xs text-gray-600">Soft, natural glam that looks picture-perfect and lasts all day.</p>
              </div>

              <div class="p-4 rounded-xl border border-rose-100 bg-rose-50/30">
                <div class="flex items-center gap-3 font-semibold text-gray-900 mb-1">
                  <UIcon name="i-lucide-scissors" class="w-5 h-5 text-rose-600" />
                  <span>Hair Treatments</span>
                </div>
                <p class="text-xs text-gray-600">Protein treatments, blow-drys, and custom color lowlights.</p>
              </div>
            </div>

            <div class="pt-4">
              <a
                :href="`tel:${formattedTel}`"
                class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-gray-900 text-white font-medium text-sm hover:bg-rose-600 transition-colors"
              >
                <span>Call to Consult Sadia</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </a>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-20 lg:py-28 bg-rose-50/30 border-y border-rose-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Section Header -->
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <span class="text-xs text-rose-600 font-bold uppercase tracking-wider block">Our Specialties</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-gray-900 font-normal">
            Signature Services & Beauty Treatments
          </h2>
          <p class="text-gray-600 text-base">
            From hair transformations to relaxing manicures and beauty institute masterclasses, explore our highly rated service offerings.
          </p>
        </div>

        <!-- Services Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div
            v-for="(service, idx) in services"
            :key="idx"
            class="bg-white rounded-2xl p-8 border border-rose-100 shadow-sm hover:shadow-md hover:border-rose-200 transition-all flex flex-col justify-between group"
          >
            <div>
              <div class="flex items-center justify-between mb-6">
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center group-hover:bg-rose-600 group-hover:text-white transition-colors">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <span class="text-xs font-semibold text-rose-700 bg-rose-100/70 px-3 py-1 rounded-full">
                  {{ service.badge }}
                </span>
              </div>
              <h3 class="font-serif text-xl font-semibold text-gray-900 mb-3 group-hover:text-rose-600 transition-colors">
                {{ service.title }}
              </h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">
                {{ service.description }}
              </p>
            </div>

            <a
              :href="`tel:${formattedTel}`"
              class="inline-flex items-center gap-2 text-xs font-bold text-rose-600 hover:text-rose-700 uppercase tracking-wider pt-4 border-t border-gray-100"
            >
              <span>Book This Service</span>
              <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
            </a>
          </div>
        </div>

      </div>
    </section>

    <!-- Why Choose Us / Real Client Feedback Highlights -->
    <section class="py-20 lg:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
          <span class="text-xs text-rose-600 font-bold uppercase tracking-wider block">Why Choose Abelia</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-gray-900 font-normal">
            What Makes Abelia Salon Special
          </h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          
          <div class="p-8 rounded-2xl bg-white border border-gray-100 shadow-sm text-center space-y-4">
            <div class="w-14 h-14 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center mx-auto">
              <UIcon name="i-lucide-smile" class="w-7 h-7" />
            </div>
            <h3 class="font-serif text-xl font-bold text-gray-900">Warm & Smiling Hospitality</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Sadia and her polite staff welcome every client with a warm smile, putting you completely at ease from the moment you step in.
            </p>
          </div>

          <div class="p-8 rounded-2xl bg-white border border-gray-100 shadow-sm text-center space-y-4">
            <div class="w-14 h-14 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center mx-auto">
              <UIcon name="i-lucide-award" class="w-7 h-7" />
            </div>
            <h3 class="font-serif text-xl font-bold text-gray-900">Expert Hair & Makeup Skills</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Highly skilled in custom lowlights, protein treatments, precision haircuts, and flawless Nikkah & party makeup.
            </p>
          </div>

          <div class="p-8 rounded-2xl bg-white border border-gray-100 shadow-sm text-center space-y-4">
            <div class="w-14 h-14 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center mx-auto">
              <UIcon name="i-lucide-wallet" class="w-7 h-7" />
            </div>
            <h3 class="font-serif text-xl font-bold text-gray-900">Economical & Value Pricing</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Enjoy top-tier beauty salon services and combo deals at economical rates that give you exceptional value.
            </p>
          </div>

        </div>
      </div>
    </section>

    <!-- Reviews & Testimonials Section -->
    <section id="reviews" class="py-20 lg:py-28 bg-gradient-to-b from-rose-50/40 via-white to-white border-t border-rose-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Header -->
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
          <div>
            <span class="text-xs text-rose-600 font-bold uppercase tracking-wider block mb-2">Verified Feedback</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-gray-900 font-normal">
              Words From Our Happy Clients
            </h2>
          </div>

          <!-- Overall Rating Summary Card -->
          <div class="flex items-center gap-4 bg-white p-4 rounded-2xl border border-rose-100 shadow-sm">
            <div class="text-center pr-4 border-r border-gray-100">
              <span class="font-serif text-3xl font-bold text-gray-900 block">{{ business.rating }}</span>
              <span class="text-xs text-gray-500 font-medium">out of 5</span>
            </div>
            <div>
              <div class="flex items-center gap-1 text-amber-400 mb-1">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400" v-for="i in 5" :key="i" />
              </div>
              <p class="text-xs text-gray-600 font-medium">Based on 196+ Google Reviews</p>
            </div>
          </div>
        </div>

        <!-- Reviews Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div
            v-for="(rev, index) in business.reviews"
            :key="index"
            class="bg-white rounded-2xl p-7 border border-rose-100 shadow-sm hover:shadow-md transition-all flex flex-col justify-between"
          >
            <div class="space-y-4">
              <!-- Rating Stars & Date -->
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-0.5 text-amber-400">
                  <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400" v-for="i in rev.rating" :key="i" />
                </div>
                <span class="text-xs text-gray-400 font-medium">{{ rev.when }}</span>
              </div>

              <!-- Review Text -->
              <p class="text-gray-700 text-sm leading-relaxed italic">
                "{{ rev.text }}"
              </p>

              <!-- Optional Review Image snippet if attached -->
              <div v-if="rev.image" class="pt-2">
                <img :src="rev.image" alt="Client result photo" class="w-full h-36 object-cover rounded-xl border border-rose-100" />
              </div>
            </div>

            <!-- Reviewer Info -->
            <div class="flex items-center gap-3 pt-6 mt-6 border-t border-gray-100">
              <img
                v-if="rev.profilePicture"
                :src="rev.profilePicture"
                :alt="rev.name"
                class="w-10 h-10 rounded-full object-cover border border-rose-200"
              />
              <div v-else class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 font-bold flex items-center justify-center text-sm">
                {{ rev.name.charAt(0) }}
              </div>
              <div>
                <p class="text-sm font-bold text-gray-900">{{ rev.name }}</p>
                <p class="text-xs text-gray-500 font-medium flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle2" class="w-3 h-3 text-emerald-500" />
                  <span>Verified Google Review</span>
                </p>
              </div>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- Opening Hours Section -->
    <section id="hours" class="py-20 lg:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-4xl mx-auto bg-gradient-to-br from-rose-50 via-white to-pink-50/30 rounded-3xl p-8 sm:p-12 border border-rose-100 shadow-sm">
          
          <div class="text-center max-w-xl mx-auto mb-10 space-y-3">
            <div class="inline-flex p-3 rounded-full bg-rose-100 text-rose-600 mb-2">
              <UIcon name="i-lucide-clock" class="w-6 h-6" />
            </div>
            <h2 class="font-serif text-3xl font-normal text-gray-900">Salon Business Hours</h2>
            <p class="text-sm text-gray-600">
              Visit us during our regular operating hours. Walk-ins and appointments are welcome!
            </p>
          </div>

          <!-- Hours Table -->
          <div class="max-w-md mx-auto divide-y divide-rose-100/80 border-t border-b border-rose-100">
            <div
              v-for="item in daysList"
              :key="item.day"
              class="py-3.5 flex items-center justify-between text-sm sm:text-base"
            >
              <span class="font-medium text-gray-800">{{ item.day }}</span>
              <div class="flex items-center gap-3">
                <span
                  class="font-semibold"
                  :class="item.isOpen ? 'text-rose-700' : 'text-gray-400 italic'"
                >
                  {{ item.hours }}
                </span>
                <span
                  v-if="item.isOpen"
                  class="inline-block w-2 h-2 rounded-full bg-emerald-500"
                  title="Open"
                ></span>
              </div>
            </div>
          </div>

          <div class="mt-8 text-center">
            <p class="text-xs text-gray-500">Timezone: {{ business.timezone }}</p>
          </div>

        </div>
      </div>
    </section>

    <!-- Location & Contact Section -->
    <section id="location" class="py-20 lg:py-28 bg-rose-50/30 border-t border-rose-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
          
          <!-- Contact Details -->
          <div class="lg:col-span-5 space-y-8">
            <div>
              <span class="text-xs text-rose-600 font-bold uppercase tracking-wider block mb-2">Visit Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl text-gray-900 font-normal">
                Our Salon Location
              </h2>
              <p class="text-gray-600 text-sm mt-3">
                Conveniently located in G-8 Markaz, Islamabad near Lavish Restaurant.
              </p>
            </div>

            <div class="space-y-6">
              <!-- Address -->
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="text-sm font-bold text-gray-900 uppercase tracking-wider">Address</h4>
                  <p class="text-gray-700 text-sm mt-1 leading-relaxed">
                    {{ business.address }}
                  </p>
                  <p class="text-xs text-rose-600 font-medium mt-1">
                    Plus Code: {{ business.plusCode }}
                  </p>
                </div>
              </div>

              <!-- Phone -->
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="text-sm font-bold text-gray-900 uppercase tracking-wider">Phone & WhatsApp</h4>
                  <a
                    :href="`tel:${formattedTel}`"
                    class="text-rose-600 font-bold text-base hover:underline block mt-1"
                  >
                    {{ business.phone }}
                  </a>
                  <p class="text-xs text-gray-500">Direct bookings & inquiries</p>
                </div>
              </div>

              <!-- Accessibility -->
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="text-sm font-bold text-gray-900 uppercase tracking-wider">Accessibility</h4>
                  <p class="text-gray-700 text-sm mt-1">
                    Wheelchair accessible parking lot available for our guests.
                  </p>
                </div>
              </div>
            </div>

            <!-- Direction Button -->
            <div class="pt-2">
              <a
                :href="business.mapLink"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-full bg-rose-600 text-white font-medium text-sm shadow-md hover:bg-rose-700 transition-colors"
              >
                <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                <span>Get Directions on Google Maps</span>
              </a>
            </div>
          </div>

          <!-- Interactive Map / Info Card Frame -->
          <div class="lg:col-span-7 bg-white p-6 sm:p-8 rounded-3xl border border-rose-100 shadow-sm space-y-6">
            <div class="flex items-center justify-between border-b border-gray-100 pb-4">
              <div class="flex items-center gap-3">
                <div class="w-3 h-3 rounded-full bg-rose-500 animate-pulse"></div>
                <h3 class="font-serif text-lg font-semibold text-gray-900">Islamabad G-8 Markaz Branch</h3>
              </div>
              <span class="text-xs font-semibold text-gray-500 bg-gray-100 px-3 py-1 rounded-full">PK (Islamabad)</span>
            </div>

            <!-- Map Mockup Container -->
            <div class="relative w-full h-80 rounded-2xl bg-gray-100 overflow-hidden border border-gray-200 flex flex-col items-center justify-center p-6 text-center">
              <div class="absolute inset-0 bg-rose-50/40 pointer-events-none"></div>
              
              <div class="relative z-10 space-y-3">
                <div class="w-14 h-14 rounded-full bg-rose-600 text-white flex items-center justify-center mx-auto shadow-lg shadow-rose-300">
                  <UIcon name="i-lucide-map-pin" class="w-7 h-7" />
                </div>
                <h4 class="font-serif text-xl font-bold text-gray-900">Abelia Beauty Salon</h4>
                <p class="text-xs text-gray-600 max-w-sm mx-auto">
                  G-8 Markaz, Islamabad (Latitude: {{ business.latitude }}, Longitude: {{ business.longitude }})
                </p>
                <div class="pt-2">
                  <a
                    :href="business.mapLink"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-white text-rose-600 font-semibold text-xs border border-rose-200 shadow-sm hover:bg-rose-50 transition-colors"
                  >
                    <span>Open in Google Maps App</span>
                    <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5" />
                  </a>
                </div>
              </div>
            </div>

            <div class="bg-rose-50/60 rounded-xl p-4 text-xs text-gray-600 flex items-center justify-between">
              <span>Looking for bridal bookings or group packages?</span>
              <a :href="`tel:${formattedTel}`" class="font-bold text-rose-600 hover:underline">Call Us Today</a>
            </div>
          </div>

        </div>

      </div>
    </section>

    <!-- Final Call To Action Banner -->
    <section id="contact" class="py-20 bg-gradient-to-r from-rose-600 via-rose-700 to-pink-700 text-white relative overflow-hidden">
      <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10 space-y-6">
        <h2 class="font-serif text-3xl sm:text-5xl font-normal leading-tight">
          Ready for Your Beauty Transformation?
        </h2>
        <p class="text-rose-100 text-base sm:text-lg max-w-2xl mx-auto font-light">
          Book your haircut, Nikkah glam, lowlights, or pampering manicure session with Sadia & her expert team today.
        </p>

        <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
          <a
            :href="`tel:${formattedTel}`"
            class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-full bg-white text-rose-700 font-bold text-base shadow-xl hover:bg-rose-50 transition-all active:scale-95"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-600" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="business.mapLink"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full bg-rose-800/60 text-white font-medium text-base border border-rose-400/40 hover:bg-rose-800 transition-colors"
          >
            <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
            <span>Find Us in Islamabad</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-16 border-t border-gray-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-10 mb-12">
          
          <!-- Col 1: Brand Info -->
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-full bg-rose-600 text-white font-serif font-bold flex items-center justify-center">
                A
              </div>
              <span class="font-serif text-lg font-semibold text-white">
                Abelia Beauty Salon & Institute
              </span>
            </div>
            <p class="text-gray-400 text-xs sm:text-sm leading-relaxed max-w-sm">
              Islamabad’s trusted salon for soft Nikkah makeup, hair protein treatments, lowlights, haircuts, and beauty masterclasses led by Sadia.
            </p>
            <p class="text-xs text-rose-400 font-medium">
              ★ {{ business.rating }} Rating based on {{ business.reviewCount }} Google Reviews
            </p>
          </div>

          <!-- Col 2: Navigation Links -->
          <div class="md:col-span-3 space-y-3">
            <p class="text-xs font-bold text-white uppercase tracking-wider">Quick Navigation</p>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Sadia & Salon</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Salon Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Directions</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Summary -->
          <div class="md:col-span-4 space-y-3">
            <p class="text-xs font-bold text-white uppercase tracking-wider">Contact Details</p>
            <p class="text-xs text-gray-300">
              Lavish Restaurant Area, G-8 Markaz, Islamabad, 44000, Pakistan
            </p>
            <p class="text-xs">
              Phone: <a :href="`tel:${formattedTel}`" class="text-rose-400 font-bold hover:underline">{{ business.phone }}</a>
            </p>
            <p class="text-xs text-gray-500">
              Hours: Tue-Sun 11:00 AM – 8:00 PM (Mon & Wed Closed)
            </p>
          </div>

        </div>

        <!-- Bottom Copyright -->
        <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>© 2026 {{ business.title }}. All rights reserved.</p>
          <a :href="business.mapLink" target="_blank" class="hover:text-gray-300 transition-colors">
            View Google Maps Profile
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const business = {
  title: 'Abelia Beauty Salon and Institute by sadia',
  shortTitle: 'Abelia Beauty Salon & Institute',
  ownerName: 'Sadia',
  category: 'Beauty salon',
  address: 'Lavish resturent, G-8 Markaz G-8, Islamabad, 44000, Pakistan',
  completeAddress: {
    street: 'Lavish resturent',
    borough: 'G-8 Markaz G-8',
    city: 'Islamabad',
    postalCode: '44000',
    country: 'Pakistan'
  },
  phone: '+92 307 5729000',
  phoneClean: '+923075729000',
  plusCode: 'M2XX+G6 Islamabad, Pakistan',
  reviewCount: 196,
  reviewRating: 4.4,
  reviewsPerRating: {
    '5': 153,
    '4': 13,
    '3': 4,
    '2': 2,
    '1': 24
  },
  latitude: 33.6988704,
  longitude: 73.0480642,
  mapLink: 'https://www.google.com/maps/place/Abelia+Beauty+Salon+and+Institute+by+sadia/data=!4m7!3m6!1s0x38dfbfd402313df9:0x9d915da0567b2226!8m2!3d33.6988704!4d73.0480642!16s%2Fg%2F11gy29jzn7!19sChIJ-T0xAtS_3zgRJiJ7VqBdkZ0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  openHours: [
    { day: 'Monday', hours: 'Closed', isOpen: false },
    { day: 'Tuesday', hours: '11:00 AM – 8:00 PM', isOpen: true },
    { day: 'Wednesday', hours: 'Closed', isOpen: false },
    { day: 'Thursday', hours: '11:00 AM – 8:00 PM', isOpen: true },
    { day: 'Friday', hours: '11:00 AM – 8:00 PM', isOpen: true },
    { day: 'Saturday', hours: '11:00 AM – 8:00 PM', isOpen: true },
    { day: 'Sunday', hours: '11:00 AM – 8:00 PM', isOpen: true }
  ],
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdU-ueH2Dtnt8l_5xS9y7ioF4EcvlN22Cf0Ibe8xJEcKtQHtR3XGDaP1o0BerW8iM6DpW6aUMJhUf_lVCMpSEnc0w5DLan7fJlEEuyjyMHFtf5YZRqeVSMxYwM03_zZYmVLOcZf=w408-h611-k-no',
  timezone: 'Asia/Karachi',
  attributes: [
    { name: 'Wheelchair accessible parking lot', icon: 'i-lucide-accessibility' }
  ],
  userReviews: [
    {
      name: 'samz Turk',
      profilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUG83IrEM5o7mzy38YWn7cJT9IRs0fQbuctjE_X1TSo1Pg9X_LO=s120-c-rp-mo-br100',
      rating: 5,
      text: 'It was my 4th visit and like before their services are excellent.. staff is well trained & quick... The owner Sadia & staff welcome you with smile & gave you a princess treatment during your services...\nTheir manicure & pedicure is so good...\nIf you want lowlights & highlights this is the best place for it.. Sadia is expert in all hair treatments...rates of service are so economical... Highly recommend...',
      when: 'a month ago',
      images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLexZwHvTORNxnpQubITesvekc8cS-L8QX8Mjmfa5JkYr9ijlcwRYY-bw8ConmX-qRQ4YTSLr-dzAQ2yng3SJs0r7rywseT5d3Y70Z2K8MZLUU2RsEkINQ6327Fo44VK8PvnmSc_Zaj3rz3q=k-no'
      ]
    },
    {
      name: 'Hafsa Tariq',
      profilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJ4DP4OAwlbyu2I87kdAgYF8MFhO-X8Tah0GGm9qE-vqdiDsA=s120-c-rp-mo-br100',
      rating: 5,
      text: "I had my Nikkah look done by Abelia Beauty Salon and I couldn't have asked for better! They gave me such a soft, elegant and natural glam that looked perfect in person and in pictures. My hair, makeup and dupatta setting stayed flawless throughout the event. The team was so polite, calm and professional, they made me feel so relaxed on my big day. Highly recommended for brides who want a classy, timeless Nikkah look.",
      when: '2 weeks ago',
      images: []
    },
    {
      name: 'Nida Gul',
      profilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUw_asbOONJXNizMGLXiwgm_8pcyY0U9jSkkw14McfxmKGhw9o=s120-c-rp-mo-ba12-br100',
      rating: 5,
      text: 'Loved my haircut . Took 2 deals from them. Services were extremely professional. Definitely coming back for more.. The owner was so sweet and explaining everything by herself. They definitely know what they are doing. Anita deserves a round of applause for giving me best ever haircut.. Love it. Keep it up.',
      when: '2 months ago',
      images: []
    },
    {
      name: 'Sundas Abbasi',
      profilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJuvMXXvX5R-AUBvvdn8kBMLf9kHNtBfGLIp-ahpZXdODy8_Q=s120-c-rp-mo-br100',
      rating: 5,
      text: 'Had a wonderful experience at Abelia Salon! I got a haircut, blow-dry, and protein treatment, and I absolutely loved the results. ✨ Sadia and her staff are very professional, friendly, and welcoming. My hair feels so smooth, healthy, and beautifully styled. Really happy with the overall service and experience.',
      when: '2 months ago',
      images: []
    },
    {
      name: 'Maria Riaz Yousafzai',
      profilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUHtL_uBX_ldEpQkMQLHnT-2_uFoLzxX8p1lAZLcArureyiETkheg=s120-c-rp-mo-br100',
      rating: 5,
      text: 'Sadia and her entire staff are highly cooperative. I had to go to an important event and the MUA I booked ruined my makeup. I called Sadia, and she quickly did my makeup. She is highly skilled, Ma Shaa Allah. I got lots of compliments!',
      when: '2 months ago',
      images: []
    }
  ],
  services: [
    {
      title: 'Bridal & Nikkah Glam',
      description: 'Soft, elegant, and natural bridal makeup, hairstyle crafting, and dupatta setting tailored for your special day.',
      icon: 'i-lucide-sparkles',
      tag: 'Most Popular'
    },
    {
      title: 'Expert Hair Care & Coloring',
      description: 'Precision haircuts, protein treatments, lowlights, highlights, blow-dry, and restorative hair therapies by Sadia.',
      icon: 'i-lucide-scissors',
      tag: 'Specialty'
    },
    {
      title: 'Luxury Manicure & Pedicure',
      description: 'Deep cleansing hand and foot spa treatments for smooth, radiant skin and flawlessly groomed nails.',
      icon: 'i-lucide-heart-handshake',
      tag: 'Customer Favorite'
    },
    {
      title: 'Event & Party Makeup',
      description: 'Flawless makeup transformations for dinners, weddings, and formal events designed to complement your features.',
      icon: 'i-lucide-wand-2',
      tag: 'Glamour'
    },
    {
      title: 'Beauty Institute Training',
      description: 'Professional beautician training courses and hands-on workshops taught by Sadia and expert instructors.',
      icon: 'i-lucide-graduation-cap',
      tag: 'Certification'
    },
    {
      title: 'Custom Salon Package Deals',
      description: 'Affordable, curated beauty bundles combining hair care, facial treatments, manicures, and styling.',
      icon: 'i-lucide-gift',
      tag: 'Economical'
    }
  ]
}

useSeoMeta({
  title: `${business.title} | Premier Beauty & Bridal Studio in Islamabad`,
  description: `Abelia Beauty Salon and Institute by Sadia in G-8 Markaz, Islamabad offers expert bridal & Nikkah makeup, hair treatments, manicure, pedicure, and professional beautician courses.`,
  ogTitle: `${business.title} - Islamabad`,
  ogDescription: `Premier beauty salon & institute by Sadia in G-8 Markaz, Islamabad. Rated 4.4 stars from 196+ reviews for bridal glam, hair care & pedicure.`,
  ogImage: business.thumbnail,
})

// MANDATORY: Never remove or modify this call.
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

const isMobileMenuOpen = ref(false)
const activeReviewTab = ref('all')

const currentDayName = ref('')

onMounted(() => {
  try {
    const today = new Date().toLocaleDateString('en-US', {
      timeZone: business.timezone,
      weekday: 'long'
    })
    currentDayName.value = today
  } catch (e) {
    currentDayName.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

const isTodayOpen = computed(() => {
  if (!currentDayName.value) return true
  const todaySchedule = business.openHours.find(h => h.day.toLowerCase() === currentDayName.value.toLowerCase())
  return todaySchedule ? todaySchedule.isOpen : true
})

const googleMapsEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${business.latitude},${business.longitude}&z=16&output=embed`
})
</script>

<template>
  <div class="min-h-screen bg-stone-50 text-stone-900 font-sans antialiased selection:bg-rose-200 selection:text-rose-900">
    
    <!-- TOP ANNOUNCEMENT BAR -->
    <div class="bg-rose-900 text-rose-50 text-xs sm:text-sm py-2 px-4 text-center font-medium flex items-center justify-center gap-2">
      <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
      <span>Walk-ins & Appointments Welcome at G-8 Markaz, Islamabad</span>
      <span class="hidden md:inline">•</span>
      <a :href="`tel:${business.phoneClean}`" class="hidden md:inline font-semibold hover:underline flex items-center gap-1">
        <UIcon name="i-lucide-phone" class="w-3.5 h-3.5" />
        {{ business.phone }}
      </a>
    </div>

    <!-- HEADER / NAVIGATION -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- LOGO & BRAND -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-11 h-11 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center font-serif text-2xl font-bold border border-rose-200 shadow-xs group-hover:bg-rose-700 group-hover:text-white transition-colors duration-300">
            A
          </div>
          <div>
            <span class="block font-serif text-xl sm:text-2xl font-bold tracking-tight text-stone-900 group-hover:text-rose-700 transition-colors">
              Abelia Salon
            </span>
            <span class="block text-xs font-medium text-rose-600 tracking-wider uppercase">
              & Institute by Sadia
            </span>
          </div>
        </a>

        <!-- DESKTOP NAVIGATION -->
        <nav class="hidden md:flex items-center gap-8 font-medium text-sm text-stone-700">
          <a href="#about" class="hover:text-rose-700 transition-colors">About Sadia</a>
          <a href="#services" class="hover:text-rose-700 transition-colors">Services & Deals</a>
          <a href="#reviews" class="hover:text-rose-700 transition-colors">Reviews (196)</a>
          <a href="#hours" class="hover:text-rose-700 transition-colors">Opening Hours</a>
          <a href="#location" class="hover:text-rose-700 transition-colors">Find Us</a>
        </nav>

        <!-- CTA BUTTONS -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="`tel:${business.phoneClean}`"
            class="inline-flex items-center gap-2 bg-rose-700 hover:bg-rose-800 text-white font-semibold text-sm px-5 py-2.5 rounded-full shadow-sm hover:shadow transition-all duration-200 active:scale-95"
          >
            <UIcon name="i-lucide-phone-call" class="w-4 h-4" />
            <span>Call to Book</span>
          </a>
        </div>

        <!-- MOBILE MENU BUTTON -->
        <button
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden"
          aria-label="Toggle Navigation Menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- MOBILE MENU DROPDOWN -->
      <div v-if="isMobileMenuOpen" class="md:hidden border-b border-stone-200 bg-white px-4 pt-3 pb-6 space-y-3">
        <a
          href="#about"
          @click="isMobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-800 hover:text-rose-700 border-b border-stone-100"
        >
          About Sadia
        </a>
        <a
          href="#services"
          @click="isMobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-800 hover:text-rose-700 border-b border-stone-100"
        >
          Services & Deals
        </a>
        <a
          href="#reviews"
          @click="isMobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-800 hover:text-rose-700 border-b border-stone-100"
        >
          Reviews (4.4 ★)
        </a>
        <a
          href="#hours"
          @click="isMobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-800 hover:text-rose-700 border-b border-stone-100"
        >
          Opening Hours
        </a>
        <a
          href="#location"
          @click="isMobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-800 hover:text-rose-700 border-b border-stone-100"
        >
          Location & Map
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <a
            :href="`tel:${business.phoneClean}`"
            class="w-full text-center bg-rose-700 text-white font-semibold py-3 rounded-xl shadow-xs"
          >
            Call {{ business.phone }}
          </a>
          <a
            :href="business.mapLink"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full text-center bg-stone-100 text-stone-800 font-semibold py-3 rounded-xl"
          >
            Get Directions
          </a>
        </div>
      </div>
    </header>

    <!-- HERO SECTION -->
    <section class="relative bg-gradient-to-b from-rose-50/70 via-white to-stone-50 pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
      <!-- DECORATIVE BG ELEMENTS -->
      <div class="absolute top-10 left-1/2 -translate-x-1/2 w-full max-w-7xl h-96 pointer-events-none opacity-40 blur-3xl">
        <div class="absolute top-0 right-10 w-96 h-96 bg-rose-200 rounded-full mix-blend-multiply"></div>
        <div class="absolute bottom-0 left-10 w-96 h-96 bg-amber-100 rounded-full mix-blend-multiply"></div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
          
          <!-- HERO TEXT CONTENT -->
          <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
            
            <!-- BADGE -->
            <div class="inline-flex items-center gap-2 bg-rose-100/80 border border-rose-200 px-3.5 py-1.5 rounded-full text-rose-800 text-xs sm:text-sm font-semibold tracking-wide">
              <span class="flex h-2 w-2 rounded-full bg-rose-600"></span>
              <span>Islamabad's Trusted Beauty Destination</span>
            </div>

            <!-- MAIN HEADLINE -->
            <h1 class="font-serif text-3xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 leading-tight sm:leading-tight">
              Princess Treatment &amp; <span class="text-rose-700 italic">Flawless Glam</span> by Sadia
            </h1>

            <!-- SUBTEXT -->
            <p class="text-base sm:text-lg text-stone-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
              Step into Abelia Beauty Salon &amp; Institute in G-8 Markaz. From timeless Nikkah bridal styling to expert hair coloring, manicures, and professional beauty training — experience warm hospitality and personalized care.
            </p>

            <!-- RATING HIGHLIGHT BADGE -->
            <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
              <div class="flex items-center gap-3 bg-white px-4 py-2.5 rounded-2xl shadow-xs border border-stone-200/80">
                <div class="flex items-center text-amber-500 font-bold text-lg">
                  <span>{{ business.reviewRating }}</span>
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400 text-amber-400 ml-1" />
                </div>
                <div class="h-6 w-px bg-stone-200"></div>
                <div class="text-left text-xs text-stone-600">
                  <span class="font-semibold block text-stone-900">{{ business.reviewCount }}+ Google Reviews</span>
                  <span>Verified 5-Star Feedback</span>
                </div>
              </div>

              <div class="flex items-center gap-2 text-xs font-medium text-emerald-700 bg-emerald-50 px-3 py-2 rounded-xl border border-emerald-200/60">
                <UIcon name="i-lucide-clock" class="w-4 h-4 text-emerald-600" />
                <span>{{ isTodayOpen ? 'Open Today in G-8 Markaz' : 'Opens Next Working Day' }}</span>
              </div>
            </div>

            <!-- ACTION BUTTONS -->
            <div class="pt-4 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <a
                :href="`tel:${business.phoneClean}`"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-rose-700 hover:bg-rose-800 text-white font-semibold text-base px-8 py-3.5 rounded-full shadow-md hover:shadow-lg transition-all duration-200"
              >
                <UIcon name="i-lucide-phone" class="w-5 h-5" />
                <span>Call {{ business.phone }}</span>
              </a>
              <a
                href="#services"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-stone-50 text-stone-800 font-semibold text-base px-8 py-3.5 rounded-full border border-stone-300 shadow-xs transition-all duration-200"
              >
                <span>View Salon Services</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4 text-stone-500" />
              </a>
            </div>

            <!-- TRUST METRICS -->
            <div class="pt-6 grid grid-cols-3 gap-4 border-t border-stone-200/60 max-w-lg mx-auto lg:mx-0 text-center lg:text-left">
              <div>
                <span class="block text-xl sm:text-2xl font-bold font-serif text-stone-900">153+</span>
                <span class="text-xs text-stone-500">5-Star Ratings</span>
              </div>
              <div>
                <span class="block text-xl sm:text-2xl font-bold font-serif text-stone-900">100%</span>
                <span class="text-xs text-stone-500">Dedicated Care</span>
              </div>
              <div>
                <span class="block text-xl sm:text-2xl font-bold font-serif text-stone-900">G-8</span>
                <span class="text-xs text-stone-500">Markaz, Islamabad</span>
              </div>
            </div>

          </div>

          <!-- HERO VISUAL / CARD -->
          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              
              <!-- BACKDROP SHADOW CARD -->
              <div class="absolute -inset-2 bg-gradient-to-tr from-rose-200 to-amber-100 rounded-3xl blur-xl opacity-70 transform rotate-1"></div>

              <!-- MAIN SALON IMAGE CARD -->
              <div class="relative bg-white rounded-3xl overflow-hidden border border-stone-200 shadow-xl">
                <img
                  :src="business.thumbnail"
                  :alt="business.title"
                  class="w-full h-80 sm:h-96 object-cover object-center"
                  loading="eager"
                />
                
                <!-- CARD OVERLAY CONTENT -->
                <div class="p-6 bg-white space-y-4">
                  <div class="flex items-start justify-between gap-4">
                    <div>
                      <h3 class="font-serif font-bold text-lg text-stone-900">Abelia Beauty Salon &amp; Institute</h3>
                      <p class="text-xs text-stone-500">Supervised directly by Sadia</p>
                    </div>
                    <span class="bg-rose-100 text-rose-800 text-xs font-semibold px-2.5 py-1 rounded-full border border-rose-200">
                      Top Rated
                    </span>
                  </div>

                  <div class="space-y-2 text-xs text-stone-600 border-t border-stone-100 pt-3">
                    <div class="flex items-center gap-2">
                      <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-600 shrink-0" />
                      <span>Lavish Restaurant Building, G-8 Markaz, Islamabad</span>
                    </div>
                    <div class="flex items-center gap-2">
                      <UIcon name="i-lucide-sparkles" class="w-4 h-4 text-amber-500 shrink-0" />
                      <span>Specialist in Nikkah Look, Haircuts &amp; Protein Treatments</span>
                    </div>
                    <div class="flex items-center gap-2">
                      <UIcon name="i-lucide-accessibility" class="w-4 h-4 text-emerald-600 shrink-0" />
                      <span>Wheelchair Accessible Parking Available</span>
                    </div>
                  </div>

                  <!-- DIRECT CALL CTA IN CARD -->
                  <a
                    :href="`tel:${business.phoneClean}`"
                    class="block w-full text-center bg-stone-900 hover:bg-rose-700 text-white font-semibold text-xs py-3 rounded-xl transition-colors duration-200"
                  >
                    Book Your Appointment Today
                  </a>
                </div>
              </div>

              <!-- FLOATING TESTIMONIAL SNAPSHOT -->
              <div class="hidden sm:flex absolute -bottom-6 -left-6 bg-white border border-stone-200 shadow-lg p-4 rounded-2xl max-w-xs items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center font-bold text-sm shrink-0">
                  ★
                </div>
                <div class="text-xs">
                  <p class="text-stone-800 font-medium line-clamp-2">"Gave me a princess treatment during services... highly recommend!"</p>
                  <span class="text-stone-400 block text-[10px] mt-1">— samz Turk (Google Review)</span>
                </div>
              </div>

            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- TRUST & ATTRIBUTES STRIP -->
    <section class="bg-white border-y border-stone-200 py-8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="p-3 rounded-2xl bg-stone-50 border border-stone-100 flex flex-col items-center justify-center">
            <UIcon name="i-lucide-award" class="w-7 h-7 text-rose-700 mb-2" />
            <h4 class="font-semibold text-stone-900 text-sm">4.4 Star Rating</h4>
            <p class="text-xs text-stone-500">From 196 Google Reviews</p>
          </div>
          <div class="p-3 rounded-2xl bg-stone-50 border border-stone-100 flex flex-col items-center justify-center">
            <UIcon name="i-lucide-user-check" class="w-7 h-7 text-rose-700 mb-2" />
            <h4 class="font-semibold text-stone-900 text-sm">Supervised by Sadia</h4>
            <p class="text-xs text-stone-500">Personal Care & Expert Advice</p>
          </div>
          <div class="p-3 rounded-2xl bg-stone-50 border border-stone-100 flex flex-col items-center justify-center">
            <UIcon name="i-lucide-heart" class="w-7 h-7 text-rose-700 mb-2" />
            <h4 class="font-semibold text-stone-900 text-sm">Economical Rates</h4>
            <p class="text-xs text-stone-500">High Quality Beauty Deals</p>
          </div>
          <div class="p-3 rounded-2xl bg-stone-50 border border-stone-100 flex flex-col items-center justify-center">
            <UIcon name="i-lucide-accessibility" class="w-7 h-7 text-rose-700 mb-2" />
            <h4 class="font-semibold text-stone-900 text-sm">Accessible Venue</h4>
            <p class="text-xs text-stone-500">Wheelchair Accessible Parking</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ABOUT SECTION -->
    <section id="about" class="py-16 sm:py-24 bg-stone-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-12 gap-12 items-center">
          
          <!-- IMAGE SIDE -->
          <div class="lg:col-span-5 order-2 lg:order-1">
            <div class="relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden border border-stone-200 shadow-md bg-stone-200">
                <img
                  :src="business.thumbnail"
                  alt="Abelia Salon and Institute"
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-rose-900 text-white p-6 rounded-3xl shadow-xl hidden sm:block max-w-xs">
                <p class="font-serif text-lg font-bold">"Sadia &amp; her staff welcome you with a smile &amp; princess treatment."</p>
                <span class="text-xs text-rose-200 block mt-2">— Verified Customer Feedback</span>
              </div>
            </div>
          </div>

          <!-- CONTENT SIDE -->
          <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
            <div class="inline-block text-rose-700 font-semibold text-xs tracking-widest uppercase">
              Welcome to Abelia Salon
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight leading-tight">
              Where Beauty Meets Expertise &amp; Gentle Care in G-8 Markaz
            </h2>
            <p class="text-stone-600 text-base leading-relaxed">
              At <strong>Abelia Beauty Salon and Institute by Sadia</strong>, every client is treated to a personalized, soothing beauty experience. Located at G-8 Markaz in Islamabad, Sadia and her dedicated staff deliver top-tier bridal looks, hair treatments, and manicures/pedicures in a warm, welcoming environment.
            </p>

            <div class="grid sm:grid-cols-2 gap-4 pt-2">
              <div class="p-4 bg-white rounded-2xl border border-stone-200/80 shadow-xs space-y-1">
                <div class="flex items-center gap-2 text-rose-700 font-semibold text-sm">
                  <UIcon name="i-lucide-sparkles" class="w-4 h-4" />
                  <span>Bridal &amp; Nikkah Specialists</span>
                </div>
                <p class="text-xs text-stone-500 leading-normal">
                  Soft, elegant, and natural glam crafted to last through your special event.
                </p>
              </div>

              <div class="p-4 bg-white rounded-2xl border border-stone-200/80 shadow-xs space-y-1">
                <div class="flex items-center gap-2 text-rose-700 font-semibold text-sm">
                  <UIcon name="i-lucide-scissors" class="w-4 h-4" />
                  <span>Custom Hair Treatments</span>
                </div>
                <p class="text-xs text-stone-500 leading-normal">
                  Protein treatments, highlights, lowlights, and precise haircuts tailored for healthy hair.
                </p>
              </div>

              <div class="p-4 bg-white rounded-2xl border border-stone-200/80 shadow-xs space-y-1">
                <div class="flex items-center gap-2 text-rose-700 font-semibold text-sm">
                  <UIcon name="i-lucide-graduation-cap" class="w-4 h-4" />
                  <span>Beauty Institute</span>
                </div>
                <p class="text-xs text-stone-500 leading-normal">
                  Professional salon training and beautician skills directly guided by Sadia.
                </p>
              </div>

              <div class="p-4 bg-white rounded-2xl border border-stone-200/80 shadow-xs space-y-1">
                <div class="flex items-center gap-2 text-rose-700 font-semibold text-sm">
                  <UIcon name="i-lucide-smile" class="w-4 h-4" />
                  <span>Economical Pricing</span>
                </div>
                <p class="text-xs text-stone-500 leading-normal">
                  High quality services and package deals designed to remain accessible for everyone.
                </p>
              </div>
            </div>

            <div class="pt-2 flex items-center gap-4">
              <a
                :href="`tel:${business.phoneClean}`"
                class="inline-flex items-center gap-2 bg-stone-900 hover:bg-rose-700 text-white font-semibold text-sm px-6 py-3 rounded-full transition-colors"
              >
                <UIcon name="i-lucide-phone" class="w-4 h-4" />
                <span>Contact Salon Direct</span>
              </a>
              <a
                href="#reviews"
                class="text-sm font-semibold text-stone-700 hover:text-rose-700 underline underline-offset-4"
              >
                Read Customer Stories
              </a>
            </div>

          </div>

        </div>
      </div>
    </section>

    <!-- SERVICES & OFFERINGS SECTION -->
    <section id="services" class="py-16 sm:py-24 bg-white border-t border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <!-- SECTION HEADER -->
        <div class="text-center max-w-3xl mx-auto space-y-4">
          <span class="text-rose-700 font-semibold text-xs tracking-widest uppercase">Our Signature Services</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
            Tailored Beauty Treatments &amp; Salon Packages
          </h2>
          <p class="text-stone-600 text-base">
            From emergency glam makeup to restorative protein hair treatments and relaxing spa pedicures, explore our range of professional beauty services in Islamabad.
          </p>
        </div>

        <!-- SERVICES GRID -->
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div
            v-for="(service, idx) in business.services"
            :key="idx"
            class="group bg-stone-50 rounded-3xl p-8 border border-stone-200/80 hover:border-rose-300 hover:shadow-xl transition-all duration-300 relative flex flex-col justify-between"
          >
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <div class="w-12 h-12 rounded-2xl bg-rose-100 text-rose-700 flex items-center justify-center group-hover:bg-rose-700 group-hover:text-white transition-colors duration-300">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <span class="text-xs font-semibold px-3 py-1 rounded-full bg-white text-stone-700 border border-stone-200 shadow-2xs">
                  {{ service.tag }}
                </span>
              </div>

              <h3 class="font-serif font-bold text-xl text-stone-900 group-hover:text-rose-800 transition-colors">
                {{ service.title }}
              </h3>

              <p class="text-sm text-stone-600 leading-relaxed">
                {{ service.description }}
              </p>
            </div>

            <div class="pt-6 border-t border-stone-200/60 mt-6 flex items-center justify-between">
              <span class="text-xs font-medium text-stone-500">Available by Appointment</span>
              <a
                :href="`tel:${business.phoneClean}`"
                class="inline-flex items-center gap-1 text-xs font-bold text-rose-700 group-hover:translate-x-1 transition-transform"
              >
                <span>Book Service</span>
                <UIcon name="i-lucide-chevron-right" class="w-4 h-4" />
              </a>
            </div>
          </div>
        </div>

        <!-- PACKAGE DEALS BANNER -->
        <div class="bg-gradient-to-r from-rose-900 to-stone-900 text-white rounded-3xl p-8 sm:p-10 flex flex-col md:flex-row items-center justify-between gap-6 shadow-xl">
          <div class="space-y-2 text-center md:text-left">
            <span class="inline-block bg-rose-700 text-white text-xs font-semibold px-3 py-1 rounded-full">Special Salon Deals</span>
            <h3 class="font-serif text-2xl sm:text-3xl font-bold">Ask Sadia About Our Multi-Service Bundles</h3>
            <p class="text-rose-100 text-sm max-w-xl">
              Take advantage of economical haircut, blow-dry, manicure, and facial package deals. Call now to learn today's best offers.
            </p>
          </div>
          <a
            :href="`tel:${business.phoneClean}`"
            class="bg-white hover:bg-rose-50 text-stone-900 font-semibold px-6 py-3.5 rounded-full whitespace-nowrap shadow-md transition-colors shrink-0"
          >
            Inquire About Deals
          </a>
        </div>

      </div>
    </section>

    <!-- CUSTOMER REVIEWS SECTION -->
    <section id="reviews" class="py-16 sm:py-24 bg-stone-50 border-t border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <!-- SECTION HEADER -->
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6">
          <div class="space-y-3 max-w-2xl">
            <span class="text-rose-700 font-semibold text-xs tracking-widest uppercase">Verified Google Reviews</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Loved by Brides &amp; Clients Across Islamabad
            </h2>
            <p class="text-stone-600 text-base">
              Read real, unedited reviews from women who experienced our Nikkah makeup, haircut styling, manicure/pedicures, and emergency transformations.
            </p>
          </div>

          <!-- OVERALL RATING BOX -->
          <div class="bg-white p-6 rounded-3xl border border-stone-200 shadow-xs flex items-center gap-6 shrink-0">
            <div class="text-center">
              <span class="block text-4xl font-bold font-serif text-stone-900">4.4</span>
              <div class="flex text-amber-400 my-1 justify-center">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
              </div>
              <span class="text-xs text-stone-500 font-medium">196 Total Reviews</span>
            </div>
            <div class="h-12 w-px bg-stone-200"></div>
            <div class="space-y-1 text-xs text-stone-600">
              <div class="flex items-center gap-2">
                <span class="w-8">5 ★</span>
                <div class="w-24 h-2 bg-stone-100 rounded-full overflow-hidden">
                  <div class="bg-amber-400 h-full w-[78%]"></div>
                </div>
                <span class="font-semibold">153</span>
              </div>
              <div class="flex items-center gap-2">
                <span class="w-8">4 ★</span>
                <div class="w-24 h-2 bg-stone-100 rounded-full overflow-hidden">
                  <div class="bg-amber-400 h-full w-[10%]"></div>
                </div>
                <span class="font-semibold">13</span>
              </div>
            </div>
          </div>
        </div>

        <!-- REVIEWS CARDS GRID -->
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="(review, index) in business.userReviews"
            :key="index"
            class="bg-white rounded-3xl p-6 border border-stone-200/90 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between space-y-4"
          >
            <div class="space-y-3">
              <!-- RATING STARS & DATE -->
              <div class="flex items-center justify-between">
                <div class="flex text-amber-400">
                  <UIcon v-for="s in review.rating" :key="s" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <span class="text-xs text-stone-400 font-medium">{{ review.when }}</span>
              </div>

              <!-- REVIEW TEXT -->
              <p class="text-sm text-stone-700 leading-relaxed whitespace-pre-line italic">
                "{{ review.text }}"
              </p>
            </div>

            <!-- OPTIONAL REVIEW IMAGES -->
            <div v-if="review.images && review.images.length > 0" class="pt-2">
              <img
                :src="review.images[0]"
                alt="Client Review Photo"
                class="w-full h-32 object-cover rounded-xl border border-stone-200"
                loading="lazy"
              />
            </div>

            <!-- AUTHOR INFO -->
            <div class="flex items-center gap-3 pt-4 border-t border-stone-100">
              <img
                :src="review.profilePicture"
                :alt="review.name"
                class="w-10 h-10 rounded-full object-cover border border-stone-200"
                loading="lazy"
              />
              <div>
                <h4 class="font-semibold text-sm text-stone-900">{{ review.name }}</h4>
                <span class="text-xs text-emerald-700 flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle" class="w-3 h-3" />
                  Verified Google Review
                </span>
              </div>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- OPENING HOURS & TIMINGS -->
    <section id="hours" class="py-16 sm:py-24 bg-white border-t border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-5 space-y-6">
            <span class="text-rose-700 font-semibold text-xs tracking-widest uppercase">Plan Your Visit</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Weekly Salon Timings &amp; Schedules
            </h2>
            <p class="text-stone-600 text-base">
              Abelia Salon operates five days a week from 11:00 AM to 8:00 PM. Please note we remain <strong>closed on Mondays &amp; Wednesdays</strong>.
            </p>

            <div class="p-5 rounded-2xl bg-rose-50/80 border border-rose-200 text-xs text-rose-900 space-y-2">
              <div class="flex items-center gap-2 font-semibold text-sm">
                <UIcon name="i-lucide-info" class="w-4 h-4 text-rose-700" />
                <span>Appointment Recommendations</span>
              </div>
              <p>
                For Nikkah/Bridal makeup or complex hair coloring (highlights &amp; protein treatments), calling in advance is strongly recommended.
              </p>
            </div>

            <a
              :href="`tel:${business.phoneClean}`"
              class="inline-flex items-center gap-2 bg-rose-700 hover:bg-rose-800 text-white font-semibold text-sm px-6 py-3 rounded-full transition-colors shadow-xs"
            >
              <UIcon name="i-lucide-calendar-check" class="w-4 h-4" />
              <span>Reserve a Slot via Phone</span>
            </a>
          </div>

          <div class="lg:col-span-7">
            <div class="bg-stone-50 rounded-3xl p-6 sm:p-8 border border-stone-200 shadow-sm space-y-4">
              <h3 class="font-serif font-bold text-xl text-stone-900 flex items-center justify-between">
                <span>Business Opening Hours</span>
                <span class="text-xs font-sans font-semibold text-stone-500 uppercase">Timezone: Islamabad (PKT)</span>
              </h3>

              <div class="divide-y divide-stone-200/80">
                <div
                  v-for="item in business.openHours"
                  :key="item.day"
                  :class="[
                    'py-3.5 px-4 rounded-xl flex items-center justify-between transition-colors',
                    currentDayName.toLowerCase() === item.day.toLowerCase()
                      ? 'bg-rose-100/70 text-rose-900 font-semibold border border-rose-200'
                      : 'hover:bg-stone-100'
                  ]"
                >
                  <div class="flex items-center gap-3">
                    <span class="w-2.5 h-2.5 rounded-full" :class="item.isOpen ? 'bg-emerald-500' : 'bg-stone-300'"></span>
                    <span class="text-sm font-medium">{{ item.day }}</span>
                    <span v-if="currentDayName.toLowerCase() === item.day.toLowerCase()" class="text-[10px] uppercase tracking-wider bg-rose-700 text-white px-2 py-0.5 rounded-full">
                      Today
                    </span>
                  </div>

                  <div class="text-sm font-medium">
                    <span v-if="item.isOpen" class="text-stone-800">{{ item.hours }}</span>
                    <span v-else class="text-rose-700 font-semibold">Closed</span>
                  </div>
                </div>
              </div>

            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- LOCATION & MAP SECTION -->
    <section id="location" class="py-16 sm:py-24 bg-stone-50 border-t border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <div class="text-center max-w-3xl mx-auto space-y-4">
          <span class="text-rose-700 font-semibold text-xs tracking-widest uppercase">Location &amp; Access</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
            Conveniently Located in G-8 Markaz, Islamabad
          </h2>
          <p class="text-stone-600 text-base">
            Find us inside the Lavish Restaurant building in G-8 Markaz. Convenient wheelchair-accessible parking is available on site.
          </p>
        </div>

        <div class="grid lg:grid-cols-12 gap-8 items-start">
          
          <!-- ADDRESS & DETAILS CARD -->
          <div class="lg:col-span-5 bg-white rounded-3xl p-8 border border-stone-200 shadow-sm space-y-6">
            
            <div class="space-y-4">
              <div class="flex items-start gap-3">
                <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-serif font-bold text-lg text-stone-900">Salon Address</h4>
                  <p class="text-sm text-stone-600 mt-1 leading-relaxed">
                    {{ business.address }}
                  </p>
                  <p class="text-xs text-stone-400 mt-1">Plus Code: {{ business.plusCode }}</p>
                </div>
              </div>

              <div class="flex items-start gap-3 pt-4 border-t border-stone-100">
                <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-serif font-bold text-lg text-stone-900">Phone &amp; Inquiries</h4>
                  <a
                    :href="`tel:${business.phoneClean}`"
                    class="text-sm font-semibold text-rose-700 hover:underline block mt-1"
                  >
                    {{ business.phone }}
                  </a>
                  <p class="text-xs text-stone-500">Call for appointments or course registrations</p>
                </div>
              </div>

              <div class="flex items-start gap-3 pt-4 border-t border-stone-100">
                <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-serif font-bold text-lg text-stone-900">Accessibility</h4>
                  <p class="text-sm text-stone-600 mt-1">
                    Wheelchair accessible parking lot available directly near the venue entrance.
                  </p>
                </div>
              </div>
            </div>

            <div class="pt-2 space-y-3">
              <a
                :href="business.mapLink"
                target="_blank"
                rel="noopener noreferrer"
                class="w-full inline-flex items-center justify-center gap-2 bg-stone-900 hover:bg-rose-700 text-white font-semibold text-sm py-3.5 rounded-2xl transition-colors shadow-xs"
              >
                <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                <span>Open Google Maps Directions</span>
              </a>
              <a
                :href="`tel:${business.phoneClean}`"
                class="w-full inline-flex items-center justify-center gap-2 bg-rose-50 hover:bg-rose-100 text-rose-800 font-semibold text-sm py-3 rounded-2xl transition-colors border border-rose-200"
              >
                <UIcon name="i-lucide-phone-call" class="w-4 h-4" />
                <span>Call Salon Desk</span>
              </a>
            </div>

          </div>

          <!-- EMBEDDED MAP VIEW -->
          <div class="lg:col-span-7 bg-white rounded-3xl overflow-hidden border border-stone-200 shadow-md h-[420px] relative">
            <iframe
              :src="googleMapsEmbedUrl"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              title="Abelia Beauty Salon Location Map"
              class="w-full h-full"
            ></iframe>
          </div>

        </div>

      </div>
    </section>

    <!-- FOOTER CTA BANNER -->
    <section class="bg-gradient-to-br from-rose-900 via-rose-950 to-stone-950 text-white py-16">
      <div class="max-w-5xl mx-auto px-4 text-center space-y-6">
        <h2 class="font-serif text-3xl sm:text-5xl font-bold tracking-tight">
          Ready to Experience Princess Treatment?
        </h2>
        <p class="text-rose-100 text-base sm:text-lg max-w-2xl mx-auto font-normal">
          Book your haircut, Nikkah bridal styling, facial, or pedicure with Sadia and her professional team at G-8 Markaz, Islamabad.
        </p>
        <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
          <a
            :href="`tel:${business.phoneClean}`"
            class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white text-rose-950 hover:bg-rose-100 font-semibold text-base px-8 py-4 rounded-full shadow-lg transition-colors"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="business.mapLink"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-rose-800/60 hover:bg-rose-800 text-white font-semibold text-base px-8 py-4 rounded-full border border-rose-700 transition-colors"
          >
            <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
            <span>Get Location Directions</span>
          </a>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-stone-950 text-stone-400 text-sm py-12 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid md:grid-cols-4 gap-8">
          
          <div class="md:col-span-2 space-y-3">
            <h3 class="font-serif text-xl font-bold text-white">
              Abelia Beauty Salon &amp; Institute
            </h3>
            <p class="text-stone-400 text-xs leading-relaxed max-w-sm">
              Supervised directly by Sadia. Specialist in bridal glam, Nikkah looks, haircut treatments, protein care, and beautician training courses in Islamabad.
            </p>
            <div class="text-xs text-stone-500 pt-2">
              <span>Google Maps Rating: 4.4 ★ (196 Reviews)</span>
            </div>
          </div>

          <div class="space-y-2 text-xs">
            <h4 class="font-semibold text-white uppercase tracking-wider text-[11px]">Quick Navigation</h4>
            <ul class="space-y-1.5">
              <li><a href="#about" class="hover:text-white transition-colors">About Sadia</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services &amp; Packages</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Salon Location</a></li>
            </ul>
          </div>

          <div class="space-y-2 text-xs">
            <h4 class="font-semibold text-white uppercase tracking-wider text-[11px]">Contact &amp; Location</h4>
            <p class="text-stone-400">Lavish Restaurant Building, G-8 Markaz, Islamabad, 44000, Pakistan</p>
            <p class="pt-1">
              <a :href="`tel:${business.phoneClean}`" class="text-rose-400 font-semibold hover:underline">
                {{ business.phone }}
              </a>
            </p>
            <p class="text-[11px] text-stone-500">Tue, Thu-Sun: 11 AM - 8 PM (Mon &amp; Wed Closed)</p>
          </div>

        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs gap-4 text-stone-500">
          <p>© 2026 Abelia Beauty Salon and Institute by Sadia. All rights reserved.</p>
          <p class="text-[11px]">G-8 Markaz, Islamabad, Pakistan</p>
        </div>

      </div>
    </footer>

  </div>
</template>

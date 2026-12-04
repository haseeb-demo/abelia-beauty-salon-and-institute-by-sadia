<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light',
})

const business = {
  title: "Abelia Beauty Salon and Institute by sadia",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Lavish resturent, lavish resturent, G-8 Markaz G 8 Markaz G-8, Islamabad, 44000, Pakistan",
  complete_address: {
    street: "Lavish resturent, lavish resturent",
    city: "Islamabad",
    borough: "G-8 Markaz",
    postal_code: "44000",
    country: "PK"
  },
  phone: "+92 307 5729000",
  latitude: 33.6988704,
  longitude: 73.0480642,
  timezone: "Asia/Karachi",
  review_count: 196,
  review_rating: 4.4,
  reviews_per_rating: {
    "1": 24,
    "2": 2,
    "3": 4,
    "4": 13,
    "5": 153
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdU-ueH2Dtnt8l_5xS9y7ioF4EcvlN22Cf0Ibe8xJEcKtQHtR3XGDaP1o0BerW8iM6DpW6aUMJhUf_lVCMpSEnc0w5DLan7fJlEEuyjyMHFtf5YZRqeVSMxYwM03_zZYmVLOcZf=w1200-k-no",
  open_hours: {
    "Monday": ["Closed"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["Closed"],
    "Thursday": ["11 AM–8 PM"],
    "Friday": ["11 AM–8 PM"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["11 AM–8 PM"]
  },
  about: [
    { name: "Accessibility", options: [{ name: "Wheelchair accessible parking lot", enabled: true }] }
  ],
  user_reviews: [
    {
      Name: "samz Turk",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUG83IrEM5o7mzy38YWn7cJT9IRs0fQbuctjE_X1TSo1Pg9X_LO=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "It was my 4th visit and like before their services are excellent.. staff is well trained & quick... The owner Sadia & staff welcome you with smile & gave you a princess treatment during your services...\nTheir manicure & pedicure is so good...\nIf you want lowlights & highlights this is the best place for it.. Sadia is expert in all hair treatments...rates of service are so economical... Highly recommend...",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLexZwHvTORNxnpQubITesvekc8cS-L8QX8Mjmfa5JkYr9ijlcwRYY-bw8ConmX-qRQ4YTSLr-dzAQ2yng3SJs0r7rywseT5d3Y70Z2K8MZLUU2RsEkINQ6327Fo44VK8PvnmSc_Zaj3rz3q=w800-k-no"],
      published_at: "2026-10-14T05:05:00Z"
    },
    {
      Name: "Hafsa Tariq",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ4DP4OAwlbyu2I87kdAgYF8MFhO-X8Tah0GGm9qE-vqdiDsA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my Nikkah look done by Abelia Beauty Salon and I couldn't have asked for better! They gave me such a soft, elegant and natural glam that looked perfect in person and in pictures. My hair, makeup and dupatta setting stayed flawless throughout the event. The team was so polite, calm and professional, they made me feel so relaxed on my big day. Highly recommended for brides who want a classy, timeless Nikkah look. Thank you Abelia Beauty Salon for making my day so special! ❤️",
      published_at: "2026-11-15T16:46:41Z"
    },
    {
      Name: "Nida Gul",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUw_asbOONJXNizMGLXiwgm_8pcyY0U9jSkkw14McfxmKGhw9o=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Loved my haircut . Took 2 deals from them. Services were extremely professional. Definitely coming back for more.. The owner was so sweet and explaining everything by herself. They definitely know what they are doing.\nAnita deserves a round of applause for giving me best ever haircut.. Love it. Keep it up.",
      published_at: "2026-09-09T16:50:44Z"
    },
    {
      Name: "Sundas Abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJuvMXXvX5R-AUBvvdn8kBMLf9kHNtBfGLIp-ahpZXdODy8_Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had a wonderful experience at Abelia Salon! I got a haircut, blow-dry, and protein treatment, and I absolutely loved the results. ✨\nSadia and her staff are very professional, friendly, and welcoming. My hair feels so smooth, healthy, and beautifully styled. Really happy with the overall service and experience. Highly recommended! ❤️✨",
      published_at: "2026-09-16T11:07:20Z"
    },
    {
      Name: "Maria Riaz Yousafzai",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUHtL_uBX_ldEpQkMQLHnT-2_uFoLzxX8p1lAZLcArureyiETkheg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Sadia and her entire staff are highly cooperative. I had to go to an important event and the MUA, I booked, ruined my makeup. I called Sadia, and she quickly did my makeup. She is highly skilled,Ma Shaa Allah. I got lots of compliments ☺️",
      published_at: "2026-10-02T10:37:38Z"
    }
  ]
}

const currentDay = ref<string | null>(null)
const isMenuOpen = ref(false)

onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone || 'Asia/Karachi' 
    }).format(new Date())
  } catch (e) {
    currentDay.value = null
  }
})

const brandStyles = {
  '--brand': '#e11d48', // rose-600
  '--brand-dark': '#be123c', // rose-700
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#9f1239', // rose-800
}

const telLink = computed(() => `tel:${business.phone.replace(/\D/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)

const fullAddress = computed(() => {
  const { street, city, borough, country } = business.complete_address
  return [street, borough, city, country].filter(Boolean).join(', ')
})

const services = [
  { name: 'Hair Treatments', description: 'Expert solutions including protein treatments, lowlights, highlights, and precision haircuts.' },
  { name: 'Bridal & Party Makeup', description: 'Specialized Nikkah and event glam known for soft, elegant, and timeless results.' },
  { name: 'Nail Care', description: 'Professional manicure and pedicure services with trained staff.' },
  { name: 'Training Institute', description: 'Beauty education and training led by Sadia for aspiring professionals.' }
]

const galleryImages = computed(() => {
  const images = []
  if (business.thumbnail) images.push({ url: business.thumbnail, alt: `${business.title} exterior` })
  business.user_reviews.forEach(r => {
    if (r.Images?.length) {
      r.Images.forEach(img => images.push({ url: img, alt: `Service result shared by ${r.Name}` }))
    }
  })
  return images.slice(0, 9)
})

const ratingDistribution = computed(() => {
  const counts = business.reviews_per_rating
  return Object.entries(counts).reverse().map(([star, count]) => ({
    star: parseInt(star),
    count,
    percentage: (count / business.review_count) * 100
  }))
})

const formatDate = (iso: string) => {
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(iso))
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Abelia Beauty Salon and Institute in G-8 Markaz, Islamabad. Expert hair treatments, bridal makeup, and professional training by Sadia. Rated ${business.review_rating}/5.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Abelia Beauty Salon and Institute in G-8 Markaz, Islamabad. Professional hair, makeup, and nail services with a 4.4-star rating.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])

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
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-gray-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-100 focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/95 backdrop-blur-sm">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 md:px-6">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <nav class="hidden items-center gap-8 lg:flex">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-6 py-2.5 text-sm font-semibold text-white shadow-sm hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 transition-all">
            Call Now
          </a>
        </nav>

        <button 
          @click="toggleMenu"
          class="inline-flex items-center justify-center rounded-md p-2 lg:hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-gray-200 bg-white p-4 shadow-xl lg:hidden">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="closeMenu" class="block py-2 text-base font-medium">About</a>
            <a href="#services" @click="closeMenu" class="block py-2 text-base font-medium">Services</a>
            <a href="#reviews" @click="closeMenu" class="block py-2 text-base font-medium">Reviews</a>
            <a href="#contact" @click="closeMenu" class="block py-2 text-base font-medium">Contact</a>
            <a :href="telLink" class="flex w-full items-center justify-center rounded-md bg-(--brand) py-3 text-base font-semibold text-white">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="max-w-2xl motion-safe:animate-in motion-safe:fade-in motion-safe:slide-in-from-bottom-4">
              <div class="mb-6 inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-4 py-1.5 text-sm font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                {{ business.review_rating }} on Google · {{ business.review_count }} Reviews
              </div>
              <h1 class="mb-6 text-4xl font-serif font-bold tracking-tight text-gray-900 sm:text-5xl lg:text-6xl">
                {{ business.title }}
              </h1>
              <p class="mb-10 text-lg leading-relaxed text-gray-600 sm:text-xl">
                Experience specialized hair treatments, timeless bridal glam, and professional beauty education in the heart of G-8 Markaz, Islamabad. 
              </p>
              <div class="flex flex-col gap-4 sm:flex-row">
                <a :href="telLink" class="flex h-12 items-center justify-center rounded-full bg-(--brand) px-8 text-base font-bold text-white shadow-lg shadow-rose-200 hover:bg-(--brand-dark) hover:shadow-xl transition-all">
                  Book an Appointment
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex h-12 items-center justify-center rounded-full border border-gray-200 bg-white px-8 text-base font-semibold text-gray-900 hover:bg-gray-50 transition-all">
                  Get Directions
                </a>
              </div>
            </div>

            <div class="relative aspect-3/4 overflow-hidden rounded-2xl bg-gray-100 shadow-2xl lg:aspect-square">
              <img 
                :src="business.thumbnail" 
                :alt="business.title"
                class="absolute inset-0 size-full object-cover"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-gray-100 bg-gray-50 py-10">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <div class="mb-1 text-sm font-semibold text-gray-500 uppercase tracking-wider">Rating</div>
              <div class="text-xl font-bold">{{ business.review_rating }} / 5.0</div>
            </div>
            <div class="text-center">
              <div class="mb-1 text-sm font-semibold text-gray-500 uppercase tracking-wider">Location</div>
              <div class="text-xl font-bold">{{ business.complete_address.city }}</div>
            </div>
            <div class="text-center">
              <div class="mb-1 text-sm font-semibold text-gray-500 uppercase tracking-wider">Area</div>
              <div class="text-xl font-bold">{{ business.complete_address.borough }}</div>
            </div>
            <div v-if="currentDay" class="text-center">
              <div class="mb-1 text-sm font-semibold text-gray-500 uppercase tracking-wider">Today</div>
              <div class="text-xl font-bold">{{ business.open_hours[currentDay as keyof typeof business.open_hours]?.[0] || 'Closed' }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div class="order-2 lg:order-1">
              <div class="relative aspect-4/3 overflow-hidden rounded-xl bg-gray-50">
                <img 
                  v-if="galleryImages[1]"
                  :src="galleryImages[1].url" 
                  :alt="galleryImages[1].alt"
                  class="absolute inset-0 size-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="mb-8 text-3xl font-serif font-bold text-gray-900 sm:text-4xl">Beauty & Professionalism</h2>
              <p class="mb-6 text-lg leading-relaxed text-gray-600">
                Led by Sadia, Abelia Beauty Salon and Institute offers a "princess treatment" with a focus on expertly executed services. Our staff is well-trained, quick, and welcoming, ensuring every client feels relaxed and valued.
              </p>
              <p class="mb-8 text-lg leading-relaxed text-gray-600">
                Beyond being a premier destination for hair treatments and bridal looks, we are a training institute dedicated to maintaining high professional standards in the beauty industry.
              </p>
              <ul class="space-y-4">
                <li v-for="opt in business.about[0].options.filter(o => o.enabled)" :key="opt.name" class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 shrink-0 text-(--brand-ink)" />
                  <span class="font-medium text-gray-700">{{ opt.name }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 text-center">
            <h2 class="mb-4 text-3xl font-serif font-bold text-gray-900 sm:text-4xl">Our Services</h2>
            <p class="mx-auto max-w-2xl text-lg text-gray-600">Tailored beauty solutions provided with expertise and care.</p>
          </div>
          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="svc in services" :key="svc.name" class="group rounded-2xl bg-white p-8 shadow-xs border border-gray-100 hover:shadow-md transition-all">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon :name="svc.name.includes('Hair') ? 'i-lucide-scissors' : svc.name.includes('Bridal') ? 'i-lucide-sparkles' : svc.name.includes('Nail') ? 'i-lucide-hand' : 'i-lucide-graduation-cap'" class="size-6" />
              </div>
              <h3 class="mb-4 text-xl font-bold">{{ svc.name }}</h3>
              <p class="text-gray-600 leading-relaxed">{{ svc.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-16 lg:grid-cols-3">
            <!-- Sidebar: Ratings -->
            <div>
              <h2 class="mb-8 text-3xl font-serif font-bold text-gray-900">What Guests Say</h2>
              <div class="mb-8 flex items-end gap-4">
                <div class="text-6xl font-bold">{{ business.review_rating }}</div>
                <div class="pb-2">
                  <div class="flex gap-0.5 text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <div class="text-sm font-medium text-gray-500">{{ business.review_count }} total reviews</div>
                </div>
              </div>
              
              <div class="space-y-4">
                <div v-for="dist in ratingDistribution" :key="dist.star" class="flex items-center gap-4">
                  <span class="w-2 text-sm font-bold">{{ dist.star }}</span>
                  <div class="h-2 grow overflow-hidden rounded-full bg-gray-100">
                    <div class="h-full bg-amber-400" :style="{ width: `${dist.percentage}%` }"></div>
                  </div>
                  <span class="w-8 text-right text-sm text-gray-500">{{ dist.count }}</span>
                </div>
              </div>
              
              <div class="mt-12 rounded-xl bg-gray-50 p-6">
                <p class="mb-4 text-sm font-medium text-gray-600">"Excellent services... The owner Sadia and staff welcome you with a smile and gave you a princess treatment during your services."</p>
                <div class="text-xs font-bold uppercase tracking-wider text-gray-400">— samz Turk</div>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="lg:col-span-2">
              <div class="grid gap-6 sm:grid-cols-2">
                <div v-for="review in business.user_reviews" :key="review.Name" class="flex flex-col rounded-2xl border border-gray-100 p-6 shadow-xs">
                  <div class="mb-4 flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-bold">{{ review.Name }}</div>
                      <div class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="mb-4 flex gap-0.5 text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="grow text-sm leading-relaxed text-gray-600 whitespace-pre-line line-clamp-6">
                    {{ review.Description }}
                  </p>
                </div>
              </div>
              <div class="mt-8 text-center">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline">
                  Read all reviews on Google
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Map -->
      <section class="bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-12 lg:grid-cols-2">
            <div class="rounded-3xl bg-white p-8 shadow-sm border border-gray-100 md:p-12">
              <h2 class="mb-8 text-3xl font-serif font-bold text-gray-900">Opening Hours</h2>
              <div class="space-y-4">
                <div 
                  v-for="(ranges, day) in business.open_hours" 
                  :key="day" 
                  class="flex items-center justify-between py-1 border-b border-gray-50 last:border-0"
                  :class="{ 'font-bold text-(--brand-ink)': day === currentDay }"
                >
                  <span class="text-lg">{{ day }}</span>
                  <div class="text-right">
                    <span v-for="range in ranges" :key="range" class="block text-lg">
                      {{ range }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <div class="overflow-hidden rounded-3xl bg-white shadow-sm border border-gray-100">
              <div class="p-8 md:p-12">
                <h2 class="mb-6 text-3xl font-serif font-bold text-gray-900">Find Us</h2>
                <p class="mb-8 text-lg text-gray-600">{{ fullAddress }}</p>
                <div class="mb-8 overflow-hidden rounded-2xl bg-gray-100 aspect-video">
                  <iframe 
                    width="100%" 
                    height="100%" 
                    frameborder="0" 
                    style="border:0"
                    :title="`Map showing ${business.title}`"
                    :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                    allowfullscreen
                    loading="lazy"
                    referrerpolicy="no-referrer-when-downgrade"
                  ></iframe>
                </div>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 font-bold text-(--brand-ink) hover:underline">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                  Get directions on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="scroll-mt-24 py-24 text-center">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <h2 class="mb-4 text-3xl font-serif font-bold text-gray-900 sm:text-5xl">Book Your Visit</h2>
          <p class="mx-auto mb-12 max-w-2xl text-lg text-gray-600">Call us today to schedule your session for hair, makeup, or training.</p>
          <div class="flex flex-col items-center justify-center gap-6 sm:flex-row">
            <a :href="telLink" class="inline-flex h-16 items-center gap-3 rounded-full bg-(--brand) px-10 text-xl font-bold text-white shadow-xl hover:bg-(--brand-dark) transition-all">
              <UIcon name="i-lucide-phone" class="size-6" />
              {{ business.phone }}
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-16">
      <div class="mx-auto max-w-7xl px-4 md:px-6">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <div class="mb-6 text-2xl font-serif font-bold text-gray-900">{{ business.title }}</div>
            <p class="mb-8 max-w-md text-gray-500 leading-relaxed">
              Professional beauty salon and institute in Islamabad, offering expert hair care, bridal glam, and industry-standard training.
            </p>
            <div class="flex gap-4">
              <a :href="telLink" aria-label="Call us" class="inline-flex size-10 items-center justify-center rounded-full border border-gray-200 text-gray-600 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-all">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" aria-label="Find us" class="inline-flex size-10 items-center justify-center rounded-full border border-gray-200 text-gray-600 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-all">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <div class="mb-6 font-bold uppercase tracking-widest text-gray-900">Contact</div>
            <ul class="space-y-4 text-gray-500">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-phone" class="mt-1 size-4 shrink-0" />
                <a :href="telLink" class="hover:text-(--brand-ink)">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="mt-1 size-4 shrink-0" />
                <span>{{ business.complete_address.city }}, {{ business.complete_address.borough }}</span>
              </li>
            </ul>
          </div>

          <div>
            <div class="mb-6 font-bold uppercase tracking-widest text-gray-900">Explore</div>
            <ul class="space-y-4 text-gray-500">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Services</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Book Appointment</a></li>
            </ul>
          </div>
        </div>
        
        <div class="mt-16 border-t border-gray-100 pt-8 flex flex-col justify-between gap-4 sm:flex-row">
          <p class="text-sm text-gray-400">© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="text-sm text-gray-400">Photos via Google Local Services and customer shared media.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

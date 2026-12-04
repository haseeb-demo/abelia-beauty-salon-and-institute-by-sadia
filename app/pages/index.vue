<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const businessData = {
  title: "Abelia Beauty Salon and Institute by sadia",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Lavish resturent, G-8 Markaz, Islamabad, 44000, Pakistan",
  completeAddress: {
    borough: "G-8 Markaz",
    street: "Lavish resturent, G-8 Markaz",
    city: "Islamabad",
    postal_code: "44000",
    country: "PK"
  },
  phone: "+92 307 5729000",
  link: "https://www.google.com/maps/place/Abelia+Beauty+Salon+and+Institute+by+sadia/data=!4m7!3m6!1s0x38dfbfd402313df9:0x9d915da0567b2226!8m2!3d33.6988704!4d73.0480642!16s%2Fg%2F11gy29jzn7!19sChIJ-T0xAtS_3zgRJiJ7VqBdkZ0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  reviewCount: 196,
  reviewRating: 4.4,
  reviewsPerRating: {
    1: 24,
    2: 2,
    3: 4,
    4: 13,
    5: 153
  },
  latitude: 33.6988704,
  longitude: 73.0480642,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdU-ueH2Dtnt8l_5xS9y7ioF4EcvlN22Cf0Ibe8xJEcKtQHtR3XGDaP1o0BerW8iM6DpW6aUMJhUf_lVCMpSEnc0w5DLan7fJlEEuyjyMHFtf5YZRqeVSMxYwM03_zZYmVLOcZf=w408-h611-k-no",
  timezone: "Asia/Karachi",
  owner: {
    name: "Sadia (Owner & Chief Stylist)",
    link: "https://www.google.com/maps/contrib/112053948987075382229"
  },
  openHours: {
    Friday: ["11 AM–8 PM"],
    Saturday: ["11 AM–8 PM"],
    Sunday: ["11 AM–8 PM"],
    Monday: ["Closed"],
    Tuesday: ["11 AM–8 PM"],
    Wednesday: ["Closed"],
    Thursday: ["11 AM–8 PM"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  userReviews: [
    {
      Name: "samz Turk",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUG83IrEM5o7mzy38YWn7cJT9IRs0fQbuctjE_X1TSo1Pg9X_LO=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "It was my 4th visit and like before their services are excellent.. staff is well trained & quick... The owner Sadia & staff welcome you with smile & gave you a princess treatment during your services...\nTheir manicure & pedicure is so good...\nIf you want lowlights & highlights this is the best place for it.. Sadia is expert in all hair treatments...rates of service are so economical... Highly recommend...",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLexZwHvTORNxnpQubITesvekc8cS-L8QX8Mjmfa5JkYr9ijlcwRYY-bw8ConmX-qRQ4YTSLr-dzAQ2yng3SJs0r7rywseT5d3Y70Z2K8MZLUU2RsEkINQ6327Fo44VK8PvnmSc_Zaj3rz3q=k-no"
      ],
      When: "a month ago",
      text_original: "It was my 4th visit and like before their services are excellent.. staff is well trained & quick... The owner Sadia & staff welcome you with smile & gave you a princess treatment during your services...\nTheir manicure & pedicure is so good...\nIf you want lowlights & highlights this is the best place for it.. Sadia is expert in all hair treatments...rates of service are so economical... Highly recommend..."
    },
    {
      Name: "Hafsa Tariq",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ4DP4OAwlbyu2I87kdAgYF8MFhO-X8Tah0GGm9qE-vqdiDsA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my Nikkah look done by Abelia Beauty Salon and I couldn't have asked for better! They gave me such a soft, elegant and natural glam that looked perfect in person and in pictures. My hair, makeup and dupatta setting stayed flawless throughout the event. The team was so polite, calm and professional, they made me feel so relaxed on my big day. Highly recommended for brides who want a classy, timeless Nikkah look. Thank you Abelia Beauty Salon for making my day so special! ❤️",
      Images: null,
      When: "2 weeks ago",
      text_original: "I had my Nikkah look done by Abelia Beauty Salon and I couldn't have asked for better! They gave me such a soft, elegant and natural glam that looked perfect in person and in pictures. My hair, makeup and dupatta setting stayed flawless throughout the event. The team was so polite, calm and professional, they made me feel so relaxed on my big day. Highly recommended for brides who want a classy, timeless Nikkah look. Thank you Abelia Beauty Salon for making my day so special! ❤️"
    },
    {
      Name: "Nida Gul",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUw_asbOONJXNizMGLXiwgm_8pcyY0U9jSkkw14McfxmKGhw9o=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Loved my haircut . Took 2 deals from them. Services were extremely professional. Definitely coming back for more.. The owner was so sweet and explaining everything by herself. They definitely know what they are doing.\nAnita deserves a round of applause for giving me best ever haircut.. Love it. Keep it up.",
      Images: null,
      When: "2 months ago",
      text_original: "Loved my haircut . Took 2 deals from them. Services were extremely professional. Definitely coming back for more.. The owner was so sweet and explaining everything by herself. They definitely know what they are doing.\nAnita deserves a round of applause for giving me best ever haircut.. Love it. Keep it up."
    },
    {
      Name: "Sundas Abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJuvMXXvX5R-AUBvvdn8kBMLf9kHNtBfGLIp-ahpZXdODy8_Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had a wonderful experience at Abelia Salon! I got a haircut, blow-dry, and protein treatment, and I absolutely loved the results. ✨\nSadia and her staff are very professional, friendly, and welcoming. My hair feels so smooth, healthy, and beautifully styled. Really happy with the overall service and experience. Highly recommended! ❤️✨",
      Images: null,
      When: "2 months ago",
      text_original: "Had a wonderful experience at Abelia Salon! I got a haircut, blow-dry, and protein treatment, and I absolutely loved the results. ✨\nSadia and her staff are very professional, friendly, and welcoming. My hair feels so smooth, healthy, and beautifully styled. Really happy with the overall service and experience. Highly recommended! ❤️✨"
    },
    {
      Name: "Maria Riaz Yousafzai",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUHtL_uBX_ldEpQkMQLHnT-2_uFoLzxX8p1lAZLcArureyiETkheg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Sadia and her entire staff are highly cooperative. I had to go to an important event and the MUA, I booked, ruined my makeup. I called Sadia, and she quickly did my makeup. She is highly skilled,Ma Shaa Allah. I got lots of compliments ☺️",
      Images: null,
      When: "2 months ago",
      text_original: "Sadia and her entire staff are highly cooperative. I had to go to an important event and the MUA, I booked, ruined my makeup. I called Sadia, and she quickly did my makeup. She is highly skilled,Ma Shaa Allah. I got lots of compliments ☺️"
    }
  ]
}

// SEO Setup
useSeoMeta({
  title: `${businessData.title} | Premier Beauty Salon & Institute in Islamabad`,
  description: `Experience luxury bridal glam, Nikkah makeup, hair protein treatments, highlights, manicure, pedicure, and professional beauty courses at Abelia Beauty Salon and Institute by Sadia in G-8 Markaz, Islamabad.`,
  ogTitle: businessData.title,
  ogDescription: `Premier Beauty Salon & Institute in G-8 Markaz, Islamabad by Sadia. Specializing in Bridal Makeup, Hair Treatments, Styling & Beauty Training.`,
})

// MANDATORY Open Graph Image declarations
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

// UI State
const isMobileMenuOpen = ref(false)
const isBookingModalOpen = ref(false)
const activeServiceTab = ref('hair')
const todayName = ref('')

const services = [
  {
    id: 'hair',
    category: 'Hair Care & Styling',
    icon: 'i-heroicons-scissors',
    items: [
      { name: 'Lowlights & Highlights', desc: 'Expert custom hair coloring and multi-dimensional foil highlights tailored by Sadia.' },
      { name: 'Protein & Keratin Treatments', desc: 'Deep restorative treatments for silky smooth, shiny, and frizz-free hair.' },
      { name: 'Precision Haircuts & Blow-Dry', desc: 'Modern hair trimming, layering, and salon blow-dry by senior stylists.' },
      { name: 'Hair Repair & Nourishing Masks', desc: 'Intensive scalp and hair shaft revitalization for damaged or chemically treated hair.' }
    ]
  },
  {
    id: 'bridal',
    category: 'Bridal & Party Glam',
    icon: 'i-heroicons-sparkles',
    items: [
      { name: 'Nikkah & Engagement Glam', desc: 'Soft, elegant, natural glam makeup with flawless skin finish and customized dupatta setting.' },
      { name: 'Barat & Walima Bridal Packages', desc: 'Complete high-definition bridal makeup, hairstyling, lash application, and saree/dupatta setting.' },
      { name: 'Party & Event Transformation', desc: 'Quick emergency makeover, glamorous party makeup, and evening event styling.' },
      { name: 'Custom Makeup Consultations', desc: 'Personalized skin prep and shade matching directly supervised by Sadia.' }
    ]
  },
  {
    id: 'hands-feet',
    category: 'Manicure & Pedicure',
    icon: 'i-heroicons-heart',
    items: [
      { name: 'Luxury Spa Pedicure', desc: 'Relaxing foot soak, cuticle care, exfoliation scrub, massaged hydrators, and polish.' },
      { name: 'Deluxe Hand Manicure', desc: 'Deep nail shaping, hand massage, moisturizing mask, and flawless nail finish.' },
      { name: 'Nail Care & Polish', desc: 'Standard nail grooming, shaping, and long-wearing polish application.' }
    ]
  },
  {
    id: 'institute',
    category: 'Beauty Institute & Courses',
    icon: 'i-heroicons-academic-cap',
    items: [
      { name: 'Professional Makeup Artistry', desc: 'Comprehensive hands-on training covering bridal glam, contouring, and event makeup.' },
      { name: 'Hair Treatment & Color Mastery', desc: 'Practical instruction in highlights, lowlights, protein treatments, and hair cutting.' },
      { name: 'Salon Management Certification', desc: 'Diploma course in salon operations, hygiene, client consulting, and beauty ethics.' }
    ]
  }
]

const galleryImages = [
  {
    url: businessData.thumbnail,
    title: 'Abelia Salon Interior & Styling'
  },
  {
    url: 'https://lh3.googleusercontent.com/grass-cs/AABkmLexZwHvTORNxnpQubITesvekc8cS-L8QX8Mjmfa5JkYr9ijlcwRYY-bw8ConmX-qRQ4YTSLr-dzAQ2yng3SJs0r7rywseT5d3Y70Z2K8MZLUU2RsEkINQ6327Fo44VK8PvnmSc_Zaj3rz3q=k-no',
    title: 'Client Service Experience'
  }
]

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayName.value = days[now.getDay()]
})

const currentDayHours = computed(() => {
  if (!todayName.value) return 'Loading...'
  const hours = businessData.openHours[todayName.value as keyof typeof businessData.openHours]
  if (!hours || hours.includes('Closed')) {
    return 'Closed Today'
  }
  return `Open Today: ${hours.join(', ')}`
})

const isOpenToday = computed(() => {
  if (!todayName.value) return true
  const hours = businessData.openHours[todayName.value as keyof typeof businessData.openHours]
  return hours && !hours.includes('Closed')
})

function formatPhoneForTel(phone: string) {
  return phone.replace(/\s+/g, '')
}
</script>

<template>
  <div class="min-h-screen bg-rose-50/20 text-gray-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900">
    
    <!-- Top Bar Notice -->
    <div class="bg-rose-900 text-white text-xs sm:text-sm py-2 px-4 text-center font-medium flex items-center justify-center gap-2">
      <UIcon name="i-heroicons-sparkles" class="w-4 h-4 text-rose-300" />
      <span>Princess Treatment &amp; Economical Rates in G-8 Markaz, Islamabad</span>
      <span class="hidden md:inline text-rose-300">•</span>
      <a :href="`tel:${formatPhoneForTel(businessData.phone)}`" class="underline hover:text-rose-200 transition-colors hidden md:inline">
        Call {{ businessData.phone }}
      </a>
    </div>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-rose-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-full bg-rose-100 border border-rose-200 flex items-center justify-center text-rose-700 font-serif text-xl font-bold shadow-xs group-hover:scale-105 transition-transform">
            A
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-lg sm:text-xl font-bold text-gray-900 tracking-tight leading-tight group-hover:text-rose-800 transition-colors">
              Abelia Beauty Salon
            </span>
            <span class="text-xs text-rose-700 font-medium tracking-wide">
              &amp; Institute by Sadia
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-700">
          <a href="#about" class="hover:text-rose-700 transition-colors">About</a>
          <a href="#services" class="hover:text-rose-700 transition-colors">Services</a>
          <a href="#institute" class="hover:text-rose-700 transition-colors">Institute</a>
          <a href="#reviews" class="hover:text-rose-700 transition-colors">Reviews</a>
          <a href="#hours-location" class="hover:text-rose-700 transition-colors">Hours &amp; Location</a>
        </nav>

        <!-- CTA & Phone -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            :href="`tel:${formatPhoneForTel(businessData.phone)}`" 
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full text-sm font-semibold text-rose-800 bg-rose-50 hover:bg-rose-100 border border-rose-200 transition-all shadow-xs"
          >
            <UIcon name="i-heroicons-phone" class="w-4 h-4 text-rose-700" />
            <span>Call Now</span>
          </a>
          <button 
            @click="isBookingModalOpen = true"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-rose-700 hover:bg-rose-800 shadow-sm hover:shadow transition-all"
          >
            <UIcon name="i-heroicons-calendar" class="w-4 h-4" />
            <span>Book Appointment</span>
          </button>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          aria-label="Toggle Navigation Menu"
          class="md:hidden p-2 rounded-lg text-gray-700 hover:text-rose-700 hover:bg-rose-50 focus:outline-none"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-heroicons-x-mark' : 'i-heroicons-bars-3'" class="w-7 h-7" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-rose-100 px-4 pt-3 pb-6 space-y-3">
        <a 
          href="#about" 
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-800 hover:bg-rose-50 hover:text-rose-700"
        >About Us</a>
        <a 
          href="#services" 
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-800 hover:bg-rose-50 hover:text-rose-700"
        >Services &amp; Treatments</a>
        <a 
          href="#institute" 
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-800 hover:bg-rose-50 hover:text-rose-700"
        >Beauty Institute</a>
        <a 
          href="#reviews" 
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-800 hover:bg-rose-50 hover:text-rose-700"
        >Client Reviews</a>
        <a 
          href="#hours-location" 
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-800 hover:bg-rose-50 hover:text-rose-700"
        >Opening Hours &amp; Location</a>

        <div class="pt-4 border-t border-gray-100 flex flex-col gap-2">
          <a 
            :href="`tel:${formatPhoneForTel(businessData.phone)}`" 
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-semibold text-rose-800 bg-rose-50 border border-rose-200"
          >
            <UIcon name="i-heroicons-phone" class="w-5 h-5" />
            <span>Call {{ businessData.phone }}</span>
          </a>
          <button 
            @click="isBookingModalOpen = true; isMobileMenuOpen = false"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-semibold text-white bg-rose-700 hover:bg-rose-800"
          >
            <UIcon name="i-heroicons-calendar" class="w-5 h-5" />
            <span>Book Appointment</span>
          </button>
        </div>
      </div>
    </header>

    <main>
      <!-- HERO SECTION -->
      <section class="relative py-12 lg:py-20 overflow-hidden bg-gradient-to-b from-rose-50/80 via-white to-rose-50/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Text Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              
              <!-- Badge Bar -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 border border-rose-200 text-rose-900 text-xs sm:text-sm font-semibold">
                <span class="flex items-center gap-1 text-amber-500 font-bold">
                  <UIcon name="i-heroicons-star-20-solid" class="w-4 h-4" />
                  {{ businessData.reviewRating }}
                </span>
                <span class="text-rose-300">•</span>
                <span>{{ businessData.reviewCount }} Verified Google Reviews</span>
                <span class="text-rose-300">•</span>
                <span class="text-rose-800">G-8 Markaz, Islamabad</span>
              </div>

              <!-- Main Title -->
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
                Abelia Beauty Salon <br />
                <span class="text-rose-700 italic font-normal">and Institute by Sadia</span>
              </h1>

              <!-- Subtitle Description -->
              <p class="text-base sm:text-lg text-gray-700 leading-relaxed max-w-2xl">
                Experience luxury bridal glam, soft natural Nikkah makeups, expert hair treatments, custom highlights, protein care, and economical salon treatments — directly supervised by Sadia with royal princess care.
              </p>

              <!-- Quick Highlights Badges -->
              <div class="flex flex-wrap items-center gap-y-2 gap-x-4 text-xs sm:text-sm text-gray-700 font-medium">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-heroicons-check-circle" class="w-5 h-5 text-rose-600" />
                  <span>Nikkah &amp; Barat Bridal Specialist</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-heroicons-check-circle" class="w-5 h-5 text-rose-600" />
                  <span>Highlights &amp; Lowlights Expert</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-heroicons-check-circle" class="w-5 h-5 text-rose-600" />
                  <span>Certified Beauty Training Courses</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <button 
                  @click="isBookingModalOpen = true"
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full text-base font-semibold text-white bg-rose-700 hover:bg-rose-800 shadow-md hover:shadow-lg transition-all"
                >
                  <UIcon name="i-heroicons-calendar" class="w-5 h-5" />
                  <span>Book Your Appointment</span>
                </button>
                <a 
                  :href="`tel:${formatPhoneForTel(businessData.phone)}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full text-base font-semibold text-gray-800 bg-white hover:bg-rose-50 border border-gray-300 hover:border-rose-300 shadow-xs transition-all"
                >
                  <UIcon name="i-heroicons-phone" class="w-5 h-5 text-rose-700" />
                  <span>Call {{ businessData.phone }}</span>
                </a>
              </div>

              <!-- Today's Opening Status Pill -->
              <div class="pt-1 flex items-center gap-2 text-xs sm:text-sm">
                <span class="inline-block w-2.5 h-2.5 rounded-full" :class="isOpenToday ? 'bg-emerald-500 animate-pulse' : 'bg-amber-500'"></span>
                <span class="font-medium text-gray-700">{{ currentDayHours }}</span>
                <span class="text-gray-400">|</span>
                <a :href="businessData.link" target="_blank" rel="noopener noreferrer" class="text-rose-700 hover:underline inline-flex items-center gap-1">
                  <span>View on Google Maps</span>
                  <UIcon name="i-heroicons-arrow-up-right" class="w-3.5 h-3.5" />
                </a>
              </div>

            </div>

            <!-- Right Visual / Image Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Background Accent Glow -->
                <div class="absolute -inset-4 bg-rose-200/50 rounded-3xl blur-2xl -z-10"></div>
                
                <div class="bg-white p-4 sm:p-6 rounded-3xl border border-rose-100 shadow-xl space-y-5">
                  <!-- Main Image Frame -->
                  <div class="relative aspect-[4/5] rounded-2xl overflow-hidden bg-rose-100 border border-rose-100">
                    <img 
                      :src="businessData.thumbnail" 
                      :alt="`${businessData.title} Salon Banner`" 
                      class="w-full h-full object-cover object-center transform hover:scale-105 transition-transform duration-700"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent"></div>
                    
                    <div class="absolute bottom-4 left-4 right-4 text-white">
                      <div class="flex items-center gap-1 text-amber-400 mb-1">
                        <UIcon v-for="i in 5" :key="i" name="i-heroicons-star-20-solid" class="w-4 h-4" />
                      </div>
                      <p class="font-serif text-lg font-bold">Bridal &amp; Hair Transformation</p>
                      <p class="text-xs text-rose-100">Personal care by Sadia &amp; trained senior staff</p>
                    </div>
                  </div>

                  <!-- Floating Testimonial Highlight Card -->
                  <div class="p-3.5 rounded-xl bg-rose-50/80 border border-rose-100 flex items-start gap-3 text-xs sm:text-sm text-gray-700">
                    <UIcon name="i-heroicons-chat-bubble-bottom-center-text" class="w-6 h-6 text-rose-700 shrink-0 mt-0.5" />
                    <div>
                      <p class="italic text-gray-800 font-serif">
                        "They gave me such a soft, elegant and natural glam that looked perfect for my Nikkah..."
                      </p>
                      <p class="text-xs font-semibold text-rose-900 mt-1">— Hafsa Tariq (Verified Customer)</p>
                    </div>
                  </div>

                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- TRUST & STATS HIGHLIGHTS -->
      <section class="py-10 bg-white border-y border-rose-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-2xl bg-rose-50/50 border border-rose-100/60 space-y-1">
              <div class="text-3xl sm:text-4xl font-extrabold text-rose-800 font-serif">4.4 ★</div>
              <div class="text-xs sm:text-sm font-medium text-gray-600">Google Rating</div>
            </div>

            <div class="p-4 rounded-2xl bg-rose-50/50 border border-rose-100/60 space-y-1">
              <div class="text-3xl sm:text-4xl font-extrabold text-rose-800 font-serif">196+</div>
              <div class="text-xs sm:text-sm font-medium text-gray-600">Happy Client Reviews</div>
            </div>

            <div class="p-4 rounded-2xl bg-rose-50/50 border border-rose-100/60 space-y-1">
              <div class="text-3xl sm:text-4xl font-extrabold text-rose-800 font-serif">153</div>
              <div class="text-xs sm:text-sm font-medium text-gray-600">5-Star Testimonials</div>
            </div>

            <div class="p-4 rounded-2xl bg-rose-50/50 border border-rose-100/60 space-y-1">
              <div class="text-2xl sm:text-3xl font-extrabold text-rose-800 font-serif flex items-center justify-center gap-1">
                <UIcon name="i-heroicons-sparkles" class="w-6 h-6 text-rose-600" />
                <span>G-8 Markaz</span>
              </div>
              <div class="text-xs sm:text-sm font-medium text-gray-600">Prime Islamabad Location</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-rose-50/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Image Collage -->
            <div class="lg:col-span-5 order-2 lg:order-1">
              <div class="relative">
                <div class="rounded-3xl overflow-hidden shadow-lg border border-rose-100 bg-white p-3">
                  <img 
                    :src="businessData.thumbnail" 
                    alt="Sadia & Abelia Salon Experience"
                    class="w-full h-80 sm:h-96 object-cover rounded-2xl"
                  />
                </div>
                
                <!-- Floating Info Badge -->
                <div class="absolute -bottom-6 -right-2 sm:right-4 bg-white p-4 rounded-2xl shadow-xl border border-rose-100 max-w-xs space-y-1">
                  <div class="flex items-center gap-2 text-rose-700 font-bold text-sm">
                    <UIcon name="i-heroicons-user" class="w-4 h-4" />
                    <span>Led by Sadia</span>
                  </div>
                  <p class="text-xs text-gray-600 leading-snug">
                    Owner-led personal consultations, welcoming smiles &amp; dedicated staff.
                  </p>
                </div>
              </div>
            </div>

            <!-- Right Content -->
            <div class="lg:col-span-7 space-y-6 order-1 lg:order-2">
              <div class="space-y-2">
                <span class="text-xs font-bold tracking-widest text-rose-700 uppercase">Welcome to Abelia</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 leading-tight">
                  Where Elegance Meets Expert Care &amp; Beauty Education
                </h2>
              </div>

              <p class="text-base text-gray-700 leading-relaxed">
                Located conveniently at G-8 Markaz in Islamabad (near Lavish Restaurant), 
                <strong class="text-gray-900">Abelia Beauty Salon and Institute by Sadia</strong> is a trusted sanctuary for women seeking premium beauty transformations without exorbitant pricing.
              </p>

              <p class="text-base text-gray-700 leading-relaxed">
                Whether you need a breathtaking Nikkah makeup look, custom hair lowlights, protein treatments, a trendy haircut, or a relaxing pedicure, Sadia and her well-trained team ensure every guest receives gentle, warm, and princess-level treatment.
              </p>

              <!-- Attributes Grid -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="p-4 rounded-xl bg-white border border-rose-100 shadow-2xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-rose-50 text-rose-700">
                    <UIcon name="i-heroicons-heart" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Warm Hospitality</h3>
                    <p class="text-xs text-gray-600 mt-0.5">Friendly environment with personal attention from the owner.</p>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-white border border-rose-100 shadow-2xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-rose-50 text-rose-700">
                    <UIcon name="i-heroicons-sparkles" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Economical Rates</h3>
                    <p class="text-xs text-gray-600 mt-0.5">High-end salon quality at accessible and transparent prices.</p>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-white border border-rose-100 shadow-2xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-rose-50 text-rose-700">
                    <UIcon name="i-heroicons-academic-cap" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Beauty Institute</h3>
                    <p class="text-xs text-gray-600 mt-0.5">Hands-on beauty and makeup training for aspiring professionals.</p>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-white border border-rose-100 shadow-2xs flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-rose-50 text-rose-700">
                    <UIcon name="i-heroicons-check-circle" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Accessible Facility</h3>
                    <p class="text-xs text-gray-600 mt-0.5">Convenient wheelchair-accessible parking lot at G-8 Markaz.</p>
                  </div>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES & OFFERINGS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Section Heading -->
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <span class="text-xs font-bold tracking-widest text-rose-700 uppercase">Signature Services</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">
              Tailored Beauty Treatments &amp; Styling
            </h2>
            <p class="text-gray-600 text-base">
              Explore our wide variety of salon offerings crafted to highlight your natural elegance and hair vitality.
            </p>
          </div>

          <!-- Service Category Tabs -->
          <div class="flex flex-wrap items-center justify-center gap-2 mb-10">
            <button
              v-for="tab in services"
              :key="tab.id"
              @click="activeServiceTab = tab.id"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full text-sm font-semibold transition-all"
              :class="activeServiceTab === tab.id 
                ? 'bg-rose-700 text-white shadow-md' 
                : 'bg-rose-50 text-gray-700 hover:bg-rose-100 border border-rose-100'"
            >
              <UIcon :name="tab.icon" class="w-4 h-4" />
              <span>{{ tab.category }}</span>
            </button>
          </div>

          <!-- Active Category Service Cards -->
          <div v-for="tab in services" :key="tab.id">
            <div v-if="activeServiceTab === tab.id" class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div 
                v-for="(item, idx) in tab.items" 
                :key="idx"
                class="p-6 rounded-2xl bg-rose-50/40 border border-rose-100/80 hover:border-rose-200 hover:shadow-md transition-all space-y-3"
              >
                <div class="flex items-start justify-between gap-4">
                  <h3 class="font-serif text-xl font-bold text-gray-900">{{ item.name }}</h3>
                  <span class="p-1.5 rounded-full bg-rose-100 text-rose-700">
                    <UIcon name="i-heroicons-sparkles" class="w-4 h-4" />
                  </span>
                </div>
                <p class="text-sm text-gray-600 leading-relaxed">{{ item.desc }}</p>
                <div class="pt-2 flex items-center justify-between border-t border-rose-100/60 text-xs">
                  <span class="text-rose-800 font-semibold">Verified Service</span>
                  <button @click="isBookingModalOpen = true" class="text-rose-700 hover:underline font-medium">Inquire / Book</button>
                </div>
              </div>
            </div>
          </div>

          <!-- CTA Box underneath services -->
          <div class="mt-12 p-8 rounded-3xl bg-gradient-to-r from-rose-900 via-rose-800 to-rose-900 text-white text-center sm:text-left flex flex-col sm:flex-row items-center justify-between gap-6">
            <div class="space-y-1">
              <h3 class="font-serif text-2xl font-bold">Planning a Nikkah or Special Event?</h3>
              <p class="text-rose-100 text-sm max-w-xl">
                Consult directly with Sadia for custom hair coloring, dupatta setting, or bridal packages.
              </p>
            </div>
            <a 
              :href="`tel:${formatPhoneForTel(businessData.phone)}`"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-white text-rose-900 hover:bg-rose-100 font-semibold shadow transition-colors shrink-0"
            >
              <UIcon name="i-heroicons-phone" class="w-5 h-5 text-rose-700" />
              <span>Call {{ businessData.phone }}</span>
            </a>
          </div>

        </div>
      </section>

      <!-- BEAUTY INSTITUTE SECTION -->
      <section id="institute" class="py-16 sm:py-24 bg-rose-50/40 border-y border-rose-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold tracking-widest text-rose-700 uppercase">Skills &amp; Education</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">
                  Abelia Beauty Institute by Sadia
                </h2>
              </div>

              <p class="text-base text-gray-700 leading-relaxed">
                Beyond client styling, Abelia serves as a dedicated beauty institute in Islamabad. Sadia personally conducts hands-on training modules designed to prepare aspiring MUAs and hair stylists for professional salon careers.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-white border border-rose-200 text-rose-700 mt-0.5">
                    <UIcon name="i-heroicons-academic-cap" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 text-sm sm:text-base">Comprehensive Hair &amp; Makeup Curriculum</h4>
                    <p class="text-xs sm:text-sm text-gray-600">Learn hair color formulations, highlight techniques, protein treatments, and bridal glam mastery.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-white border border-rose-200 text-rose-700 mt-0.5">
                    <UIcon name="i-heroicons-sparkles" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 text-sm sm:text-base">Hands-on Practical Practice</h4>
                    <p class="text-xs sm:text-sm text-gray-600">Work under the direct guidance of senior stylists to refine precision cuts and client management.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`tel:${formatPhoneForTel(businessData.phone)}`" 
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-rose-700 hover:bg-rose-800 text-white font-semibold shadow-xs transition-colors"
                >
                  <UIcon name="i-heroicons-academic-cap" class="w-5 h-5" />
                  <span>Enroll or Inquire About Courses</span>
                </a>
              </div>
            </div>

            <!-- Visual Info Card -->
            <div class="lg:col-span-6">
              <div class="p-8 rounded-3xl bg-white border border-rose-200 shadow-xl space-y-6">
                <div class="flex items-center gap-4">
                  <div class="w-14 h-14 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center font-serif text-2xl font-bold">
                    A
                  </div>
                  <div>
                    <h3 class="font-serif text-xl font-bold text-gray-900">Institute Enrollment</h3>
                    <p class="text-xs text-rose-700 font-medium">G-8 Markaz, Islamabad</p>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-rose-50 border border-rose-100 text-xs sm:text-sm text-gray-700 space-y-2">
                  <p class="font-semibold text-gray-900">Course Offerings Include:</p>
                  <ul class="list-disc list-inside space-y-1 text-gray-600">
                    <li>Bridal Makeup &amp; Contour Techniques</li>
                    <li>Hair Color, Highlights &amp; Lowlights Course</li>
                    <li>Protein &amp; Smoothing Treatments</li>
                    <li>Professional Manicure &amp; Pedicure Training</li>
                  </ul>
                </div>

                <div class="text-xs text-gray-500 italic">
                  * Limited seats available per batch for personalized attention. Contact us for next session dates.
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <span class="text-xs font-bold tracking-widest text-rose-700 uppercase">Customer Experience</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900">
              Loved by Brides &amp; Regular Clients
            </h2>
            <p class="text-gray-600 text-base">
              Read real feedback from our verified Google reviewers who visited our G-8 Markaz salon.
            </p>
          </div>

          <!-- Rating Breakdown Header -->
          <div class="p-8 rounded-3xl bg-rose-50/50 border border-rose-100 mb-12 max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
            
            <div class="md:col-span-4 text-center md:border-r md:border-rose-200/80 md:pr-6 space-y-2">
              <div class="text-5xl font-serif font-extrabold text-gray-900">{{ businessData.reviewRating }}</div>
              <div class="flex items-center justify-center gap-1 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-heroicons-star-20-solid" class="w-5 h-5" />
              </div>
              <p class="text-xs text-gray-600 font-medium">Based on {{ businessData.reviewCount }} Google reviews</p>
            </div>

            <!-- Bar distribution -->
            <div class="md:col-span-8 space-y-2">
              <div class="flex items-center gap-3 text-xs">
                <span class="w-12 text-gray-700 font-semibold">5 Stars</span>
                <div class="flex-1 h-3 bg-gray-200 rounded-full overflow-hidden">
                  <div class="h-full bg-rose-600" style="width: 78%;"></div>
                </div>
                <span class="w-8 text-right font-medium text-gray-600">153</span>
              </div>

              <div class="flex items-center gap-3 text-xs">
                <span class="w-12 text-gray-700 font-semibold">4 Stars</span>
                <div class="flex-1 h-3 bg-gray-200 rounded-full overflow-hidden">
                  <div class="h-full bg-rose-500" style="width: 7%;"></div>
                </div>
                <span class="w-8 text-right font-medium text-gray-600">13</span>
              </div>

              <div class="flex items-center gap-3 text-xs">
                <span class="w-12 text-gray-700 font-semibold">3 Stars</span>
                <div class="flex-1 h-3 bg-gray-200 rounded-full overflow-hidden">
                  <div class="h-full bg-rose-400" style="width: 2%;"></div>
                </div>
                <span class="w-8 text-right font-medium text-gray-600">4</span>
              </div>
            </div>

          </div>

          <!-- Testimonial Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(review, index) in businessData.userReviews" 
              :key="index"
              class="p-6 rounded-2xl bg-white border border-rose-100 hover:border-rose-200 shadow-2xs hover:shadow-md transition-all flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- User profile row -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      :src="review.ProfilePicture" 
                      :alt="review.Name"
                      class="w-10 h-10 rounded-full object-cover border border-rose-200"
                    />
                    <div>
                      <h3 class="font-bold text-gray-900 text-sm">{{ review.Name }}</h3>
                      <span class="text-xs text-gray-500">{{ review.When }}</span>
                    </div>
                  </div>
                  <span class="px-2 py-0.5 rounded bg-rose-50 text-rose-700 text-xs font-semibold">Verified</span>
                </div>

                <!-- Star rating -->
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="s in review.Rating" :key="s" name="i-heroicons-star-20-solid" class="w-4 h-4" />
                </div>

                <!-- Review Text -->
                <p class="text-xs sm:text-sm text-gray-700 leading-relaxed italic font-serif">
                  "{{ review.text_original }}"
                </p>
              </div>

              <div class="pt-2 border-t border-gray-100 text-xs text-gray-400 flex items-center justify-between">
                <span>Google Review</span>
                <UIcon name="i-heroicons-check-circle" class="w-4 h-4 text-emerald-500" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS & LOCATION SECTION -->
      <section id="hours-location" class="py-16 sm:py-24 bg-rose-50/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours Column -->
            <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-rose-100 shadow-lg space-y-6">
              <div class="space-y-1">
                <span class="text-xs font-bold tracking-widest text-rose-700 uppercase">Plan Your Visit</span>
                <h3 class="font-serif text-2xl font-bold text-gray-900">Opening Hours</h3>
                <p class="text-xs text-gray-500">Local Timezone: {{ businessData.timezone }}</p>
              </div>

              <!-- Today's Alert Pill -->
              <div class="p-3.5 rounded-xl border flex items-center justify-between text-xs sm:text-sm font-semibold"
                :class="isOpenToday ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-amber-50 border-amber-200 text-amber-900'"
              >
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-full" :class="isOpenToday ? 'bg-emerald-500' : 'bg-amber-500'"></span>
                  <span>{{ currentDayHours }}</span>
                </div>
                <span>{{ todayName }}</span>
              </div>

              <!-- Weekly Schedule List -->
              <div class="space-y-2 text-sm">
                <div 
                  v-for="day in daysOrder" 
                  :key="day"
                  class="flex items-center justify-between py-2 px-3 rounded-lg transition-colors"
                  :class="day === todayName ? 'bg-rose-50 font-bold text-rose-900 border border-rose-200' : 'text-gray-700 hover:bg-gray-50'"
                >
                  <span>{{ day }}</span>
                  <span class="font-medium">
                    <template v-if="businessData.openHours[day as keyof typeof businessData.openHours]">
                      {{ businessData.openHours[day as keyof typeof businessData.openHours].join(', ') }}
                    </template>
                    <template v-else>
                      Closed
                    </template>
                  </span>
                </div>
              </div>

              <div class="pt-2 text-xs text-gray-500">
                * Note: Mondays &amp; Wednesdays are closed for scheduled maintenance &amp; institute workshops.
              </div>
            </div>

            <!-- Location Details & Directions Column -->
            <div class="lg:col-span-7 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold tracking-widest text-rose-700 uppercase">Find Us Easily</span>
                <h3 class="font-serif text-3xl font-bold text-gray-900">
                  Salon Address &amp; Contact
                </h3>
              </div>

              <div class="bg-white p-6 rounded-3xl border border-rose-100 shadow-lg space-y-5">
                
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-2xl bg-rose-50 text-rose-700 border border-rose-100 shrink-0">
                    <UIcon name="i-heroicons-map-pin" class="w-6 h-6" />
                  </div>
                  <div class="space-y-1">
                    <h4 class="font-bold text-gray-900 text-base">Salon Location</h4>
                    <p class="text-sm text-gray-700 leading-relaxed">
                      {{ businessData.address }}
                    </p>
                    <p class="text-xs text-rose-700 font-medium">Landmark: Near Lavish Restaurant, G-8 Markaz</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-2xl bg-rose-50 text-rose-700 border border-rose-100 shrink-0">
                    <UIcon name="i-heroicons-phone" class="w-6 h-6" />
                  </div>
                  <div class="space-y-1">
                    <h4 class="font-bold text-gray-900 text-base">Phone &amp; WhatsApp Appointments</h4>
                    <p class="text-sm text-gray-700">
                      <a :href="`tel:${formatPhoneForTel(businessData.phone)}`" class="hover:text-rose-700 hover:underline font-semibold">
                        {{ businessData.phone }}
                      </a>
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-2xl bg-rose-50 text-rose-700 border border-rose-100 shrink-0">
                    <UIcon name="i-heroicons-user" class="w-6 h-6" />
                  </div>
                  <div class="space-y-1">
                    <h4 class="font-bold text-gray-900 text-base">Salon Owner</h4>
                    <p class="text-sm text-gray-700">Sadia (Chief Stylist &amp; Institute Educator)</p>
                  </div>
                </div>

                <!-- Google Maps Direction Button -->
                <div class="pt-2 flex flex-col sm:flex-row gap-4">
                  <a 
                    :href="businessData.link" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="flex-1 inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full bg-rose-700 hover:bg-rose-800 text-white font-semibold shadow-xs transition-colors"
                  >
                    <UIcon name="i-heroicons-map" class="w-5 h-5" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                  <a 
                    :href="`tel:${formatPhoneForTel(businessData.phone)}`" 
                    class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full bg-rose-50 text-rose-800 hover:bg-rose-100 border border-rose-200 font-semibold transition-colors"
                  >
                    <UIcon name="i-heroicons-phone" class="w-5 h-5" />
                    <span>Call Now</span>
                  </a>
                </div>

              </div>

            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-gray-900 text-white pt-16 pb-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8">
          
          <!-- Column 1: Brand Info -->
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-full bg-rose-700 text-white flex items-center justify-center font-serif text-xl font-bold">
                A
              </div>
              <span class="font-serif text-xl font-bold text-white">
                Abelia Beauty Salon &amp; Institute
              </span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed max-w-sm">
              Your premier salon in G-8 Markaz, Islamabad for bridal makeup, Nikkah glam, lowlights, highlights, protein hair treatments, manicures, and professional beauty training courses by Sadia.
            </p>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="md:col-span-3 space-y-3">
            <h4 class="font-serif text-lg font-bold text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-rose-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-rose-400 transition-colors">Salon Services</a></li>
              <li><a href="#institute" class="hover:text-rose-400 transition-colors">Beauty Institute Courses</a></li>
              <li><a href="#reviews" class="hover:text-rose-400 transition-colors">Customer Testimonials</a></li>
              <li><a href="#hours-location" class="hover:text-rose-400 transition-colors">Hours &amp; Directions</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact & Hours -->
          <div class="md:col-span-4 space-y-3">
            <h4 class="font-serif text-lg font-bold text-white">Contact Info</h4>
            <div class="text-sm text-gray-400 space-y-2">
              <p class="flex items-start gap-2">
                <UIcon name="i-heroicons-map-pin" class="w-4 h-4 text-rose-500 shrink-0 mt-1" />
                <span>Lavish Restaurant, G-8 Markaz, Islamabad, Pakistan</span>
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-heroicons-phone" class="w-4 h-4 text-rose-500 shrink-0" />
                <a :href="`tel:${formatPhoneForTel(businessData.phone)}`" class="hover:text-rose-300">
                  {{ businessData.phone }}
                </a>
              </p>
              <p class="flex items-center gap-2 text-xs text-emerald-400">
                <UIcon name="i-heroicons-clock" class="w-4 h-4 shrink-0" />
                <span>Tue - Sun: 11:00 AM – 8:00 PM (Mon &amp; Wed Closed)</span>
              </p>
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-gray-800 text-center text-xs text-gray-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessData.title }}. All rights reserved.</p>
          <p class="text-gray-400">Designed for Abelia Beauty Salon &amp; Institute • G-8 Markaz, Islamabad</p>
        </div>

      </div>
    </footer>

    <!-- APPOINTMENT MODAL DIALOG -->
    <div v-if="isBookingModalOpen" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/50 backdrop-blur-xs">
      <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 space-y-6 shadow-2xl border border-rose-100 relative">
        <button 
          @click="isBookingModalOpen = false" 
          aria-label="Close modal"
          class="absolute top-5 right-5 p-2 rounded-full text-gray-400 hover:text-gray-700 hover:bg-gray-100"
        >
          <UIcon name="i-heroicons-x-mark" class="w-6 h-6" />
        </button>

        <div class="space-y-2">
          <span class="text-xs font-bold text-rose-700 uppercase tracking-widest">Book Your Session</span>
          <h3 class="font-serif text-2xl font-bold text-gray-900">Appointment with Sadia &amp; Team</h3>
          <p class="text-xs sm:text-sm text-gray-600">
            For fastest booking confirmation, call or message us directly on phone or visit our G-8 Markaz salon.
          </p>
        </div>

        <div class="p-4 rounded-2xl bg-rose-50 border border-rose-100 space-y-3">
          <div class="flex items-center gap-3">
            <UIcon name="i-heroicons-phone" class="w-6 h-6 text-rose-700" />
            <div>
              <p class="text-xs text-gray-500 font-medium">Direct Salon Phone</p>
              <a :href="`tel:${formatPhoneForTel(businessData.phone)}`" class="text-lg font-bold text-rose-900 hover:underline">
                {{ businessData.phone }}
              </a>
            </div>
          </div>
          <p class="text-xs text-gray-600">
            Available Tuesday to Sunday, 11:00 AM – 8:00 PM.
          </p>
        </div>

        <div class="flex flex-col sm:flex-row gap-3 pt-2">
          <a 
            :href="`tel:${formatPhoneForTel(businessData.phone)}`"
            class="flex-1 inline-flex items-center justify-center gap-2 px-6 py-3 rounded-full bg-rose-700 hover:bg-rose-800 text-white font-semibold transition-colors"
          >
            <UIcon name="i-heroicons-phone" class="w-5 h-5" />
            <span>Call Now to Book</span>
          </a>
          <button 
            @click="isBookingModalOpen = false"
            class="px-6 py-3 rounded-full border border-gray-300 text-gray-700 hover:bg-gray-50 font-semibold"
          >
            Close
          </button>
        </div>
      </div>
    </div>

  </div>
</template>

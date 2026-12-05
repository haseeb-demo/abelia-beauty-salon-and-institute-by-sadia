<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Hardcoded static business data fallback matching JSON input
const staticData = {
  title: "Abelia Beauty Salon and Institute by sadia",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Lavish resturent, lavish resturent, G-8 Markaz G 8 Markaz G-8, Islamabad, 44000, Pakistan",
  phone: "+92 307 5729000",
  plus_code: "M2XX+G6 Islamabad, Pakistan",
  review_count: 196,
  review_rating: 4.4,
  reviews_per_rating: {
    "1": 24,
    "2": 2,
    "3": 4,
    "4": 13,
    "5": 153
  },
  latitude: 33.6988704,
  longitude: 73.0480642,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdU-ueH2Dtnt8l_5xS9y7ioF4EcvlN22Cf0Ibe8xJEcKtQHtR3XGDaP1o0BerW8iM6DpW6aUMJhUf_lVCMpSEnc0w5DLan7fJlEEuyjyMHFtf5YZRqeVSMxYwM03_zZYmVLOcZf=w408-h611-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJ-T0xAtS_3zgRJiJ7VqBdkZ0",
  link: "https://www.google.com/maps/place/Abelia+Beauty+Salon+and+Institute+by+sadia/data=!4m7!3m6!1s0x38dfbfd402313df9:0x9d915da0567b2226!8m2!3d33.6988704!4d73.0480642!16s%2Fg%2F11gy29jzn7!19sChIJ-T0xAtS_3zgRJiJ7VqBdkZ0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    borough: "G-8 Markaz G 8 Markaz G-8",
    street: "Lavish resturent, lavish resturent",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  open_hours: {
    "Monday": ["Closed"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["Closed"],
    "Thursday": ["11 AM–8 PM"],
    "Friday": ["11 AM–8 PM"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["11 AM–8 PM"]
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
  user_reviews: [
    {
      Name: "samz Turk",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUG83IrEM5o7mzy38YWn7cJT9IRs0fQbuctjE_X1TSo1Pg9X_LO=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "It was my 4th visit and like before their services are excellent.. staff is well trained & quick... The owner Sadia & staff welcome you with smile & gave you a princess treatment during your services...\nTheir manicure & pedicure is so good...\nIf you want lowlights & highlights this is the best place for it.. Sadia is expert in all hair treatments...rates of service are so economical... Highly recommend...",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLexZwHvTORNxnpQubITesvekc8cS-L8QX8Mjmfa5JkYr9ijlcwRYY-bw8ConmX-qRQ4YTSLr-dzAQ2yng3SJs0r7rywseT5d3Y70Z2K8MZLUU2RsEkINQ6327Fo44VK8PvnmSc_Zaj3rz3q=k-no"
      ],
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2s5V2FFNVBkMm81TTFOVVJIQkZZalZ2TFdWMlJHYxAB",
      published_at: "2026-10-14T05:05:00.567914Z"
    },
    {
      Name: "Hafsa Tariq",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ4DP4OAwlbyu2I87kdAgYF8MFhO-X8Tah0GGm9qE-vqdiDsA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my Nikkah look done by Abelia Beauty Salon and I couldn't have asked for better! They gave me such a soft, elegant and natural glam that looked perfect in person and in pictures. My hair, makeup and dupatta setting stayed flawless throughout the event. The team was so polite, calm and professional, they made me feel so relaxed on my big day. Highly recommended for brides who want a classy, timeless Nikkah look. Thank you Abelia Beauty Salon for making my day so special! ❤️",
      Images: null,
      When: "2 weeks ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT214aFQxaFlZbDlPTW0xc2IzQnVYMWw2WDJnMk1VRRAB",
      published_at: "2026-11-15T16:46:41.177422Z"
    },
    {
      Name: "Nida Gul",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUw_asbOONJXNizMGLXiwgm_8pcyY0U9jSkkw14McfxmKGhw9o=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Loved my haircut . Took 2 deals from them. Services were extremely professional. Definitely coming back for more.. The owner was so sweet and explaining everything by herself. They definitely know what they are doing.\nAnita deserves a round of applause for giving me best ever haircut.. Love it. Keep it up.",
      Images: null,
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2nGNWVFRmZRbGN0VGtNNWVWOHdZVU0yYVRsR1YzYxAB",
      published_at: "2026-09-09T16:50:44.272968Z"
    },
    {
      Name: "Sundas Abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJuvMXXvX5R-AUBvvdn8kBMLf9kHNtBfGLIp-ahpZXdODy8_Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had a wonderful experience at Abelia Salon! I got a haircut, blow-dry, and protein treatment, and I absolutely loved the results. ✨\nSadia and her staff are very professional, friendly, and welcoming. My hair feels so smooth, healthy, and beautifully styled. Really happy with the overall service and experience. Highly recommended! ❤️✨",
      Images: null,
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2w5WU5VTTRTMjlRYzBaSk4zWjZSMWgwU0daMmMyYxAB",
      published_at: "2026-09-16T11:07:20.073434Z"
    },
    {
      Name: "Maria Riaz Yousafzai",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUHtL_uBX_ldEpQkMQLHnT-2_uFoLzxX8p1lAZLcArureyiETkheg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Sadia and her entire staff are highly cooperative. I had to go to an important event and the MUA, I booked, ruined my makeup. I called Sadia, and she quickly did my makeup. She is highly skilled,Ma Shaa Allah. I got lots of compliments ☺️",
      Images: null,
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xwemVreE9lR1paVWpCRmMzcFdXa1ZwZDFaaWFuYxAB",
      published_at: "2026-10-02T10:37:38.012114Z"
    }
  ]
}

// Single data source
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return liveData.value || staticData
})

// Helper Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function formatPhoneUrl(phoneStr: unknown): string {
  const cleaned = cleanString(phoneStr)
  if (!cleaned) return ''
  return `tel:${cleaned.replace(/[^\d+]/g, '')}`
}

// Business details computed
const businessTitle = computed(() => cleanString(b.value?.title) || 'Abelia Beauty Salon & Institute')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const businessAddress = computed(() => cleanString(b.value?.address) || 'G-8 Markaz, Islamabad, Pakistan')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 307 5729000')
const phoneUrl = computed(() => formatPhoneUrl(businessPhone.value))
const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 4.4)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 196)
const googleMapsLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`)
const cityLocation = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const boroughLocation = computed(() => cleanString(b.value?.complete_address?.borough) || 'G-8 Markaz')

// Enabled attributes
const enabledAttributes = computed(() => {
  const groups = safeArray<{ options?: { name: string; enabled: boolean }[] }>(b.value?.about)
  const list: string[] = []
  for (const g of groups) {
    const opts = safeArray<{ name: string; enabled: boolean }>(g?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        list.push(cleanString(opt.name))
      }
    }
  }
  return list.filter(Boolean)
})

// Mobile drawer state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Client-side Today's hours highlight
const currentDayName = ref<string | null>(null)

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const now = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(now)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Hours processing
const hoursDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const formattedHours = computed(() => {
  const rawHours = b.value?.open_hours as Record<string, string[]> | undefined
  if (!rawHours) return []
  return hoursDays.map((day) => {
    const times = rawHours[day]
    const isClosed = !times || times.length === 0 || times.some(t => t.toLowerCase().includes('closed'))
    const displayTime = isClosed ? 'Closed' : safeArray(times).join(', ')
    return {
      day,
      time: displayTime,
      isClosed,
      isToday: currentDayName.value === day
    }
  })
})

// Reviews processing
const selectedReviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  const seen = new Set<string>()
  const result = []

  for (const rev of list) {
    const id = cleanString(rev?.review_id) || cleanString(rev?.Name)
    if (!id || seen.has(id)) continue
    seen.add(id)

    const text = cleanString(rev?.text_original) || cleanString(rev?.text_translated) || cleanString(rev?.Description)
    if (!text) continue

    const imgs = safeArray<string>(rev?.Images).filter(img => typeof img === 'string' && img.startsWith('http'))
    const rating = safeNumber(rev?.Rating) || 5

    result.push({
      id,
      name: cleanString(rev?.Name) || 'Satisfied Client',
      profilePic: cleanString(rev?.ProfilePicture),
      rating,
      text,
      when: cleanString(rev?.When) || 'Recently',
      images: imgs,
      initial: (cleanString(rev?.Name) || 'S').charAt(0).toUpperCase()
    })
  }

  return result.slice(0, 6)
})

// Expand review text ref map
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Rating breakdown
const ratingBreakdown = computed(() => {
  const map = b.value?.reviews_per_rating as Record<string, number> | undefined
  const total = reviewCountVal.value || 1
  return [5, 4, 3, 2, 1].map((star) => {
    const count = safeNumber(map?.[String(star)]) || 0
    const percentage = Math.round((count / total) * 100)
    return { star, count, percentage }
  })
})

// Images / Gallery
const galleryImages = computed(() => {
  const items: Array<{ url: string; alt: string; source: 'thumbnail' | 'review' }> = []
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && thumb.startsWith('http')) {
    items.push({
      url: thumb,
      alt: `${businessTitle.value} interior and styling showcase`,
      source: 'thumbnail'
    })
  }

  // Add review photos
  for (const rev of selectedReviews.value) {
    for (const imgUrl of rev.images) {
      if (items.length >= 9) break
      items.push({
        url: imgUrl,
        alt: `Client result photo shared by ${rev.name} at ${businessTitle.value}`,
        source: 'review'
      })
    }
  }

  return items
})

// Image error handler
function handleImgError(event: Event) {
  const el = event.target as HTMLImageElement
  if (el && el.parentElement) {
    el.parentElement.style.display = 'none'
  }
}

// Google Maps Embed URL safely built
const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber((b.value as any)?.longtitude)

  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
  }

  const addr = businessAddress.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=16&output=embed`
  }
  return ''
})

// FAQ Items derived directly from data
const faqList = computed(() => [
  {
    q: `What beauty and hair services does ${businessTitle.value} offer?`,
    a: `${businessTitle.value} specializes in bridal & Nikkah glam makeup, custom hair treatments (lowlights, highlights, protein treatments, haircuts, and blow-dry), deluxe manicures and pedicures, and professional institute beauty training.`
  },
  {
    q: `Where is the salon located in Islamabad?`,
    a: `We are conveniently located at ${businessAddress.value}. Parking facilities include wheelchair accessible parking.`
  },
  {
    q: `What are the operating hours for ${businessTitle.value}?`,
    a: `We are open Tuesday through Sunday from 11:00 AM to 8:00 PM. We are closed on Mondays and Wednesdays.`
  },
  {
    q: `How can I book an appointment or bridal consultation?`,
    a: `You can reach us directly via phone at ${businessPhone.value} or use the contact form on this page to send us a message directly to arrange your visit or bridal booking.`
  },
  {
    q: `Are wheelchair accessible facilities available?`,
    a: `Yes, ${businessTitle.value} features a wheelchair accessible parking lot for our clients' convenience.`
  }
])

// Structured FAQ Schema mapping
const faqSchemaItems = computed(() => {
  return faqList.value.map(item => ({
    '@type': 'Question',
    'name': item.q,
    'acceptedAnswer': {
      '@type': 'Answer',
      'text': item.a
    }
  }))
})

// SEO & Metadata setup
const seoTitle = `${businessTitle.value} | ${businessCategory.value} in ${boroughLocation.value}, ${cityLocation.value}`
const seoDesc = `Expert bridal glam, Nikkah makeup, hair protein treatments, lowlights, and manicure/pedicure at ${businessTitle.value} in G-8 Markaz, Islamabad. Rated 4.4⭐ from 196+ reviews.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

// Mandatory Open Graph Declarations exactly as required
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

// Schema.org LocalBusiness registration
useSchemaOrg([
  {
    '@context': 'https://schema.org',
    '@type': 'HealthAndBeautyBusiness',
    'name': businessTitle.value,
    'description': seoDesc,
    'telephone': businessPhone.value,
    'address': {
      '@type': 'PostalAddress',
      'streetAddress': cleanString(b.value?.complete_address?.street) || 'G-8 Markaz',
      'addressLocality': cityLocation.value,
      'postalCode': cleanString(b.value?.complete_address?.postal_code) || '44000',
      'addressCountry': 'PK'
    },
    'geo': {
      '@type': 'GeoCoordinates',
      'latitude': safeNumber(b.value?.latitude) || 33.6988704,
      'longitude': safeNumber(b.value?.longitude) || 73.0480642
    },
    'url': googleMapsLink.value,
    'image': cleanString(b.value?.thumbnail) || undefined,
    'aggregateRating': {
      '@type': 'AggregateRating',
      'ratingValue': ratingVal.value,
      'reviewCount': reviewCountVal.value
    }
  },
  {
    '@context': 'https://schema.org',
    '@type': 'FAQPage',
    'mainEntity': faqSchemaItems.value
  }
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Contact Form Reactive Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMsg = ref('')

function validateEmail(emailStr: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailStr)
}

function handleContactSubmit() {
  formStatus.value = 'sending'
  formFeedbackMsg.value = ''
  formErrors.value = { name: '', email: '', message: '' }

  // Spam Honeypot Protection
  if (formState.value.website.trim() !== '') {
    formStatus.value = 'success'
    formFeedbackMsg.value = 'Your message has been prepared for dispatch.'
    return
  }

  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const phoneVal = formState.value.phone.trim()
  const messageVal = formState.value.message.trim()

  let hasError = false

  if (!nameVal) {
    formErrors.value.name = 'Please enter your name.'
    hasError = true
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be less than 100 characters.'
    hasError = true
  }

  if (!emailVal) {
    formErrors.value.email = 'Please enter your email address.'
    hasError = true
  } else if (!validateEmail(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please provide a valid email address.'
    hasError = true
  }

  if (!messageVal) {
    formErrors.value.message = 'Please enter your message.'
    hasError = true
  } else if (messageVal.length > 2000) {
    formErrors.value.message = 'Message must be less than 2000 characters.'
    hasError = true
  }

  if (hasError) {
    formStatus.value = 'error'
    formFeedbackMsg.value = 'Please correct the highlighted errors above.'
    return
  }

  // Build mailto action safely
  const subject = `Enquiry from ${nameVal} via Website`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}${phoneVal ? `\nPhone: ${phoneVal}` : ''}\n\nMessage:\n${messageVal}`

  // Standard recipient fallback using phone/business identifier
  const mailtoUrl = `mailto:info@abeliasalon.pk?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedbackMsg.value = 'Your email application should have opened with your message ready to send. If it did not, please call us directly.'
  } catch {
    formStatus.value = 'error'
    formFeedbackMsg.value = 'Could not automatically open your email client. Please call or email us directly.'
  }
}

// Current Year
const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 selection:bg-rose-100 selection:text-rose-900 font-sans antialiased flex flex-col"
       style="--brand: #9d174d; --brand-dark: #831843; --brand-soft: #fdf2f8; --brand-ink: #9d174d;">

    <!-- Accessibility Skip Link -->
    <a href="#main-content"
       class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-rose-900 focus:text-white focus:rounded-lg focus:shadow-lg focus:outline-hidden">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-rose-100/80 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Brand Title -->
        <a href="#" class="group flex items-center gap-3 focus:outline-hidden focus:ring-2 focus:ring-rose-700 rounded-lg p-1">
          <div class="size-10 rounded-full bg-(--brand-soft) border border-rose-200/60 flex items-center justify-center shrink-0 text-(--brand-ink) font-serif font-bold text-xl group-hover:scale-105 transition-transform">
            A
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-semibold text-lg leading-tight tracking-tight text-slate-900 group-hover:text-(--brand-ink) transition-colors line-clamp-1">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-rose-800/80 font-medium tracking-wide">
              {{ businessCategory }} • {{ boroughLocation }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchors -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:text-(--brand-ink)">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:text-(--brand-ink)">Services & Training</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:text-(--brand-ink)">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:text-(--brand-ink)">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:text-(--brand-ink)">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:text-(--brand-ink)">FAQ</a>
        </nav>

        <!-- Header CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a :href="phoneUrl"
             class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs hover:shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-700 focus:ring-offset-2">
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Hamburger Button -->
        <button type="button"
                @click="toggleMobileMenu"
                class="md:hidden p-2.5 rounded-lg text-slate-700 hover:bg-rose-50 hover:text-rose-900 focus:outline-hidden focus:ring-2 focus:ring-rose-700"
                :aria-expanded="isMobileMenuOpen"
                aria-controls="mobile-navigation"
                aria-label="Toggle navigation menu">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 shrink-0" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div v-show="isMobileMenuOpen"
           id="mobile-navigation"
           class="md:hidden border-b border-rose-100 bg-white/98 px-4 pt-2 pb-6 space-y-3 shadow-xl">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-slate-800 hover:text-(--brand-ink)">About Us</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-slate-800 hover:text-(--brand-ink)">Services & Specialities</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-base font-medium text-slate-800 hover:text-(--brand-ink)">Client Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-base font-medium text-slate-800 hover:text-(--brand-ink)">Opening Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-base font-medium text-slate-800 hover:text-(--brand-ink)">Location & Directions</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-base font-medium text-slate-800 hover:text-(--brand-ink)">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-base font-medium text-slate-800 hover:text-(--brand-ink)">Contact Us</a>

        <div class="pt-2">
          <a :href="phoneUrl"
             class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm">
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="grow">

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-linear-to-b from-rose-50/60 via-white to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Copy -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- Badges -->
              <div class="inline-flex flex-wrap items-center justify-center lg:justify-start gap-2.5">
                <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase">
                  {{ businessCategory }}
                </UBadge>
                <div v-if="ratingVal" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-50 border border-amber-200/80 text-amber-900 text-xs font-semibold">
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400 shrink-0" aria-hidden="true" />
                  <span>{{ ratingVal.toFixed(1) }} Rating ({{ reviewCountVal }} Google Reviews)</span>
                </div>
              </div>

              <!-- Main Heading -->
              <h1 class="text-3xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 tracking-tight leading-tight text-balance">
                Elevate Your Grace with Expert Hair & Nikkah Glam
              </h1>

              <!-- Subtitle -->
              <p class="text-base sm:text-lg text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-pretty">
                Islamabad's premier beauty studio in {{ boroughLocation }}. Renowned for soft, elegant Nikkah transformations, expert hair lowlights, protein treatments, and personalized salon care by Sadia and her team.
              </p>

              <!-- CTA Actions -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a :href="phoneUrl"
                   class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-full text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-700">
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call Now for Appointment</span>
                </a>
                <a href="#contact"
                   class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full text-base font-semibold text-rose-950 bg-rose-100/70 hover:bg-rose-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-700">
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Send Message</span>
                </a>
              </div>

              <!-- Trust Attributes -->
              <div class="pt-4 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-xs text-slate-600 font-medium border-t border-rose-100/80">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-rose-700 shrink-0" aria-hidden="true" />
                  <span>Bridal & Nikkah Specialist</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-rose-700 shrink-0" aria-hidden="true" />
                  <span>Hair & Protein Treatments</span>
                </div>
                <div v-if="enabledAttributes.length > 0" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-accessibility" class="size-4 text-rose-700 shrink-0" aria-hidden="true" />
                  <span>{{ enabledAttributes[0] }}</span>
                </div>
              </div>

            </div>

            <!-- Hero Visual Showcase -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl bg-linear-to-tr from-rose-200 to-rose-50 p-3 shadow-xl">
                <div class="overflow-hidden rounded-2xl bg-white aspect-4/5 relative">
                  <img v-if="galleryImages.length > 0"
                       :src="galleryImages[0].url"
                       :alt="galleryImages[0].alt"
                       fetchpriority="high"
                       loading="eager"
                       decoding="async"
                       referrerpolicy="no-referrer"
                       @error="handleImgError"
                       class="w-full h-full object-cover transition-transform duration-500 hover:scale-105" />
                  
                  <!-- Fallback Illustration if image missing -->
                  <div v-else class="w-full h-full bg-gradient-to-br from-rose-100 to-amber-50 flex flex-col items-center justify-center p-8 text-center">
                    <div class="size-20 rounded-full bg-white/80 shadow-inner flex items-center justify-center text-rose-800 mb-4">
                      <UIcon name="i-lucide-sparkles" class="size-10 shrink-0" aria-hidden="true" />
                    </div>
                    <span class="font-serif text-2xl font-bold text-slate-900">{{ businessTitle }}</span>
                    <span class="text-sm text-slate-600 mt-2">Bespoke Beauty & Institute in {{ cityLocation }}</span>
                  </div>

                  <!-- Overlay Badge -->
                  <div class="absolute bottom-4 left-4 right-4 p-4 rounded-xl bg-white/90 backdrop-blur-md shadow-lg border border-white/50 flex items-center justify-between">
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-rose-900">Client Favorite</p>
                      <p class="text-sm font-bold text-slate-900">Hair & Bridal Transformation</p>
                    </div>
                    <div class="flex items-center text-amber-500 font-bold text-sm gap-1">
                      <UIcon name="i-lucide-star" class="size-4 fill-current shrink-0" aria-hidden="true" />
                      <span>4.4 / 5.0</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Business Highlights Bar -->
      <section class="bg-white border-y border-rose-100 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-rose-50/50 border border-rose-100/60">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)">4.4 ⭐</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">196+ Google Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-rose-50/50 border border-rose-100/60">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)">G-8 Markaz</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Prime Islamabad Location</div>
            </div>

            <div class="p-4 rounded-xl bg-rose-50/50 border border-rose-100/60">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)">Nikkah Glam</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Soft & Timeless Makeup</div>
            </div>

            <div class="p-4 rounded-xl bg-rose-50/50 border border-rose-100/60">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-(--brand-ink)">Accessible</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Wheelchair Parking Lot</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold tracking-widest uppercase text-rose-800">
                <UIcon name="i-lucide-flower-2" class="size-4 shrink-0" aria-hidden="true" />
                <span>Welcome to {{ businessTitle }}</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 leading-tight">
                Dedicated Beauty Artistry & Professional Training
              </h2>

              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                At {{ businessTitle }}, we are passionate about providing a tranquil, welcoming sanctuary for women seeking flawless beauty services in {{ cityLocation }}. Located in {{ boroughLocation }}, our salon offers a refined touch for every client—whether preparing for your Nikkah, refreshing your style with expert lowlights, or indulging in restorative hair protein care.
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Clients frequently highlight our warm atmosphere, courteous team, and precise attention to detail. Sadia and her experienced stylists take pride in delivering personalized care that makes every client feel truly special.
              </p>

              <!-- Feature checklist -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-rose-100 shadow-xs">
                  <UIcon name="i-lucide-sparkles" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Flawless Bridal Setting</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Soft, elegant makeup & dupatta drape that stays picture-perfect all day.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-rose-100 shadow-xs">
                  <UIcon name="i-lucide-scissors" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Expert Hair Styling</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Lowlights, highlights, protein treatments, haircuts & blow-dry care.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-rose-100 shadow-xs">
                  <UIcon name="i-lucide-heart-handshake" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Welcoming Care</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Courteous staff dedicated to making your visit soothing and comfortable.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-rose-100 shadow-xs">
                  <UIcon name="i-lucide-graduation-cap" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Beauty Institute</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Professional training programs in styling & cosmetology techniques.</p>
                  </div>
                </div>
              </div>

            </div>

            <!-- Right Info Card -->
            <div class="lg:col-span-5">
              <div class="rounded-3xl bg-white p-8 border border-rose-100 shadow-md space-y-6">
                <h3 class="text-xl font-serif font-bold text-slate-900 border-b border-rose-100 pb-4">
                  Salon Overview
                </h3>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="font-semibold text-slate-900 block">Address</span>
                      <span class="text-slate-600 leading-snug block">{{ businessAddress }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="font-semibold text-slate-900 block">Direct Contact</span>
                      <a :href="phoneUrl" class="text-(--brand-ink) font-medium hover:underline">{{ businessPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="font-semibold text-slate-900 block">Operating Hours</span>
                      <span class="text-slate-600 block">Tue–Sun: 11:00 AM – 8:00 PM (Closed Mon & Wed)</span>
                    </div>
                  </div>

                  <div v-if="enabledAttributes.length > 0" class="flex items-start gap-3 pt-2 border-t border-rose-50">
                    <UIcon name="i-lucide-parking-circle" class="size-5 text-rose-700 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="font-semibold text-slate-900 block">Accessibility</span>
                      <span class="text-slate-600 block">{{ enabledAttributes.join(', ') }}</span>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a :href="googleMapsLink"
                     target="_blank"
                     rel="noopener noreferrer"
                     class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl text-sm font-semibold text-rose-900 bg-rose-50 hover:bg-rose-100 border border-rose-200 transition-colors">
                    <UIcon name="i-lucide-navigation" class="size-4 shrink-0" aria-hidden="true" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase">
              Our Signature Offerings
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Beauty & Hair Specialties
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Crafted to accentuate your natural beauty with expert care, premium treatments, and flawless finishing.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Service 1: Nikkah & Bridal Glam -->
            <div class="rounded-2xl bg-rose-50/40 p-8 border border-rose-100 hover:shadow-lg transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-100 text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-crown" class="size-6 shrink-0" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Nikkah & Bridal Glam</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Specialized soft, natural, and timeless bridal transformations. Includes hair styling, makeup application, and precise dupatta setting designed to stay flawless throughout your event.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-rose-100/60 flex items-center justify-between text-xs font-semibold text-rose-900">
                <span>Custom Bridal Consultations</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 2: Expert Hair Treatments -->
            <div class="rounded-2xl bg-rose-50/40 p-8 border border-rose-100 hover:shadow-lg transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-100 text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-scissors" class="size-6 shrink-0" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Hair Coloring & Treatments</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Comprehensive hair care including expert lowlights, highlights, protein treatments, custom haircuts, and professional blow-dry styling tailored to your hair type.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-rose-100/60 flex items-center justify-between text-xs font-semibold text-rose-900">
                <span>Healthy Hair Restorations</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 3: Manicure & Pedicure -->
            <div class="rounded-2xl bg-rose-50/40 p-8 border border-rose-100 hover:shadow-lg transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-100 text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6 shrink-0" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Manicure & Pedicure Care</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Relaxing hand and foot treatments delivered by trained staff. Rejuvenate your skin, shape your nails, and enjoy pampering treatment in a hygienic environment.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-rose-100/60 flex items-center justify-between text-xs font-semibold text-rose-900">
                <span>Pampering Nail Care</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 4: Event Makeup -->
            <div class="rounded-2xl bg-rose-50/40 p-8 border border-rose-100 hover:shadow-lg transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-100 text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-palette" class="size-6 shrink-0" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Party & Event Glam</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Quick, high-skill makeup transformations for weddings, formal functions, and special events. Skilled application designed to enhance your natural features.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-rose-100/60 flex items-center justify-between text-xs font-semibold text-rose-900">
                <span>Event-Ready Looks</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
              </div>
            </div>

            <!-- Service 5: Beauty Institute -->
            <div class="rounded-2xl bg-rose-50/40 p-8 border border-rose-100 hover:shadow-lg transition-all flex flex-col justify-between md:col-span-2 lg:col-span-2">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-rose-100 text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-graduation-cap" class="size-6 shrink-0" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Beauty Institute & Professional Training</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Aspiring beauty professionals can learn directly under experienced salon leadership. Our institute offers practical hands-on instruction in hair treatments, makeup artistry, aesthetics, and client management.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-rose-100/60 flex items-center justify-between text-xs font-semibold text-rose-900">
                <span>Enquire About Courses</span>
                <a href="#contact" class="hover:underline flex items-center gap-1">
                  <span>Contact Institute</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Gallery Section (if real images exist) -->
      <section v-if="galleryImages.length >= 2" class="py-16 lg:py-24 bg-slate-50 border-t border-rose-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase">
              Visual Showcase
            </UBadge>
            <h2 class="text-3xl font-serif font-bold text-slate-900">
              Salon & Client Moments
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Explore authentic glimpses of work and real client result photos shared by our salon visitors.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages"
                 :key="idx"
                 class="group overflow-hidden rounded-2xl bg-white border border-rose-100 shadow-xs hover:shadow-md transition-all relative aspect-4/3">
              <img :src="img.url"
                   :alt="img.alt"
                   loading="lazy"
                   decoding="async"
                   referrerpolicy="no-referrer"
                   @error="handleImgError"
                   class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity p-4 flex items-end">
                <span class="text-xs text-white font-medium">{{ img.alt }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-16 lg:py-24 bg-rose-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="inline-block px-3.5 py-1 rounded-full bg-rose-800 text-rose-200 text-xs font-semibold tracking-widest uppercase">
              Why Clients Prefer Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white">
              The Abelia Difference
            </h2>
            <p class="text-rose-200 text-base sm:text-lg">
              Here is what our clients frequently highlight in their reviews.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-rose-950/60 border border-rose-800/60 space-y-4">
              <div class="size-12 rounded-xl bg-rose-800 text-rose-200 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6 shrink-0" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-white">Princess Treatment</h3>
              <p class="text-rose-200 text-sm leading-relaxed">
                Reviewers consistently mention receiving a warm, smiling welcome and attentive care that makes every visit relaxing.
              </p>
              <span class="inline-block text-xs text-rose-300 font-medium pt-2">— Attributed to client reviews</span>
            </div>

            <div class="p-8 rounded-2xl bg-rose-950/60 border border-rose-800/60 space-y-4">
              <div class="size-12 rounded-xl bg-rose-800 text-rose-200 flex items-center justify-center">
                <UIcon name="i-lucide-award" class="size-6 shrink-0" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-white">Expert Hair Masterclass</h3>
              <p class="text-rose-200 text-sm leading-relaxed">
                Clients celebrate Sadia’s expertise in lowlights, highlights, and protein treatments, praising the smooth and healthy finish.
              </p>
              <span class="inline-block text-xs text-rose-300 font-medium pt-2">— Attributed to client reviews</span>
            </div>

            <div class="p-8 rounded-2xl bg-rose-950/60 border border-rose-800/60 space-y-4">
              <div class="size-12 rounded-xl bg-rose-800 text-rose-200 flex items-center justify-center">
                <UIcon name="i-lucide-dollar-sign" class="size-6 shrink-0" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-white">Economical & Value-Packed</h3>
              <p class="text-rose-200 text-sm leading-relaxed">
                Reviewers frequently note that our high-standard beauty deals and hair treatments are offered at highly economical rates.
              </p>
              <span class="inline-block text-xs text-rose-300 font-medium pt-2">— Attributed to client reviews</span>
            </div>

          </div>

        </div>
      </section>

      <!-- Mid-Page CTA Band -->
      <section class="py-12 bg-linear-to-r from-rose-100 via-rose-50 to-rose-100 border-y border-rose-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
          <div>
            <h3 class="text-2xl font-serif font-bold text-slate-900">
              Ready for your makeover or bridal consultation?
            </h3>
            <p class="text-slate-600 text-sm mt-1">
              Call us directly to reserve your slot at {{ businessTitle }}.
            </p>
          </div>
          <div class="flex items-center gap-4 shrink-0">
            <a :href="phoneUrl"
               class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md">
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Client Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            
            <!-- Overall Rating Summary -->
            <div class="lg:col-span-4 space-y-6 p-8 rounded-3xl bg-rose-50/50 border border-rose-100">
              <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase">
                Selected Reviews
              </UBadge>

              <div>
                <div class="text-5xl font-serif font-bold text-slate-900 leading-none">
                  {{ ratingVal.toFixed(1) }}
                </div>
                <div class="flex items-center gap-1 text-amber-400 my-2">
                  <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" aria-hidden="true" />
                  <UIcon name="i-lucide-star-half" class="size-5 fill-current shrink-0" aria-hidden="true" />
                </div>
                <p class="text-xs text-slate-500">Based on {{ reviewCountVal }} verified client reviews on Google</p>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="space-y-2 pt-4 border-t border-rose-100">
                <div v-for="item in ratingBreakdown" :key="item.star" class="flex items-center gap-3 text-xs">
                  <span class="w-8 font-medium text-slate-700 flex items-center gap-0.5">
                    {{ item.star }} <UIcon name="i-lucide-star" class="size-3 text-amber-400 fill-current shrink-0" aria-hidden="true" />
                  </span>
                  <div class="grow h-2 rounded-full bg-rose-100 overflow-hidden">
                    <div class="h-full bg-rose-700 rounded-full" :style="{ width: `${item.percentage}%` }"></div>
                  </div>
                  <span class="w-10 text-right text-slate-500 font-mono">{{ item.count }}</span>
                </div>
              </div>

              <div class="pt-2">
                <a :href="googleMapsLink"
                   target="_blank"
                   rel="noopener noreferrer"
                   class="text-xs font-semibold text-(--brand-ink) hover:underline inline-flex items-center gap-1">
                  <span>View all reviews on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3 shrink-0" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Reviews Grid -->
            <div class="lg:col-span-8">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                
                <div v-for="rev in selectedReviews"
                     :key="rev.id"
                     class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-4">
                  
                  <div class="space-y-3">
                    <!-- Rating & Date -->
                    <div class="flex items-center justify-between">
                      <div class="flex items-center text-amber-400 gap-0.5">
                        <UIcon v-for="s in rev.rating"
                               :key="s"
                               name="i-lucide-star"
                               class="size-4 fill-current shrink-0"
                               aria-hidden="true" />
                      </div>
                      <span class="text-xs text-slate-400 font-medium">{{ rev.when }}</span>
                    </div>

                    <!-- Review Text -->
                    <div class="text-sm text-slate-700 leading-relaxed whitespace-pre-line">
                      <p>
                        {{ expandedReviews[rev.id] || rev.text.length <= 220 ? rev.text : rev.text.slice(0, 220) + '...' }}
                      </p>
                      <button v-if="rev.text.length > 220"
                              @click="toggleReviewExpand(rev.id)"
                              type="button"
                              class="text-xs font-semibold text-(--brand-ink) hover:underline mt-1 focus:outline-hidden">
                        {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                      </button>
                    </div>

                    <!-- Review Photo if available -->
                    <div v-if="rev.images.length > 0" class="pt-2">
                      <div class="size-16 rounded-lg overflow-hidden border border-rose-100">
                        <img :src="rev.images[0]"
                             :alt="`Customer photo by ${rev.name}`"
                             loading="lazy"
                             decoding="async"
                             referrerpolicy="no-referrer"
                             @error="handleImgError"
                             class="w-full h-full object-cover" />
                      </div>
                    </div>
                  </div>

                  <!-- Author Bio -->
                  <div class="flex items-center gap-3 pt-3 border-t border-slate-100">
                    <img v-if="rev.profilePic"
                         :src="rev.profilePic"
                         :alt="rev.name"
                         loading="lazy"
                         decoding="async"
                         referrerpolicy="no-referrer"
                         @error="handleImgError"
                         class="size-9 rounded-full object-cover shrink-0" />
                    <div v-else class="size-9 rounded-full bg-rose-100 text-rose-900 font-bold text-xs flex items-center justify-center shrink-0">
                      {{ rev.initial }}
                    </div>
                    <div>
                      <h4 class="text-xs font-bold text-slate-900">{{ rev.name }}</h4>
                      <span class="text-[10px] text-slate-400 block">Verified Google Reviewer</span>
                    </div>
                  </div>

                </div>

              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-rose-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase">
              Schedule Your Visit
            </UBadge>
            <h2 class="text-3xl font-serif font-bold text-slate-900">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Serving you in {{ boroughLocation }}, {{ cityLocation }}.
            </p>
          </div>

          <div class="rounded-3xl bg-white p-6 sm:p-8 border border-rose-100 shadow-md">
            <div class="divide-y divide-rose-100">
              <div v-for="item in formattedHours"
                   :key="item.day"
                   class="py-3.5 flex items-center justify-between text-sm sm:text-base px-2 rounded-lg transition-colors"
                   :class="{ 'bg-rose-50/80 font-semibold text-rose-950': item.isToday }">
                
                <div class="flex items-center gap-2">
                  <span class="font-medium text-slate-900">{{ item.day }}</span>
                  <UBadge v-if="item.isToday" color="rose" variant="solid" size="xs" class="rounded-full text-[10px]">
                    Today
                  </UBadge>
                </div>

                <div class="text-right">
                  <span v-if="item.isClosed" class="text-rose-700 font-semibold text-sm">Closed</span>
                  <span v-else class="text-slate-700 font-mono text-sm">{{ item.time }}</span>
                </div>

              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-rose-100 text-xs text-slate-500 text-center flex items-center justify-center gap-2">
              <UIcon name="i-lucide-info" class="size-4 text-rose-700 shrink-0" aria-hidden="true" />
              <span>Timezone: {{ cleanString(b?.timezone) || 'Asia/Karachi' }}</span>
            </div>
          </div>

        </div>
      </section>

      <!-- Location & Map Section -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase">
              Visit Us
            </UBadge>
            <h2 class="text-3xl font-serif font-bold text-slate-900">
              Location & Directions
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Located in {{ boroughLocation }}, {{ cityLocation }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <!-- Address details -->
            <div class="lg:col-span-5 rounded-3xl bg-rose-50/50 p-8 border border-rose-100 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <div>
                  <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">
                    {{ businessTitle }}
                  </h3>
                  <p class="text-sm text-slate-600 leading-relaxed">
                    {{ businessAddress }}
                  </p>
                </div>

                <div class="space-y-3 text-sm">
                  <div class="flex items-center gap-3 text-slate-700">
                    <UIcon name="i-lucide-phone" class="size-5 text-rose-700 shrink-0" aria-hidden="true" />
                    <a :href="phoneUrl" class="font-medium hover:underline">{{ businessPhone }}</a>
                  </div>

                  <div class="flex items-center gap-3 text-slate-700">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-rose-700 shrink-0" aria-hidden="true" />
                    <span>Plus Code: {{ cleanString(b?.plus_code) || 'M2XX+G6 Islamabad' }}</span>
                  </div>

                  <div v-if="enabledAttributes.length > 0" class="flex items-center gap-3 text-slate-700">
                    <UIcon name="i-lucide-accessibility" class="size-5 text-rose-700 shrink-0" aria-hidden="true" />
                    <span>{{ enabledAttributes.join(', ') }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-rose-100">
                <a :href="googleMapsLink"
                   target="_blank"
                   rel="noopener noreferrer"
                   class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md">
                  <UIcon name="i-lucide-navigation" class="size-4 shrink-0" aria-hidden="true" />
                  <span>Open Directions in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 min-h-[350px] rounded-3xl overflow-hidden border border-rose-100 shadow-sm relative bg-slate-100">
              <iframe v-if="mapEmbedUrl"
                      :src="mapEmbedUrl"
                      width="100%"
                      height="100%"
                      style="border:0;"
                      allowfullscreen
                      loading="lazy"
                      referrerpolicy="no-referrer-when-downgrade"
                      title="Google Maps location of Abelia Beauty Salon and Institute by sadia"
                      class="w-full h-full min-h-[350px]"></iframe>
              
              <div v-else class="w-full h-full min-h-[350px] flex flex-col items-center justify-center p-8 text-center bg-rose-50">
                <UIcon name="i-lucide-map-pin-off" class="size-10 text-rose-400 mb-2" aria-hidden="true" />
                <p class="text-sm font-semibold text-slate-800">{{ businessAddress }}</p>
                <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="mt-3 text-xs text-rose-800 underline font-medium">
                  View location on Google Maps
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-rose-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase">
              Client Questions
            </UBadge>
            <h2 class="text-3xl font-serif font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Everything you need to know before visiting {{ businessTitle }}.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(item, idx) in faqList"
                     :key="idx"
                     class="group rounded-2xl bg-white border border-rose-100 p-6 [&_summary::-webkit-details-marker]:hidden shadow-xs">
              <summary class="flex items-center justify-between gap-4 cursor-pointer font-serif font-bold text-slate-900 text-base sm:text-lg">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-rose-700 shrink-0 group-open:rotate-180 transition-transform" aria-hidden="true" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed border-t border-rose-50 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Native Form -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-rose-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Direct Contact Methods -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <UBadge color="rose" variant="subtle" size="md" class="rounded-full px-3.5 py-1 text-xs font-semibold tracking-wider uppercase mb-3">
                  Get In Touch
                </UBadge>
                <h2 class="text-3xl font-serif font-bold text-slate-900">
                  Contact {{ businessTitle }}
                </h2>
                <p class="text-slate-600 text-sm sm:text-base mt-2">
                  Have questions regarding Nikkah glam packages, hair protein treatments, or institute enrollment? Reach out to us directly.
                </p>
              </div>

              <div class="space-y-4">
                <div class="p-5 rounded-2xl bg-rose-50/50 border border-rose-100 flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-white text-rose-700 flex items-center justify-center shrink-0 shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-500 block">Phone Booking</span>
                    <a :href="phoneUrl" class="text-base font-bold text-slate-900 hover:text-(--brand-ink)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="p-5 rounded-2xl bg-rose-50/50 border border-rose-100 flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-white text-rose-700 flex items-center justify-center shrink-0 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-500 block">Location</span>
                    <span class="text-sm font-semibold text-slate-900 block">{{ businessAddress }}</span>
                  </div>
                </div>

                <div class="p-5 rounded-2xl bg-rose-50/50 border border-rose-100 flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-white text-rose-700 flex items-center justify-center shrink-0 shadow-xs">
                    <UIcon name="i-lucide-clock" class="size-5 shrink-0" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-500 block">Working Days</span>
                    <span class="text-sm font-semibold text-slate-900 block">Tue–Sun (11:00 AM – 8:00 PM)</span>
                  </div>
                </div>
              </div>

            </div>

            <!-- Native HTML Contact Form -->
            <div class="lg:col-span-7 rounded-3xl bg-slate-50 p-6 sm:p-10 border border-rose-100 shadow-sm">
              
              <div class="mb-6">
                <h3 class="text-2xl font-serif font-bold text-slate-900">
                  Send an Enquiry
                </h3>
                <p class="text-slate-600 text-xs sm:text-sm mt-1">
                  Fill in your details below. This form prepares your email client with your enquiry details.
                </p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                
                <!-- Spam Honeypot (visually hidden) -->
                <div class="hidden" aria-hidden="true">
                  <label for="honeypot-website">Website</label>
                  <input type="text"
                         id="honeypot-website"
                         name="website"
                         v-model="formState.website"
                         tabindex="-1"
                         autocomplete="off" />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                    Your Name <span class="text-rose-600">*</span>
                  </label>
                  <input type="text"
                         id="contact-name"
                         name="name"
                         v-model="formState.name"
                         autocomplete="name"
                         maxlength="100"
                         required
                         :aria-invalid="!!formErrors.name"
                         :aria-describedby="formErrors.name ? 'name-error' : undefined"
                         class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-700 focus:border-rose-700 transition-all"
                         placeholder="Enter your full name" />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-700 font-medium mt-1">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input type="email"
                           id="contact-email"
                           name="email"
                           v-model="formState.email"
                           autocomplete="email"
                           maxlength="254"
                           required
                           :aria-invalid="!!formErrors.email"
                           :aria-describedby="formErrors.email ? 'email-error' : undefined"
                           class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-700 focus:border-rose-700 transition-all"
                           placeholder="you@example.com" />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-700 font-medium mt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input type="tel"
                           id="contact-phone"
                           name="tel"
                           v-model="formState.phone"
                           autocomplete="tel"
                           maxlength="30"
                           class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-700 focus:border-rose-700 transition-all"
                           placeholder="+92 300 0000000" />
                  </div>
                </div>

                <!-- Message Field -->
                <div>
                  <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                    Your Message / Enquiry <span class="text-rose-600">*</span>
                  </label>
                  <textarea id="contact-message"
                            name="message"
                            v-model="formState.message"
                            rows="4"
                            maxlength="2000"
                            required
                            :aria-invalid="!!formErrors.message"
                            :aria-describedby="formErrors.message ? 'message-error' : undefined"
                            class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-700 focus:border-rose-700 transition-all"
                            placeholder="Tell us about your desired service or bridal date..."></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-700 font-medium mt-1">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Submit Button -->
                <div>
                  <button type="submit"
                          :disabled="formStatus === 'sending'"
                          class="w-full min-h-[44px] inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md disabled:opacity-50 transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-700">
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin shrink-0" aria-hidden="true" />
                    <UIcon v-else name="i-lucide-send" class="size-5 shrink-0" aria-hidden="true" />
                    <span>Open Email Application</span>
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <!-- Feedback Message -->
                <div v-if="formFeedbackMsg"
                     aria-live="polite"
                     class="p-4 rounded-xl text-sm font-medium"
                     :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'">
                  {{ formFeedbackMsg }}
                </div>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          
          <div class="space-y-3 md:col-span-2">
            <h3 class="text-xl font-serif font-bold text-white">
              {{ businessTitle }}
            </h3>
            <p class="text-xs sm:text-sm text-slate-400 max-w-md leading-relaxed">
              Islamabad’s premier beauty salon and training institute located in G-8 Markaz. Specializing in timeless bridal glam, expert hair coloring & treatments, and pampering nail care.
            </p>
            <div class="text-xs text-slate-400">
              <span class="block font-semibold text-slate-300">Address:</span>
              {{ businessAddress }}
            </div>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-xs text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services & Specialities</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Directions</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Contact & Hours</h4>
            <p class="text-xs text-slate-400">
              <strong class="text-white block">Call:</strong>
              <a :href="phoneUrl" class="hover:underline">{{ businessPhone }}</a>
            </p>
            <p class="text-xs text-slate-400">
              <strong class="text-white block">Hours:</strong>
              Tue–Sun: 11 AM – 8 PM (Closed Mon/Wed)
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <p>Located in {{ boroughLocation }}, {{ cityLocation }}, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-rose-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-2xl flex items-center justify-around gap-3">
      <a :href="phoneUrl"
         class="grow min-h-[44px] inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-full text-sm font-bold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm">
        <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
        <span>Call Now</span>
      </a>

      <a :href="googleMapsLink"
         target="_blank"
         rel="noopener noreferrer"
         class="grow min-h-[44px] inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-full text-sm font-bold text-rose-950 bg-rose-100 hover:bg-rose-200 shadow-xs">
        <UIcon name="i-lucide-navigation" class="size-4 shrink-0" aria-hidden="true" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>

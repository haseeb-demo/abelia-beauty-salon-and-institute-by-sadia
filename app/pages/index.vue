<script setup lang="ts">
/**
 * Abelia Beauty Salon and Institute by sadia - Landing Page
 * Created with Nuxt 4, Vue 3, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Data Normalization & Defensive Helpers
const b = computed(() => {
  const data = liveData.value || {}
  return {
    title: cleanString(data.title) || 'Abelia Beauty Salon and Institute',
    category: cleanString(data.category) || 'Beauty salon',
    categories: safeArray(data.categories),
    description: cleanString(data.description),
    address: cleanString(data.address),
    complete_address: data.complete_address || {},
    phone: cleanString(data.phone),
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    reviews: safeArray(data.user_reviews),
    thumbnail: cleanString(data.thumbnail),
    images: safeArray(data.images),
    openHours: data.open_hours || {},
    timezone: cleanString(data.timezone) || 'Asia/Karachi',
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude) || safeNumber(data.longtitude),
    about: safeArray(data.about),
    link: cleanString(data.link)
  }
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return (cleaned.toLowerCase() === 'n/a' || !cleaned) ? '' : cleaned
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// 3. SEO & Metadata
const pageTitle = computed(() => {
  const city = b.value.complete_address?.city
  return city ? `${b.value.title} | ${b.value.category} in ${city}` : `${b.value.title} | ${b.value.category}`
})

const pageDescription = computed(() => {
  if (b.value.description) return b.value.description
  const city = b.value.complete_address?.city || 'Islamabad'
  return `Experience premium beauty treatments at ${b.value.title} in ${city}. Expert hair, makeup, and skin services with a focus on professional care and customer satisfaction.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  ogImage: b.value.thumbnail || ''
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// 4. Structured Data (Schema.org)
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address?.street || b.value.address,
      addressLocality: b.value.complete_address?.city,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country || 'PK'
    },
    geo: b.value.latitude && b.value.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    url: b.value.link,
    aggregateRating: b.value.rating && b.value.reviewCount ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// 5. Reactive State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = days[new Date().getDay()]
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// 6. Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    formMessage.value = 'Thank you for your message.'
    return
  }

  // Simple Validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  // Prepare Mailto
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = 'abeliabeautysalon@example.com' // Fallback or derived if emails existed
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened. If it did not, please contact us directly.'
  } catch (err) {
    formStatus.value = 'error'
    formMessage.value = 'Could not open email application. Please copy our email address and contact us directly.'
  }
}

// 7. Dynamic Data Derived
const services = [
  { title: 'Hair Treatments', icon: 'i-lucide-scissors', desc: 'Expert coloring, highlights, and restorative hair treatments.' },
  { title: 'Makeup Artistry', icon: 'i-lucide-sparkles', desc: 'Professional bridal, Nikkah, and event makeup looks.' },
  { title: 'Nail Care', icon: 'i-lucide-hand', desc: 'Relaxing manicure and pedicure services with expert care.' },
  { title: 'Styling', icon: 'i-lucide-wind', desc: 'Signature blow-dries, haircuts, and elegant hair styling.' }
]

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  
  // Collect images from reviews
  b.value.reviews.forEach(r => {
    if (r.Images && Array.isArray(r.Images)) {
      r.Images.forEach(img => {
        if (typeof img === 'string') imgs.push(img)
      })
    }
  })
  
  return [...new Set(imgs)].slice(0, 9)
})

const faqItems = computed(() => [
  { label: 'What are your opening hours?', content: 'We are open Tuesday to Sunday, 11 AM – 8 PM. We are closed on Mondays and Wednesdays.' },
  { label: 'Do you offer bridal makeup?', content: 'Yes, we specialize in bridal and Nikkah looks, offering sophisticated and elegant glam for your special day.' },
  { label: 'Where is the salon located?', content: `We are located in ${b.value.address}. Look for us near G-8 Markaz, Islamabad.` },
  { label: 'Do I need to book an appointment?', content: 'While we welcome walk-ins, we recommend booking in advance for hair treatments and bridal makeup to ensure availability.' }
])

// Directions URL
const directionsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const mapIframeUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://maps.google.com/maps?q=${b.value.latitude},${b.value.longitude}&z=15&output=embed`
  }
  return ''
})

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-rose-100 selection:text-rose-900" 
       style="--brand: #be185d; --brand-dark: #9d174d; --brand-soft: #fdf2f8; --brand-ink: #831843;">
    
    <!-- Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:outline-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">Abelia</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="rose" variant="solid" size="sm" class="rounded-full px-5">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <div class="md:hidden">
          <UButton 
            variant="ghost" 
            color="gray" 
            :icon="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
            @click="toggleMenu"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle menu"
          />
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-6 flex flex-col gap-4 shadow-xl">
          <a href="#about" @click="closeMenu" class="text-lg font-medium px-2 py-1">About</a>
          <a href="#services" @click="closeMenu" class="text-lg font-medium px-2 py-1">Services</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-medium px-2 py-1">Reviews</a>
          <a href="#contact" @click="closeMenu" class="text-lg font-medium px-2 py-1">Contact</a>
          <div class="pt-2">
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" block color="rose" size="lg" class="rounded-xl">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative pt-12 pb-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span class="w-1.5 h-1.5 rounded-full bg-(--brand)"></span>
                {{ b.category }}
              </div>
              
              <h1 class="text-5xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                {{ b.title }}
              </h1>
              
              <p class="text-xl text-slate-600 max-w-xl text-pretty leading-relaxed">
                Step into a world of elegance and professional care. We provide "princess treatment" with expert hair styling, sophisticated makeup, and restorative beauty services in the heart of Islamabad.
              </p>

              <div class="flex flex-wrap gap-4 pt-4">
                <UButton size="xl" color="rose" class="rounded-full px-8 shadow-lg shadow-rose-200" href="#contact">
                  Book Appointment
                </UButton>
                <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" variant="outline" color="gray" class="rounded-full px-8">
                  Call {{ b.phone }}
                </UButton>
              </div>

              <div v-if="b.rating" class="flex items-center gap-4 text-sm font-medium text-slate-500">
                <div class="flex gap-0.5 text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.round(b.rating) ? 'fill-current' : 'opacity-30'" />
                </div>
                <span>{{ b.rating }} Rating from {{ b.reviewCount }} Reviewers</span>
              </div>
            </div>

            <div class="relative lg:h-[600px] flex items-center justify-center">
              <div class="absolute inset-0 bg-(--brand-soft) rounded-3xl -rotate-2 transform scale-95 opacity-50"></div>
              <div class="relative w-full h-full min-h-[400px] bg-slate-100 rounded-3xl overflow-hidden shadow-2xl border-4 border-white">
                <img 
                  v-if="b.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-(--brand-soft) to-white">
                  <UIcon name="i-lucide-sparkles" class="size-20 text-(--brand-soft)" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">{{ b.rating || '4.4' }}</div>
              <div class="text-sm text-slate-500">Customer Rating</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">{{ b.reviewCount || '190' }}+</div>
              <div class="text-sm text-slate-500">Happy Clients</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">Expert</div>
              <div class="text-sm text-slate-500">Styling Staff</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">Islamabad</div>
              <div class="text-sm text-slate-500">Prime Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="order-2 md:order-1 relative px-4">
              <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-inner">
                <img 
                  v-if="galleryImages[1]" 
                  :src="galleryImages[1]" 
                  alt="Salon interior" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-50">
                  <UIcon name="i-lucide-image" class="size-12 text-slate-200" />
                </div>
              </div>
              <div class="absolute -bottom-6 -right-2 w-1/2 aspect-video bg-white p-2 rounded-xl shadow-lg border border-slate-100">
                <div class="w-full h-full bg-(--brand-soft) rounded-lg flex items-center justify-center">
                  <span class="text-xs font-bold text-(--brand-ink)">ESTABLISHED CARE</span>
                </div>
              </div>
            </div>
            
            <div class="order-1 md:order-2 space-y-6">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Dedicated to Your Natural Beauty</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Led by expert Sadia, Abelia Beauty Salon and Institute is more than just a salon; it's a sanctuary for those who value quality and professionalism. Our well-trained staff is committed to providing a "princess treatment" to every client who walks through our doors.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-slate-700 font-medium">Expert Hair Treatments</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-slate-700 font-medium">Elegant Nikkah Glam</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-slate-700 font-medium">Manicure & Pedicure</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-green-50 text-green-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-slate-700 font-medium">Economical Packages</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-(--brand-soft)/30 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-4xl font-bold tracking-tight text-slate-900">Our Professional Services</h2>
            <p class="text-lg text-slate-600">From signature haircuts to elaborate bridal transformations, we offer a comprehensive range of beauty treatments.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <div class="inline-block p-1 rounded-full bg-slate-100 mb-4">
              <div class="flex items-center gap-2 px-4 py-2">
                <UIcon name="i-lucide-info" class="text-slate-400" />
                <span class="text-sm font-medium text-slate-600">Ask about our seasonal beauty deals in-store</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex justify-between items-end mb-12">
            <div class="space-y-2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Salon Gallery</h2>
              <p class="text-slate-500">A glimpse into our salon and recent transformations.</p>
            </div>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square rounded-2xl overflow-hidden bg-slate-100">
              <img 
                :src="img" 
                :alt="`Gallery image ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e) => (e.target as HTMLImageElement).parentElement?.remove()"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <UIcon name="i-lucide-zoom-in" class="text-white size-8" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-(--brand)/10 blur-3xl rounded-full translate-x-1/2"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-4xl font-bold tracking-tight">Voices of Satisfaction</h2>
              <p class="text-slate-400 text-lg">See why hundreds of clients trust Abelia for their beauty needs.</p>
            </div>
            <div class="bg-white/5 backdrop-blur-md p-6 rounded-2xl border border-white/10 flex items-center gap-6">
              <div class="text-4xl font-bold text-(--brand)">{{ b.rating || '4.4' }}</div>
              <div>
                <div class="flex gap-0.5 text-amber-400 mb-1">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="fill-current" />
                </div>
                <div class="text-sm text-slate-400">Average based on {{ b.reviewCount }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white/5 backdrop-blur-md p-8 rounded-3xl border border-white/10 flex flex-col justify-between">
              <div class="space-y-6">
                <div class="flex gap-0.5 text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= review.Rating ? 'fill-current' : 'opacity-20'" />
                </div>
                <p class="text-slate-300 leading-relaxed line-clamp-6 text-pretty italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
              <div class="mt-8 flex items-center gap-4 pt-6 border-t border-white/5">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="bg-slate-700" />
                <div>
                  <div class="font-bold text-sm">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div class="space-y-8">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Opening Hours</h2>
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                <ul class="space-y-4">
                  <li v-for="(hours, day) in b.openHours" :key="day" 
                      class="flex justify-between items-center py-1 border-b border-slate-200 last:border-0"
                      :class="{ 'text-(--brand-ink) font-bold': mounted && todayDay === day }">
                    <div class="flex items-center gap-3">
                      <span class="w-24">{{ day }}</span>
                      <UBadge v-if="mounted && todayDay === day" color="rose" variant="soft" size="xs">Today</UBadge>
                    </div>
                    <span v-if="Array.isArray(hours) && hours[0]" class="font-medium">{{ hours[0] }}</span>
                    <span v-else class="text-slate-400">Closed</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Map / Location Info -->
            <div class="space-y-8">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Visit Our Salon</h2>
              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 shrink-0 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Address</div>
                    <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                  </div>
                </div>

                <div class="aspect-video w-full bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-200">
                  <iframe 
                    v-if="mapIframeUrl" 
                    :src="mapIframeUrl" 
                    class="w-full h-full border-0" 
                    loading="lazy" 
                    referrerpolicy="no-referrer-when-downgrade"
                  ></iframe>
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-slate-50 gap-4">
                    <UIcon name="i-lucide-map" class="size-12 text-slate-300" />
                    <p class="text-slate-500 text-sm">Map view available at the address below</p>
                    <UButton :to="directionsUrl" target="_blank" color="rose" variant="link" icon="i-lucide-external-link">
                      Open Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section v-if="faqItems.length >= 3" class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="faqItems" variant="ghost" size="lg" color="rose" class="bg-white rounded-2xl shadow-sm border border-slate-100 p-4" />
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[3rem] shadow-2xl border border-slate-100 overflow-hidden">
            <div class="grid md:grid-cols-5">
              <div class="md:col-span-2 bg-(--brand) p-12 text-white flex flex-col justify-between space-y-12">
                <div class="space-y-6">
                  <h2 class="text-4xl font-bold">Get in Touch</h2>
                  <p class="text-rose-100 text-lg">Have a question or want to book a specialized service? Our team is ready to assist you.</p>
                </div>

                <div class="space-y-6">
                  <div v-if="b.phone" class="flex items-center gap-4">
                    <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center"><UIcon name="i-lucide-phone" class="size-6" /></div>
                    <div>
                      <div class="text-xs text-rose-200 uppercase font-bold tracking-widest">Call Us</div>
                      <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center"><UIcon name="i-lucide-calendar" class="size-6" /></div>
                    <div>
                      <div class="text-xs text-rose-200 uppercase font-bold tracking-widest">Hours</div>
                      <div class="text-xl font-bold">11 AM – 8 PM (Tue-Sun)</div>
                    </div>
                  </div>
                </div>

                <div class="pt-8 border-t border-white/10">
                  <p class="text-xs text-rose-200">G-8 Markaz, Islamabad, Pakistan</p>
                </div>
              </div>

              <div class="md:col-span-3 p-12 bg-white">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Your Name <span class="text-rose-500">*</span></label>
                      <input 
                        id="name" v-model="form.name" type="text" required maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                        placeholder="e.g. Maria Khan"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        id="email" v-model="form.email" type="email" required maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                        placeholder="maria@example.com"
                      />
                    </div>
                  </div>
                  
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" v-model="form.phone" type="tel" maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help? <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="message" v-model="form.message" required rows="4" maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all resize-none"
                      placeholder="Tell us about the services you're interested in..."
                    ></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-4">
                    <UButton 
                      type="submit" 
                      block 
                      size="xl" 
                      color="rose" 
                      class="rounded-xl shadow-lg" 
                      :loading="formStatus === 'sending'"
                    >
                      Open Email Application
                    </UButton>
                    <p class="text-xs text-slate-400 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formMessage" 
                       :class="formStatus === 'success' ? 'bg-green-50 text-green-700' : 'bg-rose-50 text-rose-700'"
                       class="p-4 rounded-xl text-sm font-medium animate-pulse"
                       aria-live="polite">
                    {{ formMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-20 pb-28 md:pb-12 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2 space-y-6">
            <div class="text-2xl font-bold text-(--brand-ink)">Abelia Beauty Salon</div>
            <p class="text-slate-500 max-w-sm">Premium beauty institute and salon offering expert hair, makeup, and styling treatments in Islamabad. Experience the "princess treatment" with Sadia and her professional team.</p>
          </div>
          
          <div class="space-y-6">
            <h4 class="font-bold text-slate-900 uppercase tracking-widest text-xs">Navigation</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Services</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-6">
            <h4 class="font-bold text-slate-900 uppercase tracking-widest text-xs">Direct Contact</h4>
            <div class="space-y-4 text-sm text-slate-500">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="`tel:${b.phone}`" class="hover:text-(--brand-ink)">{{ b.phone }}</a>
              </div>
              <div class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-0.5" />
                <span>{{ b.address }}</span>
              </div>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-400">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-4">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener" class="hover:text-slate-600">View on Google Maps</a>
            <span v-if="b.thumbnail">Images provided by salon and reviewers</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/90 backdrop-blur-md border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-4 shadow-[0_-8px_30px_rgb(0,0,0,0.08)]">
      <UButton v-if="b.phone" :to="`tel:${b.phone}`" block color="rose" size="lg" class="rounded-xl flex-1">
        Call Now
      </UButton>
      <UButton :to="directionsUrl" target="_blank" block variant="outline" color="gray" size="lg" class="rounded-xl flex-1">
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #be185d;
  --brand-dark: #9d174d;
  --brand-soft: #fdf2f8;
  --brand-ink: #831843;
}
</style>

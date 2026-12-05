<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

/**
 * TECHNICAL CONFIGURATION & SEO
 */
definePageMeta({
  colorMode: 'light'
})

// Single data source as requested
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalized business data source
const b = computed(() => live.value || null)

// Helper: Defensive string cleaning
function cleanStr(val: any): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

// Helper: Safe number parsing
function safeNum(val: any): number | null {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Helper: Validating and deduplicating images
const businessImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    b.value.images.forEach((img: any) => { if (typeof img === 'string') imgs.add(img) })
  }
  // Include customer photos if we need to reach minimums
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach((rev: any) => {
      if (Array.isArray(rev.Images)) {
        rev.Images.forEach((img: any) => { if (typeof img === 'string') imgs.add(img) })
      }
    })
  }
  return Array.from(imgs)
})

const title = computed(() => cleanStr(b.value?.title) || 'Abelia Beauty Salon and Institute')
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Islamabad')
const category = computed(() => cleanStr(b.value?.category) || 'Beauty Salon')

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional beauty services at ${title.value}. Expert bridal makeup, hair treatments, and salon services in G-8 Markaz, Islamabad. Highly rated princess treatment.`,
  ogTitle: title.value,
  ogDescription: `Visit ${title.value} for expert hair styling, bridal glam, and protein treatments in Islamabad. Rated ${b.value?.review_rating || '4.4'}/5.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

/**
 * STRUCTURED DATA
 */
const faqs = computed(() => [
  {
    q: `Where is ${title.value} located?`,
    a: b.value?.address ? `We are located at ${b.value.address}.` : `We are located in G-8 Markaz, Islamabad.`
  },
  {
    q: "What services do you offer?",
    a: "We specialize in bridal and Nikkah makeup, expert hair treatments (highlights, lowlights, protein treatments), haircuts, blow-drys, and professional manicure/pedicure services."
  },
  {
    q: "How can I book an appointment?",
    a: b.value?.phone ? `You can book an appointment by calling us directly at ${b.value.phone}.` : "Please call our salon to schedule your visit."
  },
  {
    q: "What are your opening hours?",
    a: "We are open Tuesday and Thursday through Sunday from 11:00 AM to 8:00 PM. We are closed on Mondays and Wednesdays."
  }
])

useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '44000',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: safeNum(b.value?.latitude),
      longitude: safeNum(b.value?.longitude || b.value?.longtitude)
    },
    telephone: b.value?.phone || '',
    image: b.value?.thumbnail || '',
    rating: {
      ratingValue: b.value?.review_rating || 4.4,
      reviewCount: b.value?.review_count || 196
    }
  }),
  {
    '@type': 'FAQPage',
    mainEntity: faqs.value.map(f => ({
      '@type': 'Question',
      name: f.q,
      acceptedAnswer: { '@type': 'Answer', text: f.a }
    }))
  }
])

/**
 * STATE & LOGIC
 */
const mobileMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const handleForm = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${b.value?.phone ? 'info@example.com' : 'abeliabeautysalon@example.com'}?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Maps link
const mapUrl = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longitude || b.value?.longtitude)
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  return b.value?.link || '#'
})

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Location', href: '#location' },
]

/**
 * SERVICES DATA
 */
const services = [
  { id: 1, name: 'Bridal & Nikkah Glam', icon: 'i-lucide-sparkles', desc: 'Elegant, timeless, and natural glam looks for your most special day.' },
  { id: 2, name: 'Hair Expertise', icon: 'i-lucide-scissors', desc: 'Expert hair treatments, protein therapy, lowlights, and highlights by Sadia.' },
  { id: 3, name: 'Manicure & Pedicure', icon: 'i-lucide-flower-2', desc: 'Quick and professional nail care for a polished and clean look.' },
  { id: 4, name: 'Styling & Cut', icon: 'i-lucide-wand-2', desc: 'Professional haircuts and blow-drys that leave your hair smooth and healthy.' },
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-rose-100 selection:text-rose-900"
       style="--brand: #be185d; --brand-dark: #9d174d; --brand-soft: #fdf2f8; --brand-ink: #831843;">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-linear-to-br from-(--brand) to-(--brand-dark) rounded-lg flex items-center justify-center text-white font-serif italic text-xl shadow-md">
            A
          </div>
          <span class="font-serif font-bold text-lg tracking-tight hidden sm:block">Abelia Beauty</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="b?.phone" :to="'tel:' + b.phone" color="pink" variant="solid" size="md" class="font-bold bg-(--brand) hover:bg-(--brand-dark) text-white border-0">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="mobileMenuOpen = !mobileMenuOpen" 
                class="md:hidden p-2 text-slate-600 outline-hidden hover:bg-slate-50 rounded-lg transition-colors"
                aria-label="Toggle menu"
                :aria-expanded="mobileMenuOpen">
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" 
           class="md:hidden fixed inset-0 top-18 bg-white z-50 p-6 flex flex-col gap-6 animate-in slide-in-from-right duration-200">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="mobileMenuOpen = false"
           class="text-xl font-medium text-slate-900 py-2 border-b border-slate-50 flex items-center justify-between">
          {{ link.label }}
          <UIcon name="i-lucide-chevron-right" class="size-5 text-slate-400" />
        </a>
        <div class="mt-auto pb-10 flex flex-col gap-4">
          <UButton v-if="b?.phone" :to="'tel:' + b.phone" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
            Call Salon
          </UButton>
          <p class="text-center text-sm text-slate-500">{{ b?.address || 'G-8 Markaz, Islamabad' }}</p>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-12 pb-20 md:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 animate-in fade-in slide-in-from-left duration-700">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-rose-50 border border-rose-100 rounded-full text-rose-700 text-sm font-semibold">
              <UIcon name="i-lucide-star" class="size-4 fill-rose-600" />
              <span>Rated {{ b?.review_rating || '4.4' }}/5 by our clients</span>
            </div>
            
            <h1 class="text-4xl md:text-5xl lg:text-7xl font-serif font-black tracking-tight text-balance leading-[1.1]">
              {{ title }}
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 max-w-xl text-pretty">
              Premium bridal makeup and professional hair artistry by Sadia. Experience the legendary "princess treatment" in the heart of Islamabad.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="b?.phone" :to="'tel:' + b.phone" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 px-8 rounded-xl shadow-lg shadow-pink-200/50">
                Book Appointment
              </UButton>
              <UButton :to="mapUrl" variant="outline" size="xl" class="h-14 px-8 rounded-xl border-slate-200 text-slate-700 hover:bg-slate-50">
                Get Directions
              </UButton>
            </div>

            <div class="flex items-center gap-6 pt-4 grayscale opacity-70">
              <div v-for="i in 3" :key="i" class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900">{{ i === 1 ? '190+' : i === 2 ? '5★' : '6d' }}</span>
                <span class="text-xs uppercase tracking-widest text-slate-500">{{ i === 1 ? 'Reviews' : i === 2 ? 'Rating' : 'Weekly' }}</span>
              </div>
            </div>
          </div>

          <div class="relative animate-in fade-in zoom-in duration-700 delay-200">
            <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl relative">
              <img v-if="b?.thumbnail" 
                   :src="b.thumbnail" 
                   :alt="title" 
                   class="size-full object-cover" 
                   fetchpriority="high"
                   loading="eager"
                   decoding="async"
                   referrerpolicy="no-referrer"
                   @error="(e) => (e.target as HTMLImageElement).style.display = 'none'">
              <div v-else class="size-full bg-linear-to-tr from-rose-50 to-orange-50 flex items-center justify-center">
                <UIcon name="i-lucide-flower" class="size-32 text-rose-200 animate-pulse" />
              </div>
              <!-- Floating Badge -->
              <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-2xl shadow-xl border border-white/50 flex items-center gap-4">
                <div class="size-12 rounded-full bg-rose-500 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-award" class="size-6 text-white" />
                </div>
                <div>
                  <p class="font-bold text-slate-900 leading-tight">Expert Artistry</p>
                  <p class="text-sm text-slate-600">Specialized in Nikkah & Bridal looks</p>
                </div>
              </div>
            </div>
            <!-- Background Decorative Element -->
            <div class="absolute -z-10 -top-10 -right-10 size-64 bg-rose-100/50 rounded-full blur-3xl"></div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-slate-50 py-10 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 flex flex-wrap justify-center gap-10 md:gap-20">
          <div class="flex flex-col items-center text-center">
            <UBadge color="pink" variant="subtle" class="mb-2">Quality</UBadge>
            <p class="font-serif font-bold text-xl">{{ b?.review_rating || '4.4' }} Rating</p>
            <p class="text-sm text-slate-500">From 190+ Reviews</p>
          </div>
          <div class="flex flex-col items-center text-center">
            <UBadge color="orange" variant="subtle" class="mb-2">Value</UBadge>
            <p class="font-serif font-bold text-xl">Economical</p>
            <p class="text-sm text-slate-500">Premium service, fair rates</p>
          </div>
          <div class="flex flex-col items-center text-center">
            <UBadge color="blue" variant="subtle" class="mb-2">Facility</UBadge>
            <p class="font-serif font-bold text-xl">G-8 Markaz</p>
            <p class="text-sm text-slate-500">Prime location in Islamabad</p>
          </div>
          <div v-if="b?.about?.[0]?.options?.[0]?.enabled" class="flex flex-col items-center text-center">
            <UBadge color="green" variant="subtle" class="mb-2">Access</UBadge>
            <p class="font-serif font-bold text-xl">Accessible</p>
            <p class="text-sm text-slate-500">Wheelchair parking available</p>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 md:py-32 overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16 items-center">
          <div class="order-2 md:order-1 relative">
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-square rounded-2xl bg-rose-50 flex items-center justify-center p-8">
                  <UIcon name="i-lucide-heart" class="size-full text-rose-200" />
                </div>
                <div class="aspect-[3/4] rounded-2xl bg-slate-900 overflow-hidden shadow-xl">
                  <img v-if="businessImages[1]" :src="businessImages[1]" alt="Client Work" class="size-full object-cover opacity-90" loading="lazy" referrerpolicy="no-referrer">
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="aspect-[3/4] rounded-2xl bg-slate-100 overflow-hidden shadow-lg border border-white">
                   <img v-if="businessImages[0]" :src="businessImages[0]" alt="Salon Interior" class="size-full object-cover" loading="lazy" referrerpolicy="no-referrer">
                </div>
                <div class="aspect-square rounded-2xl bg-orange-50 flex items-center justify-center p-12">
                   <UIcon name="i-lucide-sparkle" class="size-full text-orange-200" />
                </div>
              </div>
            </div>
            <div class="absolute -bottom-8 -left-8 size-48 bg-linear-to-br from-pink-100 to-rose-200 rounded-full -z-10 blur-2xl opacity-50"></div>
          </div>
          
          <div class="order-1 md:order-2 space-y-8">
            <div class="space-y-4">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase">The Salon Experience</h2>
              <h3 class="text-4xl md:text-5xl font-serif font-bold text-pretty">Professional Artistry by Sadia</h3>
            </div>
            
            <p class="text-lg text-slate-600 leading-relaxed">
              At Abelia Beauty Salon, our philosophy centers on enhancing your natural beauty with professional precision. Led by Sadia, an expert in all hair treatments and bridal glams, our team is dedicated to providing a welcoming, quick, and high-quality experience.
            </p>

            <div class="grid sm:grid-cols-2 gap-x-8 gap-y-4">
              <div v-for="trait in ['Expert MUA & Hair Stylists', 'Economical Package Rates', 'Cooperative & Friendly Staff', 'Premium Hair Care Products']" :key="trait" class="flex items-center gap-3">
                <div class="size-6 bg-green-50 rounded-full flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                </div>
                <span class="text-slate-700 font-medium">{{ trait }}</span>
              </div>
            </div>

            <div class="bg-(--brand-soft) p-8 rounded-3xl border border-pink-100">
              <p class="font-serif italic text-lg text-(--brand-ink) mb-4">"The owner Sadia and staff welcome you with a smile and give you a princess treatment during your services."</p>
              <div class="flex items-center gap-3">
                <div class="size-10 rounded-full bg-pink-200 flex items-center justify-center font-bold text-pink-700">ST</div>
                <div>
                  <p class="text-sm font-bold text-slate-900">samz Turk</p>
                  <p class="text-xs text-slate-500">Regular Client</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-3xl mb-20">
            <h2 class="text-rose-400 font-bold tracking-widest uppercase mb-4">Our Services</h2>
            <h3 class="text-4xl md:text-6xl font-serif font-bold text-balance leading-tight">Expert care for your skin, hair & nails</h3>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.id" 
                 class="group bg-slate-800/50 p-8 rounded-3xl border border-slate-700 hover:border-rose-500/50 hover:bg-slate-800 transition-all duration-300">
              <div class="size-14 bg-rose-500/10 rounded-2xl flex items-center justify-center mb-8 group-hover:bg-rose-500 group-hover:text-white transition-colors duration-300">
                <UIcon :name="service.icon" class="size-7 text-rose-400 group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.name }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 pt-16 border-t border-slate-800 flex flex-col md:flex-row items-center justify-between gap-8">
            <div>
              <p class="text-2xl font-serif">Ready for your transformation?</p>
              <p class="text-slate-400">Available services from Tuesday to Sunday.</p>
            </div>
            <UButton v-if="b?.phone" :to="'tel:' + b.phone" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-16 px-10 rounded-full">
              Book Today: {{ b.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-24 md:py-32 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase">Testimonials</h2>
              <h3 class="text-4xl md:text-5xl font-serif font-bold">What our clients say</h3>
            </div>
            <div class="flex items-center gap-4 p-4 bg-slate-50 rounded-2xl border border-slate-100">
              <div class="text-3xl font-bold text-slate-900">{{ b?.review_rating || '4.4' }}</div>
              <div class="flex flex-col">
                <div class="flex text-orange-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= (b?.review_rating || 5) ? 'fill-current' : 'text-slate-200']" />
                </div>
                <span class="text-sm text-slate-500 font-medium">196 Verified Reviews</span>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in (b?.user_reviews || []).slice(0, 6)" :key="review.review_id"
                 class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow relative">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-slate-100 text-slate-600 font-bold" />
                <div>
                  <p class="font-bold text-slate-900 leading-none">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 mt-1">{{ review.When }}</p>
                </div>
                <div class="ml-auto flex text-orange-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-3', i <= review.Rating ? 'fill-current' : 'text-slate-200']" />
                </div>
              </div>
              <blockquote class="text-slate-600 leading-relaxed text-sm line-clamp-6 italic">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS -->
      <section id="hours" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16 items-center">
          <div class="space-y-8">
            <div class="space-y-4">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase">Availability</h2>
              <h3 class="text-4xl font-serif font-bold">Salon Hours</h3>
              <p class="text-slate-600">Please note we are closed on Mondays and Wednesdays. Appointments are recommended for bridal and hair treatments.</p>
            </div>
            
            <div class="bg-white rounded-3xl p-8 shadow-sm border border-slate-100">
              <div v-for="(times, day) in b?.open_hours" :key="day" 
                   class="flex items-center justify-between py-4 border-b last:border-0 border-slate-50"
                   :class="{'bg-rose-50/50 -mx-4 px-4 rounded-lg': day === today}">
                <span class="font-bold" :class="day === today ? 'text-(--brand-ink)' : 'text-slate-900'">{{ day }}</span>
                <span v-if="Array.isArray(times) && times[0]" class="text-slate-600 font-medium">
                  {{ times[0] === 'Closed' ? 'Closed' : times[0] }}
                </span>
                <span v-else class="text-slate-400">Not listed</span>
              </div>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-video md:aspect-square rounded-3xl bg-slate-200 overflow-hidden shadow-2xl relative group">
              <img v-if="businessImages[0]" :src="businessImages[0]" alt="Interior View" class="size-full object-cover group-hover:scale-105 transition-transform duration-700" loading="lazy" referrerpolicy="no-referrer">
              <div class="absolute inset-0 bg-linear-to-t from-black/60 to-transparent flex items-end p-10">
                <div class="text-white">
                  <p class="text-2xl font-serif font-bold">Safe & Clean Environment</p>
                  <p class="text-white/80">Following all sterilization protocols for your safety.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-serif font-bold mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600">Find quick answers to common enquiries</p>
          </div>
          <div class="space-y-4">
            <details v-for="(faq, i) in faqs" :key="i" class="group border border-slate-100 rounded-2xl overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 hover:bg-slate-50 list-none transition-colors">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed bg-white">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- LOCATION & CONTACT -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-12">
            <!-- Contact Details & Form -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-4xl font-serif font-bold">Contact Us</h2>
                <div class="grid gap-6">
                  <div v-if="b?.address" class="flex gap-4 p-6 bg-white rounded-2xl shadow-xs border border-slate-100">
                    <div class="size-12 bg-rose-50 rounded-full flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Our Address</p>
                      <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                    </div>
                  </div>
                  <div v-if="b?.phone" class="flex gap-4 p-6 bg-white rounded-2xl shadow-xs border border-slate-100">
                    <div class="size-12 bg-orange-50 rounded-full flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6 text-orange-600" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Call for Booking</p>
                      <p class="text-slate-600">{{ b.phone }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div id="contact" class="bg-white p-8 rounded-3xl shadow-md border border-slate-100 scroll-mt-24">
                <h3 class="text-2xl font-serif font-bold mb-2">Send an Enquiry</h3>
                <p class="text-slate-500 mb-8">Tell us about your requirements or event date.</p>
                
                <form @submit.prevent="handleForm" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" autocomplete="off" tabindex="-1">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label class="text-sm font-bold text-slate-700" for="form-name">Name *</label>
                      <input id="form-name" v-model="form.name" type="text" required maxlength="100" placeholder="Your name" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-hidden transition-all">
                    </div>
                    <div class="space-y-2">
                      <label class="text-sm font-bold text-slate-700" for="form-email">Email *</label>
                      <input id="form-email" v-model="form.email" type="email" required maxlength="254" placeholder="email@example.com" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-hidden transition-all">
                    </div>
                  </div>
                  
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700" for="form-message">Message *</label>
                    <textarea id="form-message" v-model="form.message" required rows="4" maxlength="2000" placeholder="How can we help you?" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-hidden transition-all"></textarea>
                  </div>

                  <div class="pt-2">
                    <UButton type="submit" block size="xl" :loading="formStatus === 'sending'" :disabled="formStatus === 'success'" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl">
                      {{ formStatus === 'success' ? 'Request Sent' : 'Prepare Message' }}
                    </UButton>
                    <p class="text-center text-xs text-slate-400 mt-4">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-center text-sm font-medium animate-in fade-in zoom-in" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at abeliabeautysalon@example.com.
                  </div>
                </form>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="h-[600px] lg:h-auto min-h-[400px] rounded-3xl overflow-hidden shadow-lg border-4 border-white">
              <iframe v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                      width="100%" 
                      height="100%" 
                      frameborder="0" 
                      style="border:0"
                      loading="lazy" 
                      allowfullscreen 
                      referrerpolicy="no-referrer-when-downgrade"
                      :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_VALID_CLIENT_API_KEY&q=${b.latitude},${b.longitude || b.longtitude}`">
              </iframe>
              <div v-else class="size-full bg-slate-200 flex flex-col items-center justify-center p-10 text-center">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                <p class="font-bold text-slate-600">Location Map</p>
                <p class="text-sm text-slate-400">{{ b?.address || 'G-8 Markaz, Islamabad' }}</p>
                <UButton :to="mapUrl" class="mt-6">Open in Google Maps</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-white pt-20 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 grid sm:grid-cols-2 lg:grid-cols-4 gap-12 pb-20 border-b border-slate-800">
        <div class="space-y-6">
          <div class="flex items-center gap-2">
            <div class="size-8 bg-rose-600 rounded-lg flex items-center justify-center text-white font-serif italic font-bold">A</div>
            <span class="font-serif font-bold text-lg">Abelia Beauty</span>
          </div>
          <p class="text-slate-400 leading-relaxed text-sm">
            Islamabad's premier destination for professional bridal makeup, hair styling, and expert salon treatments since our inception.
          </p>
        </div>

        <div>
          <h4 class="font-bold mb-6">Quick Links</h4>
          <ul class="space-y-4 text-slate-400 text-sm">
            <li v-for="link in navLinks" :key="link.href"><a :href="link.href" class="hover:text-rose-400 transition-colors">{{ link.label }}</a></li>
            <li><a href="#contact" class="hover:text-rose-400 transition-colors">Contact</a></li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold mb-6">Visit Us</h4>
          <p class="text-slate-400 text-sm leading-relaxed">
            {{ b?.complete_address?.street || 'Lavish resturent, G-8 Markaz' }}<br>
            {{ b?.complete_address?.city || 'Islamabad' }}, {{ b?.complete_address?.postal_code || '44000' }}<br>
            {{ b?.complete_address?.country === 'PK' ? 'Pakistan' : '' }}
          </p>
        </div>

        <div>
          <h4 class="font-bold mb-6">Connect</h4>
          <p class="text-slate-400 text-sm mb-4">Questions? Call us directly:</p>
          <p v-if="b?.phone" class="text-2xl font-serif font-bold text-rose-400">{{ b.phone }}</p>
          <div class="mt-8 flex gap-4">
             <a :href="mapUrl" target="_blank" rel="noopener noreferrer" class="size-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-rose-600 transition-colors" aria-label="Google Maps">
               <UIcon name="i-lucide-map" class="size-5" />
             </a>
          </div>
        </div>
      </div>
      
      <div class="max-w-7xl mx-auto px-4 py-8 flex flex-col md:flex-row items-center justify-between gap-4 text-slate-500 text-xs tracking-wider uppercase">
        <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
        <div class="flex gap-8">
           <span>Professional Salon & Institute</span>
           <span>G-8 Markaz, Islamabad</span>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-3 shadow-[0_-8px_30px_rgb(0,0,0,0.08)] pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-3 max-w-sm mx-auto">
        <UButton :to="mapUrl" block size="xl" variant="outline" class="flex-1 rounded-xl h-14 font-bold text-slate-700">
          <UIcon name="i-lucide-map-pin" class="mr-2" />
          Map
        </UButton>
        <UButton :to="'tel:' + b.phone" block size="xl" class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl h-14 font-bold">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: #be185d;
  --brand-dark: #9d174d;
  --brand-soft: #fdf2f8;
  --brand-ink: #831843;
}

body {
  font-family: 'Inter', system-ui, sans-serif;
}

h1, h2, h3, h4, .font-serif {
  font-family: 'Playfair Display', serif;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-in-from-left {
  from { transform: translateX(-20px); }
  to { transform: translateX(0); }
}

@keyframes slide-in-from-right {
  from { transform: translateX(20px); }
  to { transform: translateX(0); }
}

@keyframes zoom-in {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

.animate-in {
  animation-duration: 0.5s;
  animation-fill-mode: both;
}

.fade-in { animation-name: fade-in; }
.slide-in-from-left { animation-name: slide-in-from-left; }
.slide-in-from-right { animation-name: slide-in-from-right; }
.zoom-in { animation-name: zoom-in; }

.delay-200 { animation-delay: 0.2s; }
.duration-700 { animation-duration: 0.7s; }

@media (prefers-reduced-motion: reduce) {
  .animate-in {
    animation: none !important;
    transition: none !important;
  }
}
</style>

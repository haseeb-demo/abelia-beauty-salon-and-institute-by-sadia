<script setup lang="ts">
/**
 * Abelia Beauty Salon and Institute by sadia - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Computed Business Data (Single Source of Truth)
const b = computed(() => live.value || null)

// 3. Brand Identity & Styling
const brand = {
  primary: '#C292A1', // Elegant Rose
  dark: '#A67081',
  soft: '#F8F1F3',
  ink: '#5E3E48'
}

// 4. Helpers & Normalization
const clean = (val: unknown): string => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const isFull = (val: unknown): boolean => !!clean(val) && clean(val).toLowerCase() !== 'n/a'

const addressText = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return clean(b.value?.address)
  return [addr.street, addr.borough, addr.city, addr.postal_code, addr.country]
    .filter(isFull)
    .join(', ')
    .replace(/Lavish resturent, lavish resturent/gi, 'Lavish Restaurant Building')
})

const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }

// 5. Contact Form Logic
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@abeliasalon.example'
  const subject = `Inquiry from ${form.name} via Website`
  const body = `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'Not provided'}\n\nMessage:\n${form.message}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 6. SEO & Metadata
const seoTitle = `${b.value?.title || 'Abelia Beauty Salon'} | Beauty Salon & Institute in Islamabad`
const seoDesc = `Discover princess treatment at Abelia Beauty Salon and Institute by Sadia in G-8 Markaz, Islamabad. Expert hair treatments, Nikkah glam, and professional beauty services.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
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

useSchemaOrg([
  defineWebSite({ name: b.value?.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value?.title,
    "@type": 'HealthAndBeautyBusiness',
    image: b.value?.thumbnail,
    address: {
      "@type": 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      "@type": 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

definePageMeta({
  colorMode: 'light'
})

// Derived Content
const services = [
  { name: 'Bridal & Nikkah Glam', desc: 'Classy and timeless natural glam for your special day.', icon: 'i-lucide-sparkles' },
  { name: 'Expert Hair Coloring', desc: 'Expertise in lowlights, highlights, and specialized hair treatments.', icon: 'i-lucide-palette' },
  { name: 'Precision Haircuts', desc: 'Professional cutting and styling tailored to your look.', icon: 'i-lucide-scissors' },
  { name: 'Princess Treatment', desc: 'Full manicure, pedicure, and protein treatments with a smile.', icon: 'i-lucide-crown' }
]

const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push({ url: b.value.thumbnail, type: 'Official' })
  const reviews = b.value?.user_reviews || []
  reviews.forEach(r => {
    if (r.Images?.[0]) imgs.push({ url: r.Images[0], type: 'Customer Photo' })
  })
  return imgs.slice(0, 6)
})

const filteredReviews = computed(() => {
  return (b.value?.user_reviews || []).filter(r => r.Description && r.Rating >= 4).slice(0, 6)
})

const faqs = [
  { q: 'Where is Abelia Beauty Salon located?', a: `We are located at G-8 Markaz, Islamabad, near Lavish Restaurant.` },
  { q: 'What are your opening hours?', a: 'We are open Tuesday to Sunday from 11:00 AM to 8:00 PM. We are closed on Mondays and Wednesdays.' },
  { q: 'Do you specialize in bridal makeup?', a: 'Yes, we are highly recommended for Nikkah and bridal looks, focusing on elegant and natural glam.' },
  { q: 'Who is the lead expert at the salon?', a: 'The salon and institute are led by Sadia, an expert in all hair treatments and bridal makeup.' }
]
</script>

<template>
  <div 
    class="min-h-screen font-sans text-neutral-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': brand.primary,
      '--brand-dark': brand.dark,
      '--brand-soft': brand.soft,
      '--brand-ink': brand.ink
    }"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-(--brand-ink)">
            Abelia <span class="font-sans text-sm font-medium uppercase tracking-widest text-neutral-400">Salon</span>
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white border-0 px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-neutral-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-neutral-100 px-4 py-6 space-y-4">
          <a 
            v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
            :key="item" 
            :href="`#${item.toLowerCase()}`" 
            @click="isMenuOpen = false"
            class="block text-lg font-medium text-neutral-800"
          >
            {{ item }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block class="bg-(--brand) text-white h-12">
            Call {{ b?.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-(--brand-soft) overflow-hidden min-h-[80vh] flex items-center">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 grid lg:grid-cols-2 gap-12 items-center">
          <div class="space-y-8 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-white rounded-full shadow-xs text-xs font-bold text-(--brand-ink) uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="size-3" />
              Islamabad G-8 Markaz
            </div>
            <h1 class="text-5xl md:text-7xl font-serif font-medium leading-tight text-neutral-900">
              {{ b?.title || 'Abelia Beauty Salon & Institute' }}
            </h1>
            <p class="text-lg md:text-xl text-neutral-600 max-w-xl mx-auto lg:mx-0 text-pretty">
              Led by Sadia, we offer specialized hair treatments and timeless Nikkah transformations that make you feel like royalty.
            </p>
            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center lg:justify-start">
              <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 text-lg">
                Book Princess Treatment
              </UButton>
              <a href="#services" class="text-neutral-600 font-semibold hover:text-(--brand-ink) flex items-center gap-2">
                View Services <UIcon name="i-lucide-arrow-right" />
              </a>
            </div>
            
            <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-4 pt-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.floor(b.review_rating) ? 'fill-current' : 'opacity-30'" />
              </div>
              <span class="text-sm font-medium text-neutral-500">
                {{ b.review_rating }} / 5 ({{ b.review_count }} Reviews)
              </span>
            </div>
          </div>
          
          <div class="relative group">
            <div class="aspect-[4/5] rounded-3xl overflow-hidden bg-neutral-200 shadow-2xl">
              <img 
                v-if="b?.thumbnail" 
                :src="b.thumbnail" 
                :alt="b.title"
                class="w-full h-full object-cover transition duration-700 group-hover:scale-105"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div v-else class="w-full h-full flex items-center justify-center bg-neutral-100">
                <UIcon name="i-lucide-image" class="size-16 text-neutral-300" />
              </div>
            </div>
            <!-- Floating Decorative Element -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden md:block">
              <div class="flex items-center gap-4">
                <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-award" class="size-6" />
                </div>
                <div>
                  <p class="font-bold">Bridal Experts</p>
                  <p class="text-xs text-neutral-500">Natural & Elegant Glam</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="stat in [
              { label: 'Review Rating', val: b?.review_rating + ' Stars' },
              { label: 'Happy Clients', val: b?.review_count + '+' },
              { label: 'Location', val: 'G-8 Markaz' },
              { label: 'Status', val: today ? (b?.open_hours?.[today] ? 'Open Today' : 'Closed Today') : 'Est. 2019' }
            ]" :key="stat.label" class="text-center md:text-left space-y-1">
              <p class="text-xs font-bold uppercase tracking-widest text-neutral-400">{{ stat.label }}</p>
              <p class="text-xl font-serif font-medium">{{ stat.val }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-16 items-center">
          <div class="order-2 md:order-1">
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-square rounded-2xl bg-(--brand-soft) overflow-hidden shadow-md">
                   <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLexZwHvTORNxnpQubITesvekc8cS-L8QX8Mjmfa5JkYr9ijlcwRYY-bw8ConmX-qRQ4YTSLr-dzAQ2yng3SJs0r7rywseT5d3Y70Z2K8MZLUU2RsEkINQ6327Fo44VK8PvnmSc_Zaj3rz3q=k-no" alt="Salon Service" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
                <div class="aspect-[3/4] rounded-2xl bg-neutral-100 overflow-hidden shadow-sm">
                  <div class="h-full w-full flex items-center justify-center p-8 text-center text-(--brand-ink)">
                    <p class="font-serif italic text-lg">"Excellence in beauty, warmth in service."</p>
                  </div>
                </div>
              </div>
              <div class="pt-12 space-y-4">
                <div class="aspect-[3/4] rounded-2xl bg-neutral-800 overflow-hidden shadow-lg">
                  <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Atmosphere" class="w-full h-full object-cover opacity-60" loading="lazy" referrerpolicy="no-referrer" />
                </div>
              </div>
            </div>
          </div>
          
          <div class="space-y-6 order-1 md:order-2">
            <h2 class="text-4xl font-serif font-medium text-neutral-900 leading-tight">Expert Beauty Training & Services</h2>
            <div class="w-20 h-1 bg-(--brand) rounded-full"></div>
            <p class="text-neutral-600 leading-relaxed text-pretty">
              Abelia Beauty Salon and Institute by Sadia is more than just a salon; it is a center of excellence in Islamabad. Our owner, Sadia, is a renowned expert in hair treatments, ensuring every client receives personalized care.
            </p>
            <p class="text-neutral-600 leading-relaxed">
              We take pride in our "Princess Treatment," where our well-trained staff welcomes you with a smile. Whether you're seeking expert lowlights, protein treatments, or a classy Nikkah look, our team delivers professional results at economical rates.
            </p>
            <ul class="space-y-4 pt-4">
              <li v-for="feat in ['Expert Hair Treatments', 'Bridal & Nikkah Specialist', 'Professional Institute', 'Wheelchair Accessible Parking']" :key="feat" class="flex items-center gap-3 text-sm font-semibold">
                <UIcon name="i-lucide-check-circle" class="text-(--brand-ink) size-5" />
                {{ feat }}
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-neutral-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-4xl font-serif font-medium">Signature Treatments</h2>
            <p class="text-neutral-500">Professional beauty services delivered with care and expertise.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.name" class="bg-white p-8 rounded-3xl shadow-xs border border-neutral-100 hover:shadow-lg transition-shadow group">
              <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ service.name }}</h3>
              <p class="text-neutral-500 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-serif font-medium mb-12">Captured Moments</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square rounded-2xl overflow-hidden bg-neutral-100">
              <img 
                :src="img.url" 
                alt="Salon Work" 
                class="w-full h-full object-cover transition duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs text-white font-medium bg-black/40 backdrop-blur-md px-2 py-1 rounded-md">
                  {{ img.type }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-(--brand-soft)/30 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-4xl font-serif font-medium">Kind Words from Clients</h2>
              <p class="text-neutral-600 max-w-md">Our clients frequently mention our "princess treatment" and the professional expertise of Sadia and Anita.</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm flex items-center gap-6">
              <div class="text-center">
                <p class="text-3xl font-bold text-neutral-900">{{ b?.review_rating }}</p>
                <p class="text-xs font-bold text-neutral-400 uppercase">Avg Rating</p>
              </div>
              <div class="w-px h-10 bg-neutral-100"></div>
              <div class="text-center">
                <p class="text-3xl font-bold text-neutral-900">{{ b?.review_count }}</p>
                <p class="text-xs font-bold text-neutral-400 uppercase">Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <article v-for="review in filteredReviews" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-neutral-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-neutral-100" />
                <div>
                  <p class="font-bold text-sm">{{ review.Name }}</p>
                  <div class="flex text-amber-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'opacity-20'" />
                  </div>
                </div>
              </div>
              <p class="text-neutral-600 text-sm leading-relaxed italic line-clamp-6 mb-4">
                "{{ review.Description || review.text_original }}"
              </p>
              <p class="mt-auto text-xs text-neutral-400">{{ review.When }}</p>
            </article>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-12">
              <div>
                <h2 class="text-3xl font-serif font-medium mb-8">Opening Hours</h2>
                <div class="space-y-3">
                  <div 
                    v-for="(hours, day) in b?.open_hours" 
                    :key="day" 
                    class="flex justify-between py-2 border-b border-neutral-50"
                    :class="{ 'font-bold text-(--brand-ink)': today === day }"
                  >
                    <span class="flex items-center gap-2">
                      {{ day }}
                      <UBadge v-if="today === day" color="neutral" variant="subtle" size="xs">Today</UBadge>
                    </span>
                    <span :class="hours[0] === 'Closed' ? 'text-red-400' : ''">{{ hours[0] }}</span>
                  </div>
                </div>
              </div>
              
              <div class="space-y-4">
                <h3 class="text-xl font-serif font-medium">Our Location</h3>
                <p class="text-neutral-600 leading-relaxed">{{ addressText }}</p>
                <div class="flex flex-wrap gap-4 pt-2">
                  <UButton 
                    :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`" 
                    target="_blank"
                    icon="i-lucide-map" 
                    color="neutral" 
                    variant="outline"
                  >
                    Get Directions
                  </UButton>
                  <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" color="neutral" variant="outline">
                    Call Salon
                  </UButton>
                </div>
              </div>
            </div>
            
            <div class="bg-neutral-100 rounded-3xl overflow-hidden min-h-[400px] shadow-inner relative">
              <iframe
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${b.latitude},${b.longitude || b.longtitude}`"
                allowfullscreen
                loading="lazy"
                class="grayscale hover:grayscale-0 transition-all duration-500"
              ></iframe>
              <div v-else class="h-full flex items-center justify-center p-8 text-center text-neutral-400">
                <div class="space-y-2">
                  <UIcon name="i-lucide-map-pinned" class="size-12 mx-auto mb-4" />
                  <p>Visit us in G-8 Markaz, Islamabad</p>
                  <p class="text-xs">Building: Lavish Restaurant Building</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-neutral-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-serif font-medium text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion 
            :items="faqs.map(f => ({ label: f.q, content: f.a }))" 
            color="neutral"
            variant="ghost"
            class="space-y-2"
            :ui="{ 
              item: { padding: 'p-4 pb-6 text-neutral-600' },
              trigger: { padding: 'p-4 font-semibold text-left border-b border-neutral-200' }
            }"
          />
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-neutral-900 rounded-[3rem] p-8 md:p-16 lg:p-24 overflow-hidden relative">
            <!-- Subtle Texture -->
            <div class="absolute inset-0 opacity-10 pointer-events-none bg-[radial-gradient(#C292A1_1px,transparent_1px)] [background-size:20px_20px]"></div>

            <div class="grid lg:grid-cols-2 gap-16 relative z-10">
              <div class="space-y-8">
                <h2 class="text-4xl md:text-5xl font-serif text-white font-medium">Ready for your transformation?</h2>
                <p class="text-neutral-400 text-lg">Send us a message for appointments or institute inquiries. We respond during business hours.</p>
                
                <div class="space-y-6 pt-4">
                  <div class="flex items-center gap-4 text-white">
                    <div class="size-10 rounded-full bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-neutral-400 uppercase font-bold tracking-widest">Phone</p>
                      <a :href="`tel:${b?.phone}`" class="text-lg hover:text-(--brand)">{{ b?.phone || '+92 307 5729000' }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4 text-white">
                    <div class="size-10 rounded-full bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-neutral-400 uppercase font-bold tracking-widest">Address</p>
                      <p class="text-sm text-neutral-200">{{ addressText }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white rounded-3xl p-8 shadow-xl">
                <form @submit.prevent="handleContact" class="space-y-5">
                  <div v-if="formStatus === 'success'" class="bg-green-50 text-green-700 p-6 rounded-2xl space-y-4" aria-live="polite">
                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-check-circle" class="size-6" />
                      <p class="font-bold">Email Ready to Send</p>
                    </div>
                    <p class="text-sm">Your email application should have opened. Please click 'Send' in your app to finish.</p>
                    <UButton block color="green" variant="outline" @click="formStatus = 'idle'">
                      Send another message
                    </UButton>
                  </div>

                  <template v-else>
                    <div class="grid sm:grid-cols-2 gap-4">
                      <div class="space-y-2">
                        <label for="name" class="text-xs font-bold uppercase tracking-widest text-neutral-500">Name</label>
                        <input 
                          id="name"
                          v-model="form.name"
                          type="text" 
                          required
                          maxlength="100"
                          class="w-full h-12 px-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all"
                          placeholder="Your full name"
                        />
                      </div>
                      <div class="space-y-2">
                        <label for="email" class="text-xs font-bold uppercase tracking-widest text-neutral-500">Email</label>
                        <input 
                          id="email"
                          v-model="form.email"
                          type="email" 
                          required
                          maxlength="254"
                          class="w-full h-12 px-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all"
                          placeholder="your@email.com"
                        />
                      </div>
                    </div>
                    <div class="space-y-2">
                      <label for="phone" class="text-xs font-bold uppercase tracking-widest text-neutral-500">Phone (Optional)</label>
                      <input 
                        id="phone"
                        v-model="form.phone"
                        type="tel" 
                        maxlength="30"
                        class="w-full h-12 px-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all"
                        placeholder="+92 3XX XXXXXXX"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="message" class="text-xs font-bold uppercase tracking-widest text-neutral-500">Message</label>
                      <textarea 
                        id="message"
                        v-model="form.message"
                        required
                        maxlength="2000"
                        rows="4"
                        class="w-full p-4 rounded-xl border border-neutral-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all resize-none"
                        placeholder="Tell us about the services you're interested in..."
                      ></textarea>
                    </div>

                    <!-- Honeypot -->
                    <div class="hidden" aria-hidden="true">
                      <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                    </div>

                    <UButton 
                      type="submit" 
                      block 
                      size="xl" 
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14"
                      :loading="formStatus === 'sending'"
                    >
                      Prepare Email Message
                    </UButton>
                    <p class="text-[10px] text-center text-neutral-400">
                      This form opens your email app with your message ready to send.
                    </p>
                  </template>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-50 py-20 border-t border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12">
          <div class="col-span-2 space-y-6">
            <span class="text-2xl font-serif font-bold text-(--brand-ink)">Abelia Salon</span>
            <p class="text-neutral-500 max-w-sm leading-relaxed">
              Islamabad's trusted beauty destination and institute. Expert hair care and bridal services by Sadia since 2019.
            </p>
            <div v-if="b?.phone" class="flex gap-4">
              <UButton :to="`tel:${b.phone}`" icon="i-lucide-phone" color="neutral" variant="soft" />
              <UButton v-if="b?.link" :to="b.link" icon="i-lucide-map" color="neutral" variant="soft" />
            </div>
          </div>
          
          <div class="space-y-6">
            <h4 class="font-bold text-sm uppercase tracking-widest text-neutral-400">Quick Links</h4>
            <ul class="space-y-3">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="text-sm text-neutral-600 hover:text-(--brand-ink)">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div class="space-y-6">
            <h4 class="font-bold text-sm uppercase tracking-widest text-neutral-400">Address</h4>
            <p class="text-sm text-neutral-600 leading-relaxed">
              {{ addressText }}
            </p>
            <p class="text-sm text-neutral-600">
              G-8 Markaz, Islamabad
            </p>
          </div>
        </div>
        
        <div class="mt-20 pt-8 border-t border-neutral-100 flex flex-col md:flex-row justify-between gap-4 text-xs text-neutral-400 uppercase font-bold tracking-widest">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All Rights Reserved.</p>
          <div class="flex gap-6">
            <span>Verified Salon</span>
            <span>G-8 Markaz</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-neutral-100 p-4 z-50 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-4px_20px_rgba(0,0,0,0.05)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) text-white flex-1" icon="i-lucide-phone">
          Call Now
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`" size="xl" color="neutral" variant="outline" class="flex-1" icon="i-lucide-map">
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Selection Contrast */
::selection {
  background: var(--brand-soft);
  color: var(--brand-ink);
}

/* Ensure smooth section transitions */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

/* Typographic refinements */
h1, h2, h3, .font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: 'Abelia Beauty Salon and Institute by sadia',
  category: 'Beauty salon',
  address: 'Lavish resturent, lavish resturent, G-8 Markaz G 8 Markaz G-8, Islamabad, 44000, Pakistan',
  phone: '+92 307 5729000',
  review_count: 196,
  review_rating: 4.4,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdU-ueH2Dtnt8l_5xS9y7ioF4EcvlN22Cf0Ibe8xJEcKtQHtR3XGDaP1o0BerW8iM6DpW6aUMJhUf_lVCMpSEnc0w5DLan7fJlEEuyjyMHFtf5YZRqeVSMxYwM03_zZYmVLOcZf=w408-h611-k-no',
  open_hours: {
    Monday: ['Closed'],
    Tuesday: ['11 AM–8 PM'],
    Wednesday: ['Closed'],
    Thursday: ['11 AM–8 PM'],
    Friday: ['11 AM–8 PM'],
    Saturday: ['11 AM–8 PM'],
    Sunday: ['11 AM–8 PM'],
  },
  services: [
    {
      name: 'Bridal & Nikkah Glam',
      description: 'Expert makeup and hairstyling tailored for your special days. Soft, elegant, and timeless looks that stay flawless.',
      icon: 'i-lucide-sparkles',
    },
    {
      name: 'Hair Styling & Treatments',
      description: 'Professional haircuts, blow-drys, protein treatments, as well as lowlights and highlights by expert stylists.',
      icon: 'i-lucide-scissors',
    },
    {
      name: 'Manicure & Pedicure',
      description: 'Revitalizing hand and foot care designed to pamper you and leave your skin glowing and refreshed.',
      icon: 'i-lucide-hand-metal',
    },
    {
      name: 'Professional Institute & Training',
      description: 'Learn professional beauty techniques, makeup artistry, and hair care directly from certified industry experts.',
      icon: 'i-lucide-graduation-cap',
    },
  ],
  reviews: [
    {
      name: 'samz Turk',
      rating: 5,
      text: 'It was my 4th visit and like before their services are excellent.. staff is well trained & quick... The owner Sadia & staff welcome you with smile & gave you a princess treatment during your services...\nTheir manicure & pedicure is so good...\nIf you want lowlights & highlights this is the best place for it.. Sadia is expert in all hair treatments...rates of service are so economical... Highly recommend...',
      when: 'a month ago',
    },
    {
      name: 'Hafsa Tariq',
      rating: 5,
      text: 'I had my Nikkah look done by Abelia Beauty Salon and I couldn\'t have asked for better! They gave me such a soft, elegant and natural glam that looked perfect in person and in pictures. My hair, makeup and dupatta setting stayed flawless throughout the event. The team was so polite, calm and professional.',
      when: '2 weeks ago',
    },
    {
      name: 'Nida Gul',
      rating: 5,
      text: 'Loved my haircut . Took 2 deals from them. Services were extremely professional. Definitely coming back for more.. The owner was so sweet and explaining everything by herself. They definitely know what they are doing.',
      when: '2 months ago',
    },
    {
      name: 'Sundas Abbasi',
      rating: 5,
      text: 'Had a wonderful experience at Abelia Salon! I got a haircut, blow-dry, and protein treatment, and I absolutely loved the results. ✨ Sadia and her staff are very professional, friendly, and welcoming.',
      when: '2 months ago',
    },
  ],
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: 'Experience premier beauty treatments, professional hair styling, bridal makeup, and specialized training at Abelia Beauty Salon and Institute by Sadia in G-8 Markaz, Islamabad.',
  ogTitle: business.title,
  ogDescription: 'Experience premier beauty treatments, professional hair styling, bridal makeup, and specialized training at Abelia Beauty Salon and Institute by Sadia in G-8 Markaz, Islamabad.',
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630,
})

const mobileMenuOpen = ref(false)
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-pink-100 selection:text-pink-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-2">
            <span class="text-xl sm:text-2xl font-serif font-bold tracking-tight text-gray-900">
              Abelia <span class="text-pink-600 font-normal italic">Beauty</span>
            </span>
          </a>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-pink-600 transition-colors">About</a>
            <a href="#services" class="hover:text-pink-600 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-pink-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-pink-600 transition-colors">Hours</a>
            <a href="#contact" class="hover:text-pink-600 transition-colors">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <UButton
              :to="`tel:${business.phone}`"
              icon="i-lucide-phone"
              color="black"
              variant="solid"
              size="lg"
              class="rounded-full px-5 shadow-sm"
            >
              Book Appointment
            </UButton>
          </div>

          <!-- Mobile Menu Toggle -->
          <button
            class="md:hidden p-2 text-gray-700 hover:text-gray-900"
            @click="mobileMenuOpen = !mobileMenuOpen"
            aria-label="Toggle menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
          <a
            href="#about"
            class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
            @click="mobileMenuOpen = false"
          >About</a>
          <a
            href="#services"
            class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
            @click="mobileMenuOpen = false"
          >Services</a>
          <a
            href="#reviews"
            class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
            @click="mobileMenuOpen = false"
          >Reviews</a>
          <a
            href="#hours"
            class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
            @click="mobileMenuOpen = false"
          >Hours</a>
          <a
            href="#contact"
            class="block py-2 text-base font-medium text-gray-700 hover:text-pink-600"
            @click="mobileMenuOpen = false"
          >Contact</a>
          <div class="pt-2">
            <UButton
              :to="`tel:${business.phone}`"
              icon="i-lucide-phone"
              color="black"
              block
              size="lg"
              class="rounded-full"
            >
              Book Appointment
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32 bg-gradient-to-b from-pink-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100/80 text-pink-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" />
                <span>Premier Beauty Salon & Institute</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-gray-900 tracking-tight leading-[1.15]">
                Experience <span class="text-pink-600 italic font-normal">Princess</span> Treatment & Expert Care
              </h1>
              <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                Welcome to Abelia Beauty Salon and Institute by Sadia in G-8 Markaz, Islamabad. From stunning bridal looks and expert hair treatments to professional manicures, we provide top-tier salon services with a personalized touch.
              </p>
              
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="black"
                  size="xl"
                  class="rounded-full px-8 shadow-lg shadow-gray-900/10 w-full sm:w-auto justify-center"
                >
                  Call Now: {{ business.phone }}
                </UButton>
                <UButton
                  to="#services"
                  variant="outline"
                  color="gray"
                  size="xl"
                  class="rounded-full px-8 w-full sm:w-auto justify-center"
                >
                  Explore Services
                </UButton>
              </div>

              <!-- Rating Badge -->
              <div class="pt-6 flex items-center justify-center lg:justify-start gap-4 border-t border-gray-200/60 mt-8">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div>
                  <span class="font-bold text-gray-900">{{ business.review_rating }}</span>
                  <span class="text-gray-500 text-sm ml-1">({{ business.review_count }}+ verified Google reviews)</span>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-pink-200 to-rose-100 rounded-3xl transform rotate-2 opacity-70 blur-lg"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-white bg-white aspect-[4/5]">
                  <img
                    :src="business.thumbnail"
                    :alt="business.title"
                    class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <p class="text-xs uppercase tracking-wider font-medium text-pink-200">Led by Expert Stylist Sadia</p>
                      <p class="text-lg font-serif font-semibold">Professional Styling & Bridal Artistry</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust & Highlights Section -->
      <section class="py-12 bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 flex items-center justify-center text-pink-600">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <div class="text-2xl font-bold text-gray-900">{{ business.review_rating }} / 5.0</div>
              <div class="text-sm text-gray-500 mt-1">Google Rating</div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 flex items-center justify-center text-pink-600">
                <UIcon name="i-lucide-users" class="w-6 h-6" />
              </div>
              <div class="text-2xl font-bold text-gray-900">{{ business.review_count }}+</div>
              <div class="text-sm text-gray-500 mt-1">Happy Clients</div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 flex items-center justify-center text-pink-600">
                <UIcon name="i-lucide-accessibility" class="w-6 h-6" />
              </div>
              <div class="text-2xl font-bold text-gray-900">Accessible</div>
              <div class="text-sm text-gray-500 mt-1">Wheelchair Parking</div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-pink-50 flex items-center justify-center text-pink-600">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div class="text-xl font-bold text-gray-900">G-8 Markaz</div>
              <div class="text-sm text-gray-500 mt-1">Islamabad, Pakistan</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 relative">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-gray-100 bg-gray-50 aspect-[4/3]">
                <img
                  :src="business.thumbnail"
                  alt="Abelia Beauty Salon Interior"
                  class="w-full h-full object-cover"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-pink-600 text-white p-6 rounded-2xl shadow-lg hidden sm:block max-w-xs">
                <p class="font-serif text-lg font-semibold italic">"Princess treatment during your services."</p>
                <p class="text-xs text-pink-100 mt-1">— Verified Client Review</p>
              </div>
            </div>

            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-50 text-pink-700 text-xs font-semibold tracking-wide uppercase">
                About The Salon
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 tracking-tight">
                Welcome to Abelia Beauty Salon and Institute
              </h2>
              <p class="text-gray-600 leading-relaxed">
                Located in the heart of G-8 Markaz, Islamabad, Abelia Beauty Salon and Institute is your premier destination for exceptional beauty care, professional styling, and comprehensive beauty education. Under the expert leadership of Sadia, our well-trained and friendly staff is dedicated to making you look and feel your absolute best.
              </p>
              <p class="text-gray-600 leading-relaxed">
                Whether you are preparing for your Nikkah, looking for a fresh haircut, specialized hair treatments like lowlights and highlights, or seeking a relaxing manicure and pedicure, we offer economical rates without ever compromising on quality or professionalism.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Expert Staff</h3>
                    <p class="text-sm text-gray-500">Well-trained, quick, and welcoming team.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Bridal Specialists</h3>
                    <p class="text-sm text-gray-500">Flawless Nikkah and event glam.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Hair Care Pros</h3>
                    <p class="text-sm text-gray-500">Specialists in highlights and treatments.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Beauty Institute</h3>
                    <p class="text-sm text-gray-500">Professional training and education.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-pink-600 font-semibold text-xs uppercase tracking-widest">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">Services Tailored For You</h2>
            <p class="text-gray-600">Discover our comprehensive range of beauty, hair, and training services designed to pamper and elevate your personal style.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(service, index) in business.services"
              :key="index"
              class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div>
                <div class="w-12 h-12 rounded-xl bg-pink-50 text-pink-600 flex items-center justify-center mb-6">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-serif font-semibold text-gray-900 mb-3">{{ service.name }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.description }}</p>
              </div>
              <div class="pt-4 border-t border-gray-100">
                <a
                  :href="`tel:${business.phone}`"
                  class="inline-flex items-center gap-1.5 text-sm font-semibold text-pink-600 hover:text-pink-700 transition-colors"
                >
                  Book Service <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-gradient-to-br from-pink-900 to-gray-900 text-white rounded-3xl p-8 sm:p-12 lg:p-16 relative overflow-hidden shadow-2xl">
            <div class="absolute -right-20 -bottom-20 w-96 h-96 rounded-full bg-pink-600/20 blur-3xl pointer-events-none"></div>
            
            <div class="relative z-10 max-w-2xl space-y-6">
              <span class="text-pink-300 font-semibold text-xs uppercase tracking-widest">Why Choose Abelia</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
                Your Trusted Beauty Partner in Islamabad
              </h2>
              <p class="text-gray-300 leading-relaxed text-lg">
                Experience warm hospitality where owner Sadia personally ensures every client receives attentive, princess-level care. Enjoy economical pricing without compromising on premium products or expert craftsmanship.
              </p>
              <div class="pt-4 flex flex-wrap gap-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="white"
                  variant="solid"
                  size="xl"
                  class="rounded-full px-8 text-gray-900 font-semibold"
                >
                  Book Your Visit
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-pink-600 font-semibold text-xs uppercase tracking-widest">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">Loved by Our Clients</h2>
            <p class="text-gray-600">Read what our wonderful clients have to say about their experiences at Abelia Beauty Salon.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(review, index) in business.reviews"
              :key="index"
              class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-gray-400">{{ review.when }}</span>
                </div>
                <p class="text-gray-700 text-sm leading-relaxed italic">"{{ review.text }}"</p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-100 flex items-center justify-between">
                <span class="font-serif font-semibold text-gray-900">{{ review.name }}</span>
                <span class="text-xs font-medium text-pink-600 bg-pink-50 px-2.5 py-1 rounded-full">Google Review</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-6 bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-100">
              <div class="flex items-center gap-3 mb-6">
                <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-600 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <h3 class="text-2xl font-serif font-bold text-gray-900">Opening Hours</h3>
              </div>
              <p class="text-sm text-gray-500 mb-6">Plan your visit according to our weekly schedule.</p>
              
              <div class="space-y-3">
                <div
                  v-for="(hours, day) in business.open_hours"
                  :key="day"
                  class="flex items-center justify-between py-3 border-b border-gray-200/60 text-sm"
                >
                  <span class="font-medium text-gray-800">{{ day }}</span>
                  <span :class="hours[0] === 'Closed' ? 'text-rose-600 font-medium' : 'text-gray-600'">
                    {{ hours[0] }}
                  </span>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-gray-200">
                <p class="text-xs text-gray-500">Timezone: Asia/Karachi</p>
              </div>
            </div>

            <!-- Location & Contact -->
            <div id="contact" class="lg:col-span-6 bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-100 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-600 flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <h3 class="text-2xl font-serif font-bold text-gray-900">Visit Us</h3>
                </div>
                <p class="text-sm text-gray-500 mb-6">Drop by our salon or get in touch for appointments.</p>

                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="w-8 h-8 rounded-full bg-white text-pink-600 flex items-center justify-center flex-shrink-0 shadow-sm mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
                    </div>
                    <div>
                      <h4 class="font-semibold text-gray-900 text-sm">Address</h4>
                      <p class="text-gray-600 text-sm mt-0.5">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-8 h-8 rounded-full bg-white text-pink-600 flex items-center justify-center flex-shrink-0 shadow-sm mt-0.5">
                      <UIcon name="i-lucide-phone" class="w-4 h-4" />
                    </div>
                    <div>
                      <h4 class="font-semibold text-gray-900 text-sm">Phone</h4>
                      <a :href="`tel:${business.phone}`" class="text-pink-600 hover:text-pink-700 text-sm font-medium mt-0.5 block">
                        {{ business.phone }}
                      </a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-gray-200 flex flex-col sm:flex-row gap-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="black"
                  size="lg"
                  class="rounded-full justify-center flex-1"
                >
                  Call Now
                </UButton>
                <UButton
                  to="https://www.google.com/maps/place/Abelia+Beauty+Salon+and+Institute+by+sadia/data=!4m7!3m6!1s0x38dfbfd402313df9:0x9d915da0567b2226!8m2!3d33.6988704!4d73.0480642!16s%2Fg%2F11gy29jzn7!19sChIJ-T0xAtS_3zgRJiJ7VqBdkZ0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
                  target="_blank"
                  icon="i-lucide-navigation"
                  variant="outline"
                  color="gray"
                  size="lg"
                  class="rounded-full justify-center flex-1"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-gray-400 py-16 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
            <div class="space-y-4">
              <span class="text-xl font-serif font-bold text-white tracking-tight">
                Abelia <span class="text-pink-500 font-normal italic">Beauty</span>
              </span>
              <p class="text-sm text-gray-400 leading-relaxed">
                Your premier beauty salon and training institute located in G-8 Markaz, Islamabad. Dedicated to excellence, professional styling, and warm hospitality.
              </p>
            </div>

            <div class="space-y-4">
              <h4 class="font-serif font-semibold text-white text-base">Quick Links</h4>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="font-serif font-semibold text-white text-base">Services</h4>
              <ul class="space-y-2 text-sm">
                <li>Bridal & Nikkah Makeup</li>
                <li>Hair Styling & Treatments</li>
                <li>Lowlights & Highlights</li>
                <li>Manicure & Pedicure</li>
                <li>Beauty Training Institute</li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="font-serif font-semibold text-white text-base">Get in Touch</h4>
              <p class="text-sm text-gray-400">{{ business.address }}</p>
              <p class="text-sm text-white font-medium">{{ business.phone }}</p>
              <div class="pt-2">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="primary"
                  variant="solid"
                  size="sm"
                  class="rounded-full bg-pink-600 hover:bg-pink-700 text-white"
                >
                  Call Now
                </UButton>
              </div>
            </div>
          </div>

          <div class="pt-8 border-t border-gray-800 text-center text-xs text-gray-500">
            <p>&copy; {{ new Date().getFullYear() }} Abelia Beauty Salon and Institute by sadia. All rights reserved.</p>
          </div>
        </div>
      </footer>
    </div>
  </UApp>
</template>

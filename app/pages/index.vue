<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness,
  defineWebSite,
  defineWebPage,
  defineOgImage,
  useRuntimeConfig
} from '#imports'

/**
 * PAGE CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive helper functions
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Dr N Qadeer Dental Clinic',
    category: cleanString(data.category) || 'Dental clinic',
    categories: safeArray<string>(data.categories),
    description: cleanString(data.description),
    address: cleanString(data.address),
    phone: cleanString(data.phone),
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    reviews: safeArray<any>(data.user_reviews),
    thumbnail: cleanString(data.thumbnail),
    images: safeArray<string>(data.images),
    openHours: data.open_hours || {},
    lat: safeNumber(data.latitude),
    lng: safeNumber(data.longitude) ?? safeNumber(data.longtitude),
    city: cleanString(data.complete_address?.city) || 'Karachi',
    street: cleanString(data.complete_address?.street),
    postalCode: cleanString(data.complete_address?.postal_code),
    country: cleanString(data.complete_address?.country) || 'PK',
    borough: cleanString(data.complete_address?.borough),
    website: cleanString(data.web_site),
    cid: data.cid
  }
})

/**
 * SEO & METADATA
 */
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const seoDescription = `Professional dental care at ${b.value.title}. Specializing in braces, dental caps, and general dentistry in ${b.value.city}. Highly rated by ${b.value.reviewCount} patients.`

useSeoMeta({
  title: pageTitle,
  description: seoDescription,
  ogTitle: pageTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image declarations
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
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      postalCode: b.value.postalCode,
      addressCountry: b.value.country
    },
    geo: b.value.lat && b.value.lng ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    priceRange: '$$',
    aggregateRating: b.value.rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

/**
 * UI STATE
 */
const isMobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDayName.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  })
})

const toggleMenu = () => isMobileMenuOpen.value = !isMobileMenuOpen.value
const closeMenu = () => isMobileMenuOpen.value = false

const filteredReviews = computed(() => {
  return b.value.reviews
    .filter(r => cleanString(r.Description || r.text_original))
    .slice(0, 6)
})

const mapsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/search/?api=1&query=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
})

/**
 * CONTACT FORM LOGIC
 */
const handleFormSubmit = () => {
  if (formStatus.value === 'sending') return
  formError.value = ''
  
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)
  
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!name || !email || !message) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    formError.value = 'Please provide a valid email address.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via Website`)
  const body = encodeURIComponent(
    `Name: ${name}\n` +
    `Email: ${email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${message}`
  )
  
  const mailtoUrl = `mailto:drqadeerdental@example.com?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application.'
  }
}

/**
 * CONSTANTS & HELPERS
 */
const services = [
  { title: 'Orthodontics & Braces', desc: 'Expert teeth straightening services frequently highlighted by our patients for quality results.' },
  { title: 'Dental Crowns & Caps', desc: 'Durable dental caps designed for longevity, with some patients reporting over 6 years of trouble-free use.' },
  { title: 'General Dentistry', desc: 'Routine checkups, cleanings, and essential dental maintenance for the whole family.' },
  { title: 'Cosmetic Procedures', desc: 'Enhance your smile with specialized aesthetic treatments handled by professional dental staff.' }
]

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  // Deduplicate and slice
  return [...new Set(imgs)].slice(0, 9)
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-16 lg:h-20">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-tooth" class="size-6 text-white" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 hidden sm:block">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Location']" 
             :key="item" 
             :href="`#${item.toLowerCase()}`"
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton 
            :to="`tel:${b.phone}`" 
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
            v-if="b.phone">
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 outline-hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMobileMenuOpen" 
             id="mobile-menu"
             class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl md:hidden">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Location', 'Contact']" 
               :key="item"
               :href="`#${item.toLowerCase()}`"
               @click="closeMenu"
               class="block px-3 py-4 text-base font-medium text-slate-900 border-b border-slate-50 last:border-0">
              {{ item }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32 bg-linear-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) rounded-full text-(--brand-ink) text-sm font-semibold mb-6">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <span>{{ b.rating }} Rating from {{ b.reviewCount }} Patients</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance mb-6">
                {{ b.title }}
              </h1>
              <p class="text-lg lg:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty mb-10">
                Experience compassionate, professional dental care in the heart of Karachi. From orthodontic braces to durable dental caps, we provide lasting smiles for our community.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton 
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl px-8 py-4 shadow-lg shadow-teal-600/20">
                  Book an Appointment
                </UButton>
                <UButton 
                  :to="directionsUrl"
                  target="_blank"
                  variant="outline"
                  size="xl"
                  class="w-full sm:w-auto border-slate-200 text-slate-700 hover:bg-slate-50 font-bold rounded-xl px-8 py-4">
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="relative max-w-md mx-auto lg:max-w-none lg:mx-0">
              <div class="relative aspect-4/5 lg:aspect-square rounded-3xl overflow-hidden shadow-2xl bg-slate-100">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  @error="(e: any) => e.target.style.display = 'none'" />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-(--brand) to-teal-800 p-12">
                   <UIcon name="i-lucide-tooth" class="size-48 text-white/20" />
                </div>
              </div>
              <!-- Floating Highlight -->
              <div class="absolute -bottom-6 -left-6 md:-left-12 bg-white p-4 md:p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block max-w-xs">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-full bg-teal-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Proven Longevity</p>
                    <p class="text-sm text-slate-500">Patients trust us for high-quality dental work that lasts years.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="border-y border-slate-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">{{ b.rating }}/5</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Patient Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">{{ b.reviewCount }}+</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Happy Patients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">10+</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Years Experience</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">Karachi</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden relative group">
                  <div class="absolute inset-0 bg-(--brand) opacity-0 group-hover:opacity-10 transition-opacity"></div>
                  <div class="w-full h-full flex items-center justify-center">
                    <UIcon name="i-lucide-users" class="size-16 text-teal-200" />
                  </div>
                </div>
                <div class="aspect-video bg-teal-50 rounded-2xl flex items-center justify-center">
                  <UIcon name="i-lucide-award" class="size-12 text-teal-600" />
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-video bg-teal-600 rounded-2xl flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-12 text-white" />
                </div>
                <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden">
                  <div class="w-full h-full flex items-center justify-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-200" />
                  </div>
                </div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2">
              <h2 class="text-base font-bold text-teal-600 uppercase tracking-widest mb-4">Dedicated Care</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6 text-balance">
                Professional Dental Excellence in Saudabad
              </h3>
              <p class="text-lg text-slate-600 mb-6 text-pretty">
                Dr N Qadeer Dental Clinic has been a trusted healthcare provider for the residents of Kala Board and Saudabad. Our clinic is recognized for its professional staff, particularly Dr. Jaweriya, who patients frequently praise for her cooperative and stress-free approach.
              </p>
              <p class="text-lg text-slate-600 mb-8 text-pretty">
                We believe that quality dental care should be accessible and long-lasting. Whether it's a minor checkup or complex orthodontic work, our focus remains on the comfort and satisfaction of every patient who walks through our doors.
              </p>
              <ul class="space-y-4">
                <li v-for="attr in ['Cooperative & Professional Staff', 'Modern Dental Equipment', 'Patient-Centric Approach', 'Long-Lasting Dental Solutions']" 
                    :key="attr"
                    class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-circle-check" class="size-5 text-teal-500 shrink-0" />
                  {{ attr }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-20 lg:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-base font-bold text-teal-600 uppercase tracking-widest mb-4">Our Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6">Complete Oral Healthcare</h3>
            <p class="text-lg text-slate-600">We offer a wide range of dental services tailored to meet the needs of every patient, using durable materials and professional techniques.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" 
                 :key="service.title"
                 class="bg-white p-8 rounded-3xl border border-slate-100 hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6">
                <UIcon :name="service.title === 'Orthodontics & Braces' ? 'i-lucide-braces' : 'i-lucide-sparkles'" class="size-7 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 lg:py-32 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold text-teal-600 uppercase tracking-widest mb-4">Patient Stories</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6">What Our Community Says</h3>
              <p class="text-lg text-slate-600">We take pride in the positive feedback from our patients who have experienced lasting results and professional care.</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-100 flex items-center gap-6 shrink-0">
              <div class="text-center">
                <p class="text-4xl font-black text-slate-900">{{ b.rating }}</p>
                <div class="flex items-center justify-center gap-1 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         class="size-4 fill-teal-500 text-teal-500" 
                         :class="i > Math.floor(b.rating || 0) ? 'opacity-30' : ''" />
                </div>
              </div>
              <div class="h-12 w-px bg-slate-100"></div>
              <div>
                <p class="text-sm font-bold text-slate-900">{{ b.reviewCount }} Total Reviews</p>
                <p class="text-xs text-slate-500">Verified Patient Feedback</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in filteredReviews" 
                 :key="review.review_id"
                 class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-teal-50" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Patient' }}</p>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex items-center gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       class="size-4" 
                       :class="i <= review.Rating ? 'fill-teal-500 text-teal-500' : 'text-slate-200'" />
              </div>
              <p class="text-slate-600 italic leading-relaxed grow">
                "{{ review.Description || review.text_original }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & GALLERY -->
      <section class="py-20 lg:py-32 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20 items-start">
            <div>
              <h2 class="text-base font-bold text-teal-400 uppercase tracking-widest mb-4">Availability</h2>
              <h3 class="text-3xl font-extrabold mb-8">Opening Hours</h3>
              <div class="space-y-4">
                <div v-for="(hours, day) in b.openHours" 
                     :key="day" 
                     class="flex items-center justify-between py-3 border-b border-slate-800 last:border-0"
                     :class="todayDayName === day ? 'text-teal-400 font-bold' : 'text-slate-300'">
                  <div class="flex items-center gap-3">
                    <UIcon v-if="todayDayName === day" name="i-lucide-clock" class="size-5" />
                    <span>{{ day }}</span>
                    <UBadge v-if="todayDayName === day" color="teal" variant="soft" size="xs" class="ml-2">Today</UBadge>
                  </div>
                  <div class="text-right">
                    <template v-if="Array.isArray(hours)">
                      <div v-for="slot in hours" :key="slot">{{ slot }}</div>
                    </template>
                    <span v-else>{{ hours }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div>
              <h2 class="text-base font-bold text-teal-400 uppercase tracking-widest mb-4">Clinic Space</h2>
              <h3 class="text-3xl font-extrabold mb-8">Selected Photos</h3>
              <div v-if="galleryImages.length" class="grid grid-cols-3 gap-4">
                <div v-for="(img, idx) in galleryImages" 
                     :key="idx" 
                     class="aspect-square rounded-xl overflow-hidden bg-slate-800">
                  <img :src="img" 
                       :alt="`Gallery Image ${idx + 1}`"
                       class="w-full h-full object-cover hover:scale-110 transition-transform duration-500"
                       referrerpolicy="no-referrer"
                       loading="lazy"
                       decoding="async"
                       @error="(e: any) => e.target.parentElement.style.display = 'none'" />
                </div>
              </div>
              <div v-else class="p-12 rounded-3xl bg-slate-800 border border-dashed border-slate-700 flex flex-col items-center justify-center text-center">
                <UIcon name="i-lucide-image" class="size-12 text-slate-600 mb-4" />
                <p class="text-slate-400">Professional clinic environment dedicated to patient care.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-20 lg:py-32 scroll-mt-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5">
              <h2 class="text-base font-bold text-teal-600 uppercase tracking-widest mb-4">Visit Us</h2>
              <h3 class="text-3xl font-extrabold text-slate-900 mb-8">Location & Directions</h3>
              
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-teal-600" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Address</p>
                    <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                    <p class="text-slate-400 text-sm mt-1">Liaquat Market, Kala Board area</p>
                  </div>
                </div>

                <div class="flex items-start gap-4" v-if="b.phone">
                  <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-teal-600" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-lg font-semibold text-teal-700 hover:underline">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>

                <UButton 
                  :to="directionsUrl"
                  target="_blank"
                  size="xl"
                  class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl py-5 shadow-xl shadow-teal-600/10 flex justify-center gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  Start Navigation
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 h-[450px] rounded-3xl overflow-hidden border border-slate-100 shadow-inner bg-slate-100">
              <iframe
                v-if="b.lat && b.lng"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY&q=${b.lat},${b.lng}`.replace('REPLACE_WITH_API_KEY', '')"
                :title="`Map location of ${b.title}`"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-16 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-20 lg:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-5xl mx-auto">
            <div class="grid md:grid-cols-2 gap-16">
              <div>
                <h2 class="text-base font-bold text-teal-600 uppercase tracking-widest mb-4">Contact</h2>
                <h3 class="text-3xl font-extrabold text-slate-900 mb-6">Have a Question?</h3>
                <p class="text-lg text-slate-600 mb-10">Send us an enquiry and our team will get back to you, or call us directly for an immediate appointment.</p>
                
                <div class="space-y-6">
                  <a v-if="b.phone" :href="`tel:${b.phone}`" class="group flex items-center gap-4 p-4 rounded-2xl hover:bg-white hover:shadow-md transition-all">
                    <div class="size-10 rounded-full bg-teal-100 flex items-center justify-center text-teal-600 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                      <UIcon name="i-lucide-phone" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500">Call Now</p>
                      <p class="font-bold text-slate-900">{{ b.phone }}</p>
                    </div>
                  </a>
                  
                  <div class="group flex items-center gap-4 p-4 rounded-2xl bg-white/50">
                    <div class="size-10 rounded-full bg-teal-100 flex items-center justify-center text-teal-600">
                      <UIcon name="i-lucide-message-square" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500">In-Person Consultation</p>
                      <p class="font-bold text-slate-900">Walk-ins Welcome</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl shadow-slate-200/50 border border-slate-100">
                <form @submit.prevent="handleFormSubmit" class="space-y-5">
                  <div v-if="formStatus === 'success'" aria-live="polite" class="bg-teal-50 border border-teal-100 text-(--brand-ink) p-6 rounded-2xl text-center">
                    <UIcon name="i-lucide-check-circle" class="size-10 mb-4 mx-auto" />
                    <p class="font-bold text-lg mb-2">Message Prepared!</p>
                    <p class="text-sm mb-4">Your email application should have opened. If it did not, contact us directly at drqadeerdental@example.com.</p>
                    <UButton variant="ghost" size="sm" @click="formStatus = 'idle'" class="text-teal-600">Send another message</UButton>
                  </div>
                  
                  <div v-else class="space-y-5">
                    <div>
                      <label for="name" class="block text-sm font-bold text-slate-700 mb-1">Full Name *</label>
                      <input 
                        v-model="contactForm.name"
                        type="text" id="name" required maxlength="100" autocomplete="name"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500/20 focus:border-teal-500 outline-hidden transition-all" />
                    </div>
                    
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-1">Email Address *</label>
                      <input 
                        v-model="contactForm.email"
                        type="email" id="email" required maxlength="254" autocomplete="email"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500/20 focus:border-teal-500 outline-hidden transition-all" />
                    </div>

                    <div>
                      <label for="tel" class="block text-sm font-bold text-slate-700 mb-1">Phone Number (Optional)</label>
                      <input 
                        v-model="contactForm.phone"
                        type="tel" id="tel" maxlength="30" autocomplete="tel"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500/20 focus:border-teal-500 outline-hidden transition-all" />
                    </div>

                    <!-- Honeypot -->
                    <div class="sr-only" aria-hidden="true">
                      <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                    </div>

                    <div>
                      <label for="message" class="block text-sm font-bold text-slate-700 mb-1">Your Message *</label>
                      <textarea 
                        v-model="contactForm.message"
                        id="message" required rows="4" maxlength="2000"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500/20 focus:border-teal-500 outline-hidden transition-all resize-none"></textarea>
                    </div>

                    <div v-if="formError" class="text-red-600 text-sm font-medium" aria-live="assertive">
                      {{ formError }}
                    </div>

                    <button 
                      type="submit"
                      class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-teal-600/20 transition-all disabled:opacity-50 disabled:cursor-not-allowed">
                      Send Enquiry
                    </button>
                    <p class="text-center text-xs text-slate-400">This form opens your email app with your message ready to send.</p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 pt-20 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-tooth" class="size-8 text-teal-500" />
              <span class="text-2xl font-bold text-white">{{ b.title }}</span>
            </div>
            <p class="max-w-md mb-8">Serving the Karachi community with professional dentistry. Dedicated to high-quality patient care and lasting dental outcomes for over a decade.</p>
            <div class="flex items-center gap-4">
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="size-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-teal-600 hover:text-white transition-all">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a :href="directionsUrl" target="_blank" class="size-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-teal-600 hover:text-white transition-all">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Navigation</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Location', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="hover:text-teal-400 transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Visit</h4>
            <p class="text-sm mb-4 leading-relaxed">{{ b.address }}</p>
            <p class="text-sm text-teal-500 font-bold" v-if="b.phone">{{ b.phone }}</p>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 text-xs flex flex-col md:flex-row justify-between items-center gap-4">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span v-if="b.city">Clinic in {{ b.city }}</span>
            <span>Healthcare Services PK</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[calc(12px+env(safe-area-inset-bottom))] shadow-[0_-8px_30px_rgb(0,0,0,0.08)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          size="lg"
          class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl flex justify-center py-3.5">
          <UIcon name="i-lucide-phone-call" class="mr-2 size-5" />
          Call
        </UButton>
        <UButton 
          :to="directionsUrl"
          target="_blank"
          variant="outline"
          size="lg"
          class="border-slate-200 text-slate-700 hover:bg-slate-50 font-bold rounded-xl flex justify-center py-3.5">
          <UIcon name="i-lucide-map-pinned" class="mr-2 size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

/* Base styles for custom components if needed */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const businessName = computed(() => b.value?.title || 'Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Care')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in ${city.value}`,
  description: `Professional ${businessCategory.value} located in ${city.value}. Providing quality dental care services. Contact us today.`,
  ogTitle: `${businessName.value} | ${businessCategory.value} in ${city.value}`,
  ogDescription: `Professional ${businessCategory.value} located in ${city.value}. Providing quality dental care services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | ${businessCategory.value}`,
  twitterDescription: `Professional ${businessCategory.value} in ${city.value}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const mobileMenuOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

// Actions
const submitForm = () => {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) return

  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via website')}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  
  window.location.href = mailto
  status.value = 'success'
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="font-bold text-xl text-(--brand-ink)">{{ businessName }}</div>
        
        <nav class="hidden md:flex gap-8 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink)">{{ link.name }}</a>
          <UButton :to="`tel:${b?.phone}`" label="Call Now" color="blue" variant="solid" />
        </nav>

        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
    </header>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="fixed inset-0 z-50 bg-white p-4 md:hidden">
      <div class="flex justify-end"><UButton icon="i-lucide-x" variant="ghost" @click="mobileMenuOpen = false" /></div>
      <div class="flex flex-col gap-4 mt-8">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="mobileMenuOpen = false" class="text-lg font-bold">{{ link.name }}</a>
      </div>
    </div>

    <main id="main">
      <!-- Hero -->
      <section class="py-16 md:py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <UBadge v-if="b?.review_rating" variant="subtle" class="mb-4">
            <UIcon name="i-lucide-star" class="text-yellow-500" />
            {{ b.review_rating }} ({{ b.review_count }} reviews)
          </UBadge>
          <h1 class="text-4xl md:text-6xl font-extrabold text-(--brand-ink) mb-6 text-balance">{{ businessName }}</h1>
          <p class="text-lg md:text-xl text-gray-600 max-w-2xl mx-auto mb-10 text-pretty">Professional dental care services provided with precision and care in {{ city }}.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton :to="`tel:${b?.phone}`" label="Call Now" size="lg" variant="solid" />
            <UButton to="#contact" label="Send Enquiry" size="lg" variant="outline" />
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold mb-8">About Our Practice</h2>
        <p class="text-gray-600 text-lg leading-relaxed">
          Dr N Qadeer Dental Clinic offers a range of dental services in a professional environment. 
          We focus on providing consistent dental care for our patients.
        </p>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-16 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-10">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in (b?.user_reviews || []).slice(0, 6)" :key="rev.review_id" class="bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <p class="font-bold">{{ rev.Name }}</p>
                  <p class="text-sm text-gray-500">{{ rev.When }}</p>
                </div>
              </div>
              <p class="text-gray-600 line-clamp-4">{{ rev.text_original || rev.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-8">Opening Hours</h2>
          <div class="space-y-2">
            <div v-for="(times, day) in b?.open_hours" :key="day" class="flex justify-between border-b py-2">
              <span class="font-medium">{{ day }}</span>
              <span class="text-gray-600">{{ times.join(', ') }}</span>
            </div>
          </div>
        </div>
        <div>
          <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
          <p class="text-gray-600 mb-4">{{ b?.address }}</p>
          <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude}`" target="_blank" label="Get Directions" icon="i-lucide-map-pin" />
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-10">Get in Touch</h2>
          <div class="grid md:grid-cols-2 gap-12">
            <div class="space-y-6">
              <p class="text-gray-600">Have questions about our services or need to schedule an appointment? Fill out the form or call us directly.</p>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</div>
            </div>
            
            <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
              <input type="hidden" name="website" tabindex="-1" v-model="form.website" aria-hidden="true" />
              <div class="space-y-4">
                <div>
                  <label class="block text-sm font-medium mb-1">Name</label>
                  <input v-model="form.name" required class="w-full p-2 border rounded" />
                </div>
                <div>
                  <label class="block text-sm font-medium mb-1">Email</label>
                  <input v-model="form.email" type="email" required class="w-full p-2 border rounded" />
                </div>
                <div>
                  <label class="block text-sm font-medium mb-1">Message</label>
                  <textarea v-model="form.message" required class="w-full p-2 border rounded h-32" />
                </div>
                <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
                <UButton type="submit" label="Open Email App" variant="solid" />
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-12 text-center text-sm text-gray-500">
      &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-2 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" label="Call" class="flex-1 justify-center" />
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude}`" icon="i-lucide-map-pin" label="Map" class="flex-1 justify-center" variant="outline" />
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>

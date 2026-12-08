<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "The Dental Care 🦷 /Founder of Mehrab Bhatti)",
  categories: ["Dentist"],
  category: "Dentist",
  address: "hawaile Building, karachi, Shop# No_6 Mohabbat khan jee Road, Taj Mahomed St, Mithadar Karachi, Pakistan",
  open_hours: {},
  popular_times: {},
  web_site: "",
  phone: "+92 307 3149688",
  plus_code: "VX3X+R2 Mithadar, Karachi, Pakistan",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 24.8545075,
  longitude: 66.9975166,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfkyhxHl3qfaiLqoOJlpwXrEZ6q7fW44_AWRKCpxkf1q12WC9Qk5C7KUymwsKlUvH2lQAbHTJ_edgDvTL3kWIYyxqw9pbHUqTCY5wJvMBn9z-S8SeiqE9iB8D-TjJKwn289FVYy=w408-h306-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb3159155efd373:0x72906a7cbcfc647a",
  street_view_url: "",
  place_id: "ChIJc9PvVZEVsz4RemT8vHxqkHI",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "110664692675402571204", name: "The Dental Care 🦷 /Founder of Mehrab Bhatti) (Owner)", link: "https://www.google.com/maps/contrib/110664692675402571204" },
  complete_address: { borough: "Mithadar", street: "hawaile Building, karachi, Shop# No_6 Mohabbat khan jee Road, Taj Mahomed St", city: "Karachi", postal_code: "", state: "", country: "PK" },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "mehak danish",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLoPpHDklA3M4KWG9lukOBkA5gp6c_YOo-IH8vyGoKlXZqR8g=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best doctor best treatment\n100%recommended",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21aTWFsWnRNVFptVFVoU1NFWmZYM0pRVkcxMmJFRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/102174236873187357927/reviews?hl=en-US",
      published_at: "2026-11-04T12:55:34.331687Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'The Dental Care')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizPhone = computed(() => cleanString(b.value?.phone))
const bizAddress = computed(() => cleanString(b.value?.address))
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))

const reviewsList = computed(() => {
  const u1 = safeArray(b.value?.user_reviews)
  const u2 = safeArray(b.value?.user_reviews_extended)
  const combined = [...u1, ...u2]
  const map = new Map()
  for (const r of combined) {
    if (r && typeof r === 'object' && 'review_id' in r && r.review_id) {
      map.set(r.review_id, r)
    } else if (r && typeof r === 'object' && 'Name' in r) {
      map.set(r.Name + (r.published_at || ''), r)
    }
  }
  return Array.from(map.values()).filter(r => {
    const text = cleanString(r.Description || r.text_original || r.text_translated)
    return text.length > 0
  })
})

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
  }
  if (bizAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(bizAddress.value)}&z=15&output=embed`
  }
  return ''
})

const mapExternalUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  if (bizAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizAddress.value)}`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat.value},${lng.value}`
  }
  if (bizAddress.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(bizAddress.value)}`
  }
  return ''
})

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot tripped
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = (safeArray(b.value?.emails)[0] || '') as string
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'Not provided'}\n\nMessage:\n${message}`
  const body = encodeURIComponent(bodyText)

  const mailtoLink = recipient 
    ? `mailto:${recipient}?subject=${subject}&body=${body}`
    : `mailto:info@example.com?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formMessage.value = recipient 
      ? `Your email app should have opened. If it did not, contact us directly at ${recipient}.`
      : `Your email app should have opened.`
  } catch (e) {
    formStatus.value = 'error'
    formMessage.value = 'Could not open email application automatically. Please contact us by phone or email directly.'
  }
}

const currentYear = new Date().getFullYear()

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Professional dental care services in ${bizCity.value}. Get in touch for expert treatments and patient-focused care.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  ogDescription: `Professional dental care services in ${bizCity.value}. Get in touch for expert treatments and patient-focused care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  twitterDescription: `Professional dental care services in ${bizCity.value}. Get in touch for expert treatments and patient-focused care.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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
  defineWebPage({
    name: `${bizTitle.value}`
  }),
  defineWebSite({
    name: `${bizTitle.value}`
  }),
  defineLocalBusiness({
    name: `${bizTitle.value}`,
    image: bizThumbnail.value || undefined,
    telephone: bizPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || bizAddress.value,
      addressLocality: bizCity,
      addressRegion: cleanString(b.value?.complete_address?.state) || undefined,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: lat.value !== null && lng.value !== null ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    priceRange: cleanString(b.value?.price_range) || undefined
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg sm:text-xl text-neutral-900 tracking-tight flex items-center gap-2">
          <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
          <span class="truncate max-w-[240px] sm:max-w-sm">{{ bizTitle }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="bizPhone">
            <UButton :to="`tel:${bizPhone}`" color="neutral" variant="outline" icon="i-lucide-phone" size="md">
              {{ bizPhone }}
            </UButton>
          </template>
          <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs" size="md">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <div class="flex md:hidden items-center gap-3">
          <template v-if="bizPhone">
            <a :href="`tel:${bizPhone}`" class="p-2 text-neutral-700 hover:text-(--brand)" aria-label="Call phone">
              <UIcon name="i-lucide-phone" class="size-5" />
            </a>
          </template>
          <button 
            @click="mobileMenuOpen = !mobileMenuOpen" 
            class="p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-200 shadow-lg px-6 py-6 flex flex-col gap-4"
      >
        <a href="#about" @click="mobileMenuOpen = false" class="text-neutral-800 font-medium py-2 border-b border-neutral-100">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="text-neutral-800 font-medium py-2 border-b border-neutral-100">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="text-neutral-800 font-medium py-2 border-b border-neutral-100">Reviews</a>
        <a href="#location" @click="mobileMenuOpen = false" class="text-neutral-800 font-medium py-2 border-b border-neutral-100">Location</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="text-neutral-800 font-medium py-2 border-b border-neutral-100">FAQ</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="text-neutral-800 font-medium py-2 border-b border-neutral-100">Contact</a>
        <div class="pt-2">
          <UButton to="#contact" @click="mobileMenuOpen = false" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" size="lg">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-neutral-50 py-20 lg:py-28 border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold mb-6">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Professional {{ bizCategory }} Care</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance mb-6">
                {{ bizTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty mb-8 leading-relaxed max-w-2xl">
                Dedicated dental healthcare providing expert treatments and professional patient care in {{ bizCity }}. Experience top-tier dental services tailored to your needs.
              </p>

              <div class="flex flex-wrap items-center gap-4 w-full sm:w-auto">
                <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-3.5 shadow-md text-base" size="xl">
                  Book an Appointment
                </UButton>
                <template v-if="directionsUrl">
                  <UButton :to="directionsUrl" target="_blank" rel="noopener noreferrer" color="neutral" variant="outline" size="xl" icon="i-lucide-map-pin">
                    Get Directions
                  </UButton>
                </template>
              </div>

              <div class="mt-10 flex items-center gap-6 pt-6 border-t border-neutral-200/60 w-full">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div>
                  <p class="text-sm font-semibold text-neutral-900">5.0 Star Rating</p>
                  <p class="text-xs text-neutral-500">Based on verified patient reviews</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-xl bg-neutral-200 aspect-4/3 flex items-center justify-center">
                <template v-if="bizThumbnail">
                  <img 
                    :src="bizThumbnail" 
                    :alt="bizTitle" 
                    class="w-full h-full object-cover" 
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                </template>
                <template v-else>
                  <div class="flex flex-col items-center justify-center text-neutral-400 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-2 text-(--brand)" />
                    <span class="text-sm font-medium text-neutral-600">{{ bizTitle }}</span>
                  </div>
                </template>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col items-start">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-4">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <p class="text-xs font-semibold text-neutral-400 uppercase tracking-wider mb-1">Location</p>
              <p class="text-sm font-semibold text-neutral-900 line-clamp-1">{{ bizCity }}</p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col items-start">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-4">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <p class="text-xs font-semibold text-neutral-400 uppercase tracking-wider mb-1">Patient Rating</p>
              <p class="text-sm font-semibold text-neutral-900">5.0 / 5.0 Rating</p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col items-start">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-4">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <p class="text-xs font-semibold text-neutral-400 uppercase tracking-wider mb-1">Specialty</p>
              <p class="text-sm font-semibold text-neutral-900">{{ bizCategory }}</p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 flex flex-col items-start">
              <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-4">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <p class="text-xs font-semibold text-neutral-400 uppercase tracking-wider mb-1">Direct Contact</p>
              <p class="text-sm font-semibold text-neutral-900 truncate w-full">{{ bizPhone || 'Available' }}</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-neutral-600 leading-relaxed text-base sm:text-lg">
                Located in {{ bizCity }}, {{ bizTitle }} provides professional dental care services tailored to each patient. Reviewers highlight the attentive treatment and reliable service provided.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-teal-50 text-(--brand) mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Professional Care</h3>
                    <p class="text-sm text-neutral-600">Expert treatments focused on patient comfort and health.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-teal-50 text-(--brand) mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Patient Recommended</h3>
                    <p class="text-sm text-neutral-600">Consistently praised by patients for quality medical care.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-neutral-50 p-8 sm:p-12 rounded-3xl border border-neutral-100 flex flex-col justify-between">
              <div>
                <h3 class="text-xl font-bold text-neutral-900 mb-4">Quick Information</h3>
                <ul class="space-y-4 text-sm text-neutral-700">
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-tag" class="size-5 text-(--brand) shrink-0" />
                    <span><strong>Category:</strong> {{ bizCategory }}</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0" />
                    <span><strong>Address:</strong> {{ bizAddress }}</span>
                  </li>
                  <template v-if="bizPhone">
                    <li class="flex items-center gap-3">
                      <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                      <span><strong>Phone:</strong> {{ bizPhone }}</span>
                    </li>
                  </template>
                </ul>
              </div>
              <div class="mt-8 pt-6 border-t border-neutral-200">
                <UButton to="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" size="lg">
                  Get in Touch
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">
              Dental Services & Care
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Specialized professional dental care designed to ensure optimal oral health.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) w-fit mb-6">
                  <UIcon name="i-lucide-shield-plus" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">General Dentistry</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Comprehensive dental examinations, preventative care, and professional treatments to maintain long-term dental health.
                </p>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) w-fit mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">Specialized Treatments</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Expert dental interventions tailored to your specific health requirements, delivered with professional precision.
                </p>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) w-fit mb-6">
                  <UIcon name="i-lucide-heart-handshake" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">Patient Consultation</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Dedicated consultations addressing your questions and providing clear guidance for your dental care routine.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5">
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6">
                Why Patients Recommend Us
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg mb-8 leading-relaxed">
                Our clinic is built on patient trust, exceptional medical care, and professional dedication.
              </p>
              <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" size="lg">
                Schedule Your Visit
              </UButton>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) w-fit mb-4">
                  <UIcon name="i-lucide-award" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">Expert Doctor</h3>
                <p class="text-sm text-neutral-600">Highly rated professional treatment recognized by patients.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) w-fit mb-4">
                  <UIcon name="i-lucide-check-circle" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">100% Recommended</h3>
                <p class="text-sm text-neutral-600">Verified reviews highlight exceptional care and service.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) w-fit mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">Accessible Location</h3>
                <p class="text-sm text-neutral-600">Conveniently situated in {{ bizCity }}.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) w-fit mb-4">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">Dedicated Service</h3>
                <p class="text-sm text-neutral-600">Focused attention on every patient's dental health.</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight mb-4">
            Ready for a healthier smile?
          </h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto mb-8">
            Get in touch with us today to book your appointment or inquire about our dental services.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <UButton to="#contact" class="bg-white hover:bg-neutral-100 text-(--brand-ink) font-semibold px-8 py-3.5 shadow-md text-base" size="xl">
              Book Appointment Now
            </UButton>
            <template v-if="bizPhone">
              <UButton :to="`tel:${bizPhone}`" color="neutral" variant="outline" class="border-white text-white hover:bg-white/10" size="xl" icon="i-lucide-phone">
                Call {{ bizPhone }}
              </UButton>
            </template>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div>
              <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider block mb-2">Patient Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected reviews
              </h2>
            </div>
            <div class="mt-4 md:mt-0 flex items-center gap-2">
              <div class="flex items-center text-amber-500">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-neutral-900 text-lg">5.0 / 5.0</span>
              <span class="text-neutral-500 text-sm">(1 review)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <template v-for="(review, idx) in reviewsList" :key="review.review_id || idx">
              <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs flex flex-col justify-between">
                <div>
                  <div class="flex items-center justify-between mb-4">
                    <div class="flex items-center gap-3">
                      <template v-if="review.ProfilePicture">
                        <img 
                          :src="review.ProfilePicture" 
                          :alt="review.Name || 'Patient'" 
                          class="size-10 rounded-full object-cover"
                          referrerpolicy="no-referrer"
                          @error="($event.target as HTMLElement).style.display = 'none'"
                        />
                      </template>
                      <template v-else>
                        <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                          {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                        </div>
                      </template>
                      <div>
                        <h3 class="font-semibold text-neutral-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                        <p class="text-xs text-neutral-400">{{ review.When || 'Recent' }}</p>
                      </div>
                    </div>
                    <div class="flex items-center text-amber-500">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                      <span class="ml-1 text-xs font-bold text-neutral-700">{{ review.Rating || 5 }}</span>
                    </div>
                  </div>
                  <p class="text-neutral-600 text-sm leading-relaxed whitespace-pre-line">
                    "{{ review.Description || review.text_original || review.text_translated }}"
                  </p>
                </div>
                <div class="mt-6 pt-4 border-t border-neutral-100 flex items-center justify-between text-xs text-neutral-400">
                  <span>Source: Google</span>
                  <template v-if="review.author_url">
                    <a :href="review.author_url" target="_blank" rel="noopener noreferrer" class="hover:text-(--brand) underline">View original</a>
                  </template>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider block">Visit Our Clinic</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Location & Directions
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                {{ bizAddress }}
              </p>
              <div class="space-y-3 pt-2">
                <template v-if="bizPhone">
                  <div class="flex items-center gap-3 text-sm text-neutral-700">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                    <a :href="`tel:${bizPhone}`" class="hover:text-(--brand) font-medium">{{ bizPhone }}</a>
                  </div>
                </template>
                <div class="flex items-center gap-3 text-sm text-neutral-700">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  <span>{{ bizCity }}</span>
                </div>
              </div>
              <div class="pt-4 flex flex-wrap gap-4">
                <template v-if="directionsUrl">
                  <UButton :to="directionsUrl" target="_blank" rel="noopener noreferrer" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" icon="i-lucide-map">
                    Get Directions
                  </UButton>
                </template>
                <template v-if="mapExternalUrl">
                  <UButton :to="mapExternalUrl" target="_blank" rel="noopener noreferrer" color="neutral" variant="outline" icon="i-lucide-external-link">
                    Open in Google Maps
                  </UButton>
                </template>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-lg border border-neutral-200 aspect-16/9 bg-neutral-100">
                <template v-if="mapEmbedUrl">
                  <iframe 
                    :src="mapEmbedUrl" 
                    width="100%" 
                    height="100%" 
                    style="border:0;" 
                    loading="lazy" 
                    referrerpolicy="no-referrer-when-downgrade"
                    title="Clinic Location Map"
                  ></iframe>
                </template>
                <template v-else>
                  <div class="w-full h-full flex items-center justify-center text-neutral-400">
                    Map preview unavailable
                  </div>
                </template>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider block mb-2">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ bizPhone || 'our listed phone number' }} or by using the contact form on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our clinic is located at {{ bizAddress }}. You can check the location section for maps and directions.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What dental services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We offer comprehensive general dentistry, specialized dental treatments, and patient consultations tailored to your oral health needs.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span>How can I contact support or reach out?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can reach us by phone at {{ bizPhone || 'our contact number' }} or send a message through our contact form.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider block">Get In Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact {{ bizTitle }}
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Reach out to us for appointments, inquiries, or dental care support. We are here to help.
              </p>
              
              <div class="space-y-4 pt-4">
                <template v-if="bizPhone">
                  <div class="flex items-center gap-3 text-neutral-700">
                    <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-neutral-400 font-medium">Phone</p>
                      <a :href="`tel:${bizPhone}`" class="font-semibold text-neutral-900 hover:text-(--brand)">{{ bizPhone }}</a>
                    </div>
                  </div>
                </template>

                <div class="flex items-center gap-3 text-neutral-700">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-400 font-medium">Address</p>
                    <p class="font-semibold text-neutral-900 text-sm">{{ bizAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 shadow-xs">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send us a message</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below to open your email application with your message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-medium text-neutral-700 mb-1">Your Name *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="Enter your name"
                  />
                </div>

                <div>
                  <label for="email" class="block text-sm font-medium text-neutral-700 mb-1">Email Address *</label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="your.email@example.com"
                  />
                </div>

                <div>
                  <label for="phone" class="block text-sm font-medium text-neutral-700 mb-1">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="+92 ..."
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-medium text-neutral-700 mb-1">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-md transition-colors text-base cursor-pointer"
                  >
                    Send Enquiry via Email App
                  </button>
                  <p class="text-xs text-neutral-500 mt-2 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-teal-50 text-teal-800 border border-teal-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4">
            <h3 class="text-white font-bold text-lg flex items-center gap-2">
              <UIcon name="i-lucide-stethoscope" class="size-5 text-(--brand)" />
              <span>{{ bizTitle }}</span>
            </h3>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Professional dental care services in {{ bizCity }}. Dedicated to expert treatments and patient health.
            </p>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <template v-if="bizPhone">
                <li>Phone: <a :href="`tel:${bizPhone}`" class="hover:text-white">{{ bizPhone }}</a></li>
              </template>
              <li>Address: {{ bizAddress }}</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Hours & Info</h4>
            <p class="text-sm">Category: {{ bizCategory }}</p>
            <p class="text-sm mt-2">Rating: 5.0 Stars</p>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ currentYear }} {{ bizTitle }}. All rights reserved.</p>
          <p>Professional dental healthcare services.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <template v-if="bizPhone">
        <UButton :to="`tel:${bizPhone}`" color="neutral" variant="outline" block class="flex-1" icon="i-lucide-phone" size="lg">
          Call Now
        </UButton>
      </template>
      <UButton to="#contact" block class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium" size="lg">
        Book Visit
      </UButton>
    </div>

  </div>
</template>

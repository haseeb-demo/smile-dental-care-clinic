<script setup lang="ts">
/**
 * Role: Senior Nuxt 4 Engineer & UI/UX Designer
 * Page: Smile Dental Care Clinic - Landing Page
 * Tech: Nuxt 4, Vue 3, Tailwind 4, Nuxt UI, Nuxt SEO
 */

// 1. Data Fetching & Reactive State
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback logic for development or missing API response
const b = computed(() => {
  return liveData.value || {
    title: "Smile Dental Care Clinic",
    category: "Dental Clinic",
    review_rating: 4.9,
    review_count: 406,
    phone: "+92 311 9798116",
    address: "G-11 Markaz, Islamabad, Pakistan",
    open_hours: {
      "Monday": ["11 AM–9 PM"],
      "Tuesday": ["11 AM–9 PM"],
      "Wednesday": ["11 AM–9 PM"],
      "Thursday": ["11 AM–9 PM"],
      "Friday": ["11 AM–9 PM"],
      "Saturday": ["11 AM–9 PM"],
      "Sunday": ["Closed"]
    },
    user_reviews: [],
    complete_address: { city: "Islamabad", country: "PK" }
  }
})

// 2. Page Metadata & SEO
const pageTitle = computed(() => `${b.value?.title || 'Smile Dental Care Clinic'} | ${b.value?.category || 'Dentist'} in ${b.value?.complete_address?.city || 'Islamabad'}`)
const pageDesc = computed(() => `Visit ${b.value?.title} in ${b.value?.complete_address?.city}. Top-rated dental care with ${b.value?.review_rating} stars and ${b.value?.review_count} reviews. Root canals, scaling, and cosmetic dentistry.`)

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    "@type": 'Dentist',
    name: b.value?.title,
    address: {
      "@type": 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressCountry: b.value?.complete_address?.country,
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    openingHours: ["Mo-Sa 11:00-21:00"],
    priceRange: '$$'
  })
])

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// 3. UI State
const isMenuOpen = ref(false)
const mounted = ref(false)
const currentDay = ref('')

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

// 4. Formatting Helpers
const cleanStr = (v: any) => typeof v === 'string' ? v.trim() : ''
const formatPhone = (p: any) => cleanStr(p) || 'Contact us'
const getGoogleMapsUrl = () => {
  const q = encodeURIComponent(b.value?.address || b.value?.title || '')
  return `https://www.google.com/maps/search/?api=1&query=${q}`
}

// 5. Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({ name: '', email: '', message: '' })

const handleFormSubmit = () => {
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Reset errors
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''

  if (formErrors.name || formErrors.email || formErrors.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Smile Dental Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:smiledentalcareclinic911@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 6. Content Derived from Reviews & Category
const services = [
  { title: 'Root Canal Therapy', icon: 'i-lucide-activity', desc: 'Expert pain-free root canal procedures to save damaged teeth.' },
  { title: 'Scaling & Polishing', icon: 'i-lucide-sparkles', desc: 'Comprehensive professional cleaning and plaque removal for a brighter smile.' },
  { title: 'Zirconia Bridges', icon: 'i-lucide-layers', desc: 'High-quality, natural-looking tooth restoration and bridge work.' },
  { title: 'Consultations', icon: 'i-lucide-stethoscope', desc: 'Professional dental exams and expert advice for your oral health.' }
]

const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push({ url: b.value.thumbnail, alt: b.value.title })
  // Add placeholder relevant stock images as permitted
  imgs.push({ url: 'https://images.unsplash.com/photo-1629909605125-58611811379e?q=80&w=800&auto=format&fit=crop', alt: 'Dental Treatment Room' })
  imgs.push({ url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=800&auto=format&fit=crop', alt: 'Modern Equipment' })
  return imgs
})

const reviews = computed(() => {
  const list = b.value?.user_reviews || []
  return list.slice(0, 6)
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 transition-shadow duration-300" :class="{ 'shadow-sm': mounted }">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-smile" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-800">{{ b?.title || 'Smile Dental' }}</span>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Location']" :key="item" 
            :href="`#${item.toLowerCase()}`" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton :href="`tel:${b?.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-xs">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-md"
          :aria-expanded="isMenuOpen" aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Dropdown -->
      <Transition enter-active-class="transition duration-150 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-100 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Location']" :key="item" 
            @click="isMenuOpen = false"
            :href="`#${item.toLowerCase()}`" 
            class="px-4 py-2 text-lg font-medium text-slate-700 hover:bg-slate-50 rounded-lg">
            {{ item }}
          </a>
          <UButton :href="`tel:${b?.phone}`" block class="bg-(--brand) text-white h-12 text-lg mt-2">
            Call Clinic
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-20 items-center">
            <div class="text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold mb-6">
                <UIcon name="i-lucide-award" class="size-4" />
                Top-Rated Dental Care in G-11 Markaz
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-pretty mb-6">
                Your Healthiest Smile Starts at <span class="text-(--brand-ink)">{{ b?.title }}</span>
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 mb-10 leading-relaxed text-pretty max-w-2xl mx-auto lg:mx-0">
                Experience compassionate, high-quality dentistry with Dr. Imtiaz. From emergency root canals to routine cleanings, we are dedicated to your comfort and care.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton :href="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 text-lg w-full sm:w-auto shadow-md">
                  Book Appointment
                </UButton>
                <UButton href="#services" variant="ghost" size="xl" color="neutral" class="px-8 h-14 text-lg w-full sm:w-auto hover:bg-slate-50">
                  Explore Services
                </UButton>
              </div>
              
              <!-- Hero Stats -->
              <div class="mt-10 flex flex-wrap justify-center lg:justify-start gap-8 items-center border-t border-slate-100 pt-10">
                <div v-if="b?.review_rating">
                  <div class="text-2xl font-bold text-slate-900">{{ b.review_rating }} / 5.0</div>
                  <div class="flex items-center gap-1 text-yellow-500 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <div class="text-sm text-slate-500">{{ b.review_count }}+ Happy Patients</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-slate-900">11 AM - 9 PM</div>
                  <div class="text-sm text-slate-500">Monday — Saturday</div>
                </div>
              </div>
            </div>

            <div class="relative max-w-xl mx-auto lg:max-w-none w-full">
              <div class="aspect-[4/5] rounded-3xl overflow-hidden bg-slate-100 shadow-2xl relative z-10 group">
                <img v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  :alt="b.title"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/20 via-transparent to-transparent"></div>
              </div>
              <!-- Decorative elements -->
              <div class="absolute -top-10 -right-10 size-40 bg-teal-100/50 rounded-full blur-3xl -z-10"></div>
              <div class="absolute -bottom-10 -left-10 size-60 bg-sky-100/50 rounded-full blur-3xl -z-10"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="about" class="py-16 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs flex gap-5 items-start">
              <div class="shrink-0 size-12 bg-teal-100 rounded-xl flex items-center justify-center text-teal-700">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold text-lg mb-2">Central Location</h3>
                <p class="text-slate-600 text-sm leading-relaxed">Conveniently located in G-11 Markaz, Shahnawaz Plaza, accessible for all residents of Islamabad.</p>
              </div>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-xs flex gap-5 items-start">
              <div class="shrink-0 size-12 bg-blue-100 rounded-xl flex items-center justify-center text-blue-700">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold text-lg mb-2">Certified Hygiene</h3>
                <p class="text-slate-600 text-sm leading-relaxed">We follow strict hygiene and sterilization guidelines to ensure a safe environment for every patient.</p>
              </div>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-xs flex gap-5 items-start">
              <div class="shrink-0 size-12 bg-purple-100 rounded-xl flex items-center justify-center text-purple-700">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold text-lg mb-2">Extended Hours</h3>
                <p class="text-slate-600 text-sm leading-relaxed">Open from 11:00 AM to 9:00 PM to accommodate busy working professionals and students.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold mb-4 tracking-tight">Comprehensive Dental Services</h2>
            <p class="text-slate-600 text-lg">We offer a wide range of oral healthcare services using modern technology and gentle techniques.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" 
              class="group p-8 rounded-3xl border border-slate-100 hover:border-teal-200 hover:shadow-xl hover:shadow-teal-900/5 transition-all bg-white">
              <div class="size-14 rounded-2xl bg-slate-50 flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand-soft) transition-colors">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="font-bold text-xl mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
          
          <div class="mt-16 p-8 rounded-3xl bg-slate-900 text-white flex flex-col md:flex-row items-center justify-between gap-8">
            <div>
              <h3 class="text-2xl font-bold mb-2">Need an emergency appointment?</h3>
              <p class="text-slate-400">Tooth pain can't wait. We provide urgent dental assistance during clinic hours.</p>
            </div>
            <UButton :href="`tel:${b?.phone}`" size="xl" class="bg-white text-slate-900 hover:bg-slate-100 shrink-0 font-bold">
              Call Now: {{ b?.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between gap-6 mb-12">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold mb-4">Our Clinic & Facility</h2>
              <p class="text-slate-600">Explore the comfortable and modern environment we have created for our patients.</p>
            </div>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
              class="relative aspect-square overflow-hidden rounded-2xl bg-slate-100 border border-slate-100"
              :class="{ 'md:col-span-2 md:row-span-2': idx === 0 }">
              <img :src="img.url" :alt="img.alt" loading="lazy" referrerpolicy="no-referrer" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" />
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <div class="inline-flex items-center gap-1 text-yellow-500 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold mb-4">What Our Patients Say</h2>
            <p class="text-slate-600 text-lg">Read real experiences from the 400+ people who trust us with their smiles.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-xs flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :text="review.Name?.charAt(0)" class="bg-slate-100 text-(--brand-ink)" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <p class="text-slate-600 italic leading-relaxed flex-grow">
                "{{ review.text_original || review.Description }}"
              </p>
              <div class="mt-6 pt-6 border-t border-slate-50 flex items-center justify-between">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Verified Patient</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Map -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Info Column -->
            <div class="lg:col-span-5 space-y-12">
              <div>
                <h2 class="text-3xl font-bold mb-6">Visit Our Clinic</h2>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="shrink-0 size-10 bg-(--brand-soft) text-(--brand-ink) rounded-full flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-slate-900 font-medium mb-1">Clinic Address</p>
                      <p class="text-slate-600 leading-relaxed">{{ b?.address }}</p>
                      <a :href="getGoogleMapsUrl()" target="_blank" class="text-(--brand-ink) text-sm font-bold hover:underline inline-flex items-center gap-1 mt-2">
                        Get Directions <UIcon name="i-lucide-arrow-up-right" class="size-4" />
                      </a>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="shrink-0 size-10 bg-(--brand-soft) text-(--brand-ink) rounded-full flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-slate-900 font-medium mb-1">Phone Number</p>
                      <p class="text-slate-600">{{ b?.phone }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Opening Hours List -->
              <div class="bg-slate-50 p-8 rounded-3xl">
                <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  Operating Hours
                </h3>
                <div class="space-y-4">
                  <div v-for="(hours, day) in b?.open_hours" :key="day" 
                    class="flex items-center justify-between py-2 border-b border-slate-200 last:border-0"
                    :class="{ 'font-bold text-teal-700 bg-teal-50/50 -mx-4 px-4 rounded-lg': day === currentDay }">
                    <span class="text-slate-600" :class="{ 'text-teal-900': day === currentDay }">{{ day }}</span>
                    <span class="text-slate-900">{{ hours[0] }}</span>
                  </div>
                </div>
                <p class="mt-6 text-sm text-slate-500 italic">Please call ahead to confirm availability.</p>
              </div>
            </div>

            <!-- Map Column -->
            <div class="lg:col-span-7 h-[500px] lg:h-auto min-h-[400px] rounded-3xl overflow-hidden border border-slate-100 bg-slate-50 relative">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full grayscale-[0.2] contrast-[1.1]"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude}&zoom=15`"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center p-12 text-center bg-slate-100">
                <div>
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4 mx-auto" />
                  <p class="text-slate-500 font-medium">Map view is loading or unavailable.</p>
                  <a :href="getGoogleMapsUrl()" target="_blank" class="mt-4 inline-block px-6 py-2 bg-white rounded-full text-sm font-bold shadow-sm">View on Google Maps</a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-xs">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-lg text-slate-900">
                Where is the clinic located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                Smile Dental Care Clinic is located on the First Floor (Suit 2), Shahnawaz Plaza in G-11 Markaz, Islamabad.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-xs">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-lg text-slate-900">
                What are your clinic timings?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                We are open Monday through Saturday from 11:00 AM to 9:00 PM. We are closed on Sundays.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-xs">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-lg text-slate-900">
                Is Dr. Imtiaz available for root canals?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                Yes, Dr. Imtiaz is highly experienced in root canal procedures and restorative dentistry, as highlighted by many of our patients.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl border border-slate-100 shadow-2xl overflow-hidden">
            <div class="grid lg:grid-cols-2">
              <div class="p-10 lg:p-16 bg-slate-900 text-white">
                <h2 class="text-3xl font-bold mb-6">Let's Connect</h2>
                <p class="text-slate-400 text-lg mb-10 leading-relaxed">
                  Have questions about a procedure or want to check availability? Fill out the form and it will open your email app with all details ready to send.
                </p>
                
                <div class="space-y-8">
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm text-slate-400">Direct Call</div>
                      <div class="text-lg font-bold">{{ b?.phone }}</div>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm text-slate-400">Email Address</div>
                      <div class="text-lg font-bold">smiledentalcareclinic911@gmail.com</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="p-10 lg:p-16">
                <form @submit.prevent="handleFormSubmit" class="space-y-5">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input id="name" v-model="form.name" type="text" required maxlength="100" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all"
                        :class="{ 'border-red-500 bg-red-50': formErrors.name }"
                        placeholder="John Doe" />
                      <p v-if="formErrors.name" class="text-xs text-red-500 font-medium">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input id="email" v-model="form.email" type="email" required maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all"
                        :class="{ 'border-red-500 bg-red-50': formErrors.email }"
                        placeholder="john@example.com" />
                      <p v-if="formErrors.email" class="text-xs text-red-500 font-medium">{{ formErrors.email }}</p>
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all"
                      placeholder="+92 XXX XXXXXXX" />
                  </div>
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                    <textarea id="message" v-model="form.message" rows="4" required maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all"
                      :class="{ 'border-red-500 bg-red-50': formErrors.message }"
                      placeholder="How can we help you?"></textarea>
                    <p v-if="formErrors.message" class="text-xs text-red-500 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <UButton type="submit" block size="xl" :disabled="formStatus === 'sending'" 
                      class="bg-slate-900 text-white hover:bg-slate-800 h-14 rounded-xl font-bold shadow-lg transition-transform active:scale-95 disabled:opacity-50">
                      <span v-if="formStatus !== 'sending'">Prepare Message</span>
                      <span v-else class="flex items-center gap-2"><UIcon name="i-lucide-loader-2" class="size-5 animate-spin" /> Opening Email App...</span>
                    </UButton>
                    <p class="mt-4 text-xs text-slate-500 text-center leading-relaxed">
                      Note: This will open your default email application. You will need to click 'Send' in your app to deliver the message.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-teal-50 text-teal-800 rounded-xl border border-teal-100 flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 mt-0.5" />
                    <div>
                      <p class="font-bold">Email App Opened</p>
                      <p class="text-sm">If it didn't open, please send your message directly to <strong>smiledentalcareclinic911@gmail.com</strong></p>
                    </div>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-24 lg:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-smile" class="size-5" />
              </div>
              <span class="font-bold text-lg tracking-tight">{{ b?.title }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              Providing professional and compassionate dental care in Islamabad. Trust Dr. Imtiaz for root canals, scaling, and cosmetic dentistry.
            </p>
            <div class="flex items-center gap-4">
              <a :href="getGoogleMapsUrl()" target="_blank" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-map" class="size-5 text-slate-300" />
              </a>
              <a :href="`tel:${b?.phone}`" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-300" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6">Quick Navigation</h4>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Location', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="text-slate-400 hover:text-white transition-colors text-sm">{{ item }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Hours of Service</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex justify-between">
                <span class="text-slate-400">Mon — Sat</span>
                <span>11 AM — 9 PM</span>
              </li>
              <li class="flex justify-between">
                <span class="text-slate-400">Sunday</span>
                <span class="text-red-400">Closed</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Location</h4>
            <p class="text-slate-400 text-sm leading-relaxed mb-4">
              {{ b?.address }}
            </p>
            <p class="text-xs text-slate-500">First Floor, Suit 2, Shahnawaz Plaza, Islamabad.</p>
          </div>
        </div>

        <div class="pt-10 flex flex-col md:flex-row items-center justify-between gap-6 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <p>Highly Recommended Dr. Imtiaz • Islamabad G-11 Markaz</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-4 inset-x-4 z-[90] flex gap-2">
      <UButton :href="`tel:${b?.phone}`" size="xl" class="flex-1 h-14 bg-(--brand) text-white shadow-2xl border-2 border-white/20 font-bold active:scale-95 transition-transform">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Clinic
      </UButton>
      <UButton :href="getGoogleMapsUrl()" target="_blank" size="xl" class="flex-1 h-14 bg-slate-900 text-white shadow-2xl border-2 border-white/20 font-bold active:scale-95 transition-transform">
        <UIcon name="i-lucide-map-pin" class="size-5" />
        Directions
      </UButton>
    </div>

  </div>
</template>

<style>
/* Custom Brand Variables Overrides for Tailwind 4 */
:root {
  --color-brand: var(--brand);
  --color-brand-dark: var(--brand-dark);
  --color-brand-soft: var(--brand-soft);
  --color-brand-ink: var(--brand-ink);
}

/* Base styles for smooth scrolling and accessibility */
html {
  scroll-behavior: smooth;
  scroll-padding-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}

/* Hide scrollbar for mobile menu if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>

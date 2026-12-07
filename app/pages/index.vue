<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineWebPage, 
  defineWebSite, 
  defineLocalBusiness,
  defineOgImage,
  definePageMeta
} from '#imports'

/**
 * 1. CONFIGURATION & META
 */
definePageMeta({
  colorMode: 'light'
})

// Fetch data from local API provided by prompt
const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalization Helpers
const cleanStr = (v: any) => typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : ''
const isPhone = (v: any) => v && /^\+?[\d\s-]{7,20}$/.test(v)
const safeArr = <T>(v: any): T[] => Array.isArray(v) ? v : []

// Core Computed Data
const businessName = computed(() => cleanStr(b.value?.title) || 'Smile Dental Care Clinic')
const category = computed(() => cleanStr(b.value?.category) || 'Dental Clinic')
const rating = computed(() => Number(b.value?.review_rating) || 0)
const reviewCount = computed(() => Number(b.value?.review_count) || 0)
const phone = computed(() => cleanStr(b.value?.phone))
const address = computed(() => cleanStr(b.value?.address))
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Islamabad')

// SEO
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}`,
  description: `Experience professional dental care at ${businessName.value}. Led by Dr. Imtiaz, offering root canals, scaling, and zirconia bridges in ${city.value}. ${reviewCount.value}+ satisfied patients.`,
  ogTitle: `${businessName.value} - Best ${category.value} in Islamabad`,
  ogDescription: `Trusted dental treatments including Scaling, Root Canal, and Braces. Highly rated ${rating.value}/5 clinic in G-11 Markaz.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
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

// Schema.org
useSchemaOrg([
  defineWebPage(),
  defineWebSite({
    name: businessName.value
  }),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: city.value,
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: phone.value,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[0] : '00:00',
      closes: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[1] : '00:00'
    }))
  })
])

/**
 * 2. STATE & INTERACTIVITY
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navigation = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Contact', href: '#contact' }
]

// Reviews Logic
const reviews = computed(() => {
  const list = safeArr<any>(b.value?.user_reviews)
  return list.filter(r => cleanStr(r.Description || r.text_original)).slice(0, 6)
})

// Form Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleForm = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'N/A'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'smiledentalclinicg11@gmail.com'
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

// Maps Helper
const mapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-sky-100 selection:text-sky-900"
    :style="{
      '--brand': '#0ea5e9',
      '--brand-dark': '#0284c7',
      '--brand-soft': '#f0f9ff',
      '--brand-ink': '#0369a1'
    }">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- 1. Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-xl bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-smile" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-8">
          <a v-for="item in navigation" :key="item.name" :href="item.href" 
             class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ item.name }}
          </a>
          <UButton :to="phone ? `tel:${phone}` : '#contact'" color="sky" variant="solid" class="rounded-full px-6 font-semibold shadow-xs">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="inline-flex items-center justify-center rounded-md p-2 text-slate-600 md:hidden"
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition enter-active-class="transition duration-150 ease-out" enter-from-class="translate-x-full" enter-to-class="translate-x-0"
                  leave-active-class="transition duration-150 ease-in" leave-from-class="translate-x-0" leave-to-class="translate-x-full">
        <div v-if="isMenuOpen" id="mobile-menu" class="fixed inset-0 z-50 bg-white md:hidden">
          <div class="flex items-center justify-between p-4 border-b border-slate-100">
            <span class="font-bold text-slate-900">{{ businessName }}</span>
            <button @click="isMenuOpen = false" class="p-2 text-slate-600"><UIcon name="i-lucide-x" class="size-6" /></button>
          </div>
          <div class="space-y-1 px-4 py-6">
            <a v-for="item in navigation" :key="item.name" :href="item.href" @click="isMenuOpen = false"
               class="block rounded-lg px-4 py-3 text-lg font-medium text-slate-700 hover:bg-slate-50">
              {{ item.name }}
            </a>
          </div>
          <div class="absolute bottom-8 left-0 w-full px-6">
            <UButton block :to="phone ? `tel:${phone}` : '#contact'" size="xl" color="sky" class="rounded-xl shadow-md">
              Call Now
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- 2. Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="text-center lg:text-left">
              <UBadge color="sky" variant="soft" class="mb-6 rounded-full px-4 py-1.5 font-semibold text-sm">
                Trusted by 400+ Patients
              </UBadge>
              <h1 class="text-pretty text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                Your Healthier, Brighter <span class="text-(--brand-ink)">Smile Starts Here</span>
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600 max-w-2xl mx-auto lg:mx-0">
                Experience world-class dental care in the heart of Islamabad. From routine cleanings to advanced root canals and bridges, Dr. Imtiaz and our team prioritize your comfort and dental health.
              </p>
              <div class="mt-10 flex flex-wrap items-center justify-center gap-4 lg:justify-start">
                <UButton size="xl" :to="phone ? `tel:${phone}` : '#contact'" color="sky" class="rounded-full px-8 shadow-lg shadow-sky-100 hover:scale-105 transition-transform font-bold">
                  Book Your Visit
                </UButton>
                <UButton size="xl" variant="ghost" to="#services" color="neutral" class="rounded-full px-8 text-slate-700 font-semibold">
                  View Our Services
                </UButton>
              </div>
              <div v-if="rating" class="mt-10 flex items-center justify-center gap-4 lg:justify-start">
                <div class="flex gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-slate-500">
                  <span class="font-bold text-slate-900">{{ rating }} / 5</span> 
                  on Google Reviews
                </span>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-4/3 overflow-hidden rounded-3xl bg-slate-200 shadow-2xl">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop'" 
                  :alt="businessName"
                  class="size-full object-cover"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.src = 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?q=80&w=1200&auto=format&fit=crop'"
                />
              </div>
              <!-- Floating Stats Card -->
              <div class="absolute -bottom-6 -left-6 hidden rounded-2xl bg-white p-6 shadow-xl md:block border border-slate-100">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-emerald-50 text-emerald-600">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-900">Sterilized & Safe</div>
                    <div class="text-xs text-slate-500">Strict Hygiene Guidelines</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Highlights Bar -->
      <div class="bg-white py-12 border-y border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">400+</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">Verified Reviews</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">4.9</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">Average Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">G-11</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">Markaz, Islamabad</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">6 Days</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">Weekly Availability</div>
            </div>
          </div>
        </div>
      </div>

      <!-- 4. About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Meet Dr. Imtiaz & Our Team</h2>
              <p class="mt-6 text-lg leading-relaxed text-slate-600">
                At Smile Dental Care Clinic, we believe dental visits should be painless and reassuring. Dr. Imtiaz is highly skilled and takes the time to explain every procedure clearly, ensuring you are comfortable from start to finish.
              </p>
              <div class="mt-10 space-y-4">
                <div v-for="feat in ['Professional Zirconia Bridge Treatment', 'Expert Emergency Root Canals', 'Painless Scaling & Polishing', 'Strict Hygiene & Sterilization']" :key="feat" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-500 shrink-0" />
                  <span class="font-medium text-slate-700">{{ feat }}</span>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="aspect-square overflow-hidden rounded-2xl bg-slate-100">
                <img src="https://images.unsplash.com/photo-1576091160550-2173dba999ef?q=80&w=600&auto=format&fit=crop" alt="Clinical Precision" class="size-full object-cover grayscale-20 hover:grayscale-0 transition-all duration-500" />
              </div>
              <div class="mt-8 aspect-square overflow-hidden rounded-2xl bg-slate-100">
                <img src="https://images.unsplash.com/photo-1598256989800-fe5f95da9787?q=80&w=600&auto=format&fit=crop" alt="Modern Equipment" class="size-full object-cover grayscale-20 hover:grayscale-0 transition-all duration-500" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Comprehensive Dental Solutions</h2>
            <p class="mt-4 text-slate-600">Personalized treatments using the latest dental technology to ensure long-lasting results.</p>
          </div>
          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in [
              { name: 'Root Canal Therapy', desc: 'Expert treatment for damaged tooth pulp, handled with care to minimize discomfort.', icon: 'i-lucide-activity' },
              { name: 'Zirconia Bridges', desc: 'Strong, natural-looking bridges to restore your smile and bite confidence.', icon: 'i-lucide-shield' },
              { name: 'Scaling & Polishing', desc: 'Professional cleaning to remove plaque and tartar for a fresh, healthy mouth.', icon: 'i-lucide-sparkles' },
              { name: 'Dental Bridges', desc: 'Reliable tooth replacement options to restore function and aesthetics.', icon: 'i-lucide-layers' },
              { name: 'Consultations', desc: 'Detailed oral exams and expert guidance for your long-term dental health.', icon: 'i-lucide-clipboard-list' },
              { name: 'Emergency Care', desc: 'Prompt assistance for toothaches and urgent dental needs.', icon: 'i-lucide-alarm-clock' }
            ]" :key="service.name" class="rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md border border-slate-100 group">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-slate-900">{{ service.name }}</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Reviews Section -->
      <section id="reviews" v-if="reviews.length > 0" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-8 md:flex-row mb-16">
            <div class="max-w-xl text-center md:text-left">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Loved by Islamabad</h2>
              <p class="mt-4 text-slate-600">Dr. Imtiaz is highly recommended for his expertise, care, and professional handling of complex cases.</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl bg-slate-50 px-8 py-6 border border-slate-100">
              <div class="text-4xl font-black text-slate-900">4.9</div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div>
                <div class="flex gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-sm font-medium text-slate-500">400+ Google Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in reviews" :key="review.review_id" class="flex flex-col rounded-2xl border border-slate-100 bg-white p-6 shadow-sm">
              <div class="flex items-center gap-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900 line-clamp-1">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <div class="mt-4 flex gap-0.5 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
              </div>
              <blockquote class="mt-4 text-sm leading-relaxed text-slate-600 grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 bg-slate-900 py-24 text-white overflow-hidden relative">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute -top-24 -right-24 size-96 rounded-full bg-sky-500 blur-3xl"></div>
          <div class="absolute -bottom-24 -left-24 size-96 rounded-full bg-blue-500 blur-3xl"></div>
        </div>
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Available When You Need Us</h2>
              <p class="mt-4 text-slate-400 text-lg">We provide flexible hours including evening appointments to accommodate your busy schedule.</p>
              <div class="mt-12 flex gap-4">
                <UButton size="xl" :to="phone ? `tel:${phone}` : '#contact'" color="sky" class="px-8 font-bold rounded-xl shadow-lg shadow-sky-950/50">
                  Call to Schedule
                </UButton>
              </div>
            </div>
            <div class="rounded-3xl bg-white/5 p-8 backdrop-blur-sm border border-white/10 shadow-2xl">
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex items-center justify-between border-b border-white/10 pb-4 last:border-0 last:pb-0"
                     :class="{ 'text-sky-400 font-bold': todayDay === day }">
                  <span class="flex items-center gap-2">
                    <span v-if="todayDay === day" class="size-2 rounded-full bg-sky-400 animate-pulse"></span>
                    {{ day }}
                  </span>
                  <span v-if="Array.isArray(hours) && hours[0] !== 'Closed'" class="text-right">{{ hours[0] }}</span>
                  <span v-else class="text-slate-500 uppercase text-xs tracking-widest font-black">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 8. Contact & Location Section -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Get in Touch</h2>
              <p class="mt-4 text-slate-600">Have a question or want to book a consultation? Reach out and we'll respond as soon as possible.</p>
              
              <div class="mt-12 space-y-8">
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-slate-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Our Clinic</h3>
                    <p class="mt-1 text-slate-600 leading-relaxed">{{ address }}</p>
                    <a :href="mapsUrl" target="_blank" rel="noopener" class="mt-2 inline-block text-sm font-bold text-(--brand-ink) hover:underline">Get Directions &rarr;</a>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-slate-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone Support</h3>
                    <p class="mt-1 text-slate-600">{{ phone }}</p>
                    <a :href="`tel:${phone}`" class="mt-2 inline-block text-sm font-bold text-(--brand-ink) hover:underline">Call Us Now &rarr;</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-slate-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Email Address</h3>
                    <p class="mt-1 text-slate-600">smiledentalclinicg11@gmail.com</p>
                  </div>
                </div>
              </div>

              <!-- Map Embed Placeholder -->
              <div class="mt-12 overflow-hidden rounded-2xl bg-slate-100 shadow-inner h-64 relative border border-slate-200">
                <iframe
                  v-if="b?.latitude"
                  class="size-full grayscale contrast-125 opacity-80"
                  frameborder="0" 
                  scrolling="no" 
                  marginheight="0" 
                  marginwidth="0" 
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                  loading="lazy"
                ></iframe>
                <div v-else class="flex items-center justify-center size-full text-slate-400">
                  <UIcon name="i-lucide-map" class="size-12 opacity-20" />
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="rounded-3xl bg-white p-8 shadow-xl border border-slate-100 lg:p-12">
              <div v-if="formStatus === 'success'" class="text-center py-12" aria-live="polite">
                <div class="mx-auto flex size-16 items-center justify-center rounded-full bg-emerald-50 text-emerald-500">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="mt-6 text-2xl font-bold text-slate-900">Message Prepared!</h3>
                <p class="mt-4 text-slate-600">Your email application should have opened with your message. Please click "Send" in your email app.</p>
                <UButton @click="formStatus = 'idle'" class="mt-8 px-8 font-bold" color="sky" variant="ghost">Back to Form</UButton>
              </div>

              <form v-else @submit.prevent="handleForm" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" class="sr-only" tabindex="-1" aria-hidden="true" autocomplete="off" />
                
                <div class="grid gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input id="name" v-model="form.name" required type="text" maxlength="100" 
                           class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254"
                           class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                         class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                            class="w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all resize-none"></textarea>
                </div>

                <UButton type="submit" block size="xl" color="sky" class="rounded-xl font-bold py-4 shadow-lg shadow-sky-100">
                  Send Enquiry
                </UButton>
                <p class="text-center text-xs text-slate-400">This form opens your email app with your message ready to send.</p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-100 pt-16 pb-32 md:pb-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-2 lg:col-span-1">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-smile" class="size-6 text-(--brand-ink)" />
              <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
            </div>
            <p class="mt-4 text-sm leading-relaxed text-slate-500">
              Islamabad's trusted choice for painless, professional, and hygiene-focused dental care. Led by Dr. Imtiaz.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900">Navigation</h4>
            <ul class="mt-4 space-y-2">
              <li v-for="item in navigation" :key="item.name">
                <a :href="item.href" class="text-sm text-slate-500 hover:text-(--brand-ink)">{{ item.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900">Contact Info</h4>
            <ul class="mt-4 space-y-4">
              <li class="flex gap-3 text-sm text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-slate-300" />
                {{ address }}
              </li>
              <li v-if="phone" class="flex gap-3 text-sm text-slate-500">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-slate-300" />
                {{ phone }}
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900">Ratings</h4>
            <div class="mt-4">
              <div class="flex gap-1 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="mt-2 text-sm text-slate-500 font-medium">4.9/5 based on {{ reviewCount }} reviews.</p>
            </div>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-100 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-slate-400">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a v-if="phone" :href="`tel:${phone}`" class="text-slate-400 hover:text-(--brand-ink)"><UIcon name="i-lucide-phone" class="size-5" /></a>
            <a :href="mapsUrl" target="_blank" rel="noopener" class="text-slate-400 hover:text-(--brand-ink)"><UIcon name="i-lucide-map" class="size-5" /></a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 z-40 w-full bg-white/95 px-4 py-3 shadow-2xl backdrop-blur-md md:hidden border-t border-slate-100 pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-3">
        <UButton v-if="phone" block :to="`tel:${phone}`" color="sky" size="xl" class="grow font-bold rounded-xl">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton block :to="mapsUrl" variant="outline" color="neutral" size="xl" class="grow font-bold rounded-xl bg-white">
          <UIcon name="i-lucide-map-pin" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth brand transitions */
.text-brand-ink { color: var(--brand-ink); }
.bg-brand { background-color: var(--brand); }
.bg-brand-soft { background-color: var(--brand-soft); }

/* Hide scrollbar for clean UI */
.no-scrollbar::-webkit-scrollbar { display: none; }
.no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
</style>

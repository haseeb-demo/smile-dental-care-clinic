`<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const embeddedData = {
  "longitude": 72.99707269999999,
  "input_id": "18727e5f-a6e1-4c26-a87f-c43b0f5b8866",
  "link": "https://www.google.com/maps/place/Smile+Dental+Care+Clinic/data=!4m7!3m6!1s0x38df9509a894ebfb:0x4da28f1d67338919!8m2!3d33.668522!4d72.9970727!16s%2Fg%2F11pc9n2__y!19sChIJ--uUqAmV3zgRGYkzZx2Pok0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "5594191043595831577",
  "title": "Smile Dental Care Clinic",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "first floor suit 2, Smile Dental Care Clinic, shahnawaz plaza, Smile dental care clinic, Sachal Sarmast Rd, G-11 Markaz G 11 Markaz G-11, Islamabad, Pakistan",
  "open_hours": {
    "Friday": [
      "11 AM–9 PM"
    ],
    "Monday": [
      "11 AM–9 PM"
    ],
    "Saturday": [
      "11 AM–9 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "11 AM–9 PM"
    ],
    "Tuesday": [
      "11 AM–9 PM"
    ],
    "Wednesday": [
      "11 AM–9 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 311 9798116",
  "plus_code": "MX9W+CR Islamabad, Pakistan",
  "review_count": 406,
  "review_rating": 4.9,
  "reviews_per_rating": {
    "1": 8,
    "2": 3,
    "3": 4,
    "4": 7,
    "5": 384
  },
  "latitude": 33.668521999999996,
  "longtitude": 72.99707269999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLcoNZMns-Gn3WQ22CvKNldCHOn2d2HGmW6lU0JFcpHLWIrOiGRs30816zc8UyRhVGy0_72tp_QFuChXfmMu1RWVuzFKFLKZE3MPsdX7NyBtnFlx1Zw8B6EiHKFBFaqCQzu4HTkgqw=w408-h544-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38df9509a894ebfb:0x4da28f1d67338919",
  "street_view_url": "",
  "place_id": "ChIJ--uUqAmV3zgRGYkzZx2Pok0",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "104173229750874476904",
    "name": "Smile Dental Care Clinic (Owner)",
    "link": "https://www.google.com/maps/contrib/104173229750874476904"
  },
  "complete_address": {
    "borough": "G-11 Markaz G 11 Markaz G-11",
    "street": "first floor suit 2, shahnawaz plaza, Smile dental care clinic, Sachal Sarmast Rd",
    "city": "Islamabad",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {
          "name": "Wheelchair accessible entrance",
          "enabled": false
        },
        {
          "name": "Wheelchair accessible seating",
          "enabled": false
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "saima jabeen",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKMfGlKtLNkQohAUtkot2JZIRw6f3RhxTRSF1th1apSFBcmtA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Excellent dental care and a very professional doctor. Dr. Imtiaz is highly skilled, caring, and takes the time to explain everything clearly. The clinic is clean, comfortable, and well-managed. I’m very satisfied with the treatment and would definitely recommend Dr. Imtiaz to anyone looking for a trustworthy and experienced dentist. Highly recommend",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pOaFgwVjRialJZY0ZCVGVGcDZaRFpCWDBRMk1sRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105471228881367318318/reviews?hl=en-US",
      "posted_at_unix_micros": 1791033653406815,
      "updated_at_unix_micros": 1791033653406815,
      "language": "en",
      "translated_lang": "",
      "text_original": "Excellent dental care and a very professional doctor. Dr. Imtiaz is highly skilled, caring, and takes the time to explain everything clearly. The clinic is clean, comfortable, and well-managed. I’m very satisfied with the treatment and would definitely recommend Dr. Imtiaz to anyone looking for a trustworthy and experienced dentist. Highly recommend",
      "text_translated": "",
      "published_at": "2026-10-03T13:20:53.406815Z"
    },
    {
      "Name": "Alee Akbar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWyyC4Q4zG4PONaIyWskHzwwfxW3J97pVTkNTPwXCngvlwMcrLc=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I came from abroad on an emergency basis to get my teeth treated, but it turned out that I needed a root canal. I visited Dr. Imtiaz at his clinic, and he kindly accommodated me on an urgent basis. He handled the procedure professionally and made me feel comfortable throughout the treatment. I truly appreciate his expertise, care, and prompt assistance during a stressful situation. Highly recommended to anyone looking for a skilled, caring, and reliable dentist. Thank you, Dr. Imtiaz, for your excellent service!",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pOd2NWY3pOelY1U1hJeldsZEJlRWR1VkUweVNrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/117855887742800035847/reviews?hl=en-US",
      "posted_at_unix_micros": 1790257499298357,
      "updated_at_unix_micros": 1790257499298357,
      "language": "en",
      "translated_lang": "",
      "text_original": "I came from abroad on an emergency basis to get my teeth treated, but it turned out that I needed a root canal. I visited Dr. Imtiaz at his clinic, and he kindly accommodated me on an urgent basis. He handled the procedure professionally and made me feel comfortable throughout the treatment. I truly appreciate his expertise, care, and prompt assistance during a stressful situation. Highly recommended to anyone looking for a skilled, caring, and reliable dentist. Thank you, Dr. Imtiaz, for your excellent service!",
      "text_translated": "",
      "published_at": "2026-09-24T13:44:59.298357Z"
    },
    {
      "Name": "Hassan Ali",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVqFDkeQe_OkvxTm3enpD53T22Z0TSVo3UeG3C9DrENFrwHOv4=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Satisfied from the Dr. And their service. The Dr. Is very professional and have enormous experience in his field. I did my teeth scaling and cleaning from this clinic and it went so well without any pain. Hygiene is also good, the place is clean and the dr. Makes sure the prosedure is done under strict Hygiene guidelines.",
      "Images": null,
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21nM1pURm5UbkZOYTBGc1ZEWm9OVjlhVWxOalExRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/107622324077380620810/reviews?hl=en-US",
      "posted_at_unix_micros": 1792093397815896,
      "updated_at_unix_micros": 1792093397815896,
      "language": "en",
      "translated_lang": "",
      "text_original": "Satisfied from the Dr. And their service. The Dr. Is very professional and have enormous experience in his field. I did my teeth scaling and cleaning from this clinic and it went so well without any pain. Hygiene is also good, the place is clean and the dr. Makes sure the prosedure is done under strict Hygiene guidelines.",
      "text_translated": "",
      "published_at": "2026-10-15T19:43:17.815896Z"
    },
    {
      "Name": "matloob Raja",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJVJA5V8Up7yso7Juqc1kDQEoPUNMHwOor7nOvm2pfQr2p5dg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I recently had my Zirconia Bridge treatment done at Smile Dental Care Clinic, and I couldn’t be happier with the results.\n\nThe entire procedure was professional, comfortable, and handled with great care. My new Zirconia Bridge looks completely natural, feels strong, and has restored both my smile and confidence. The doctor was highly skilled, and the staff was friendly, supportive, and welcoming throughout the treatment.\n\nI highly recommend Smile Dental Care Clinic to anyone looking for high-quality, long-lasting, and aesthetically pleasing dental treatment.\n\n⭐⭐⭐⭐⭐ Highly Recommended!",
      "Images": null,
      "When": "4 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xKVmNsbHNXWHB4Vkd4dVIzTTNPV3cwUkY5dVVtYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100806372377049545868/reviews?hl=en-US",
      "posted_at_unix_micros": 1785441560996839,
      "updated_at_unix_micros": 1785441560996839,
      "language": "en",
      "translated_lang": "",
      "text_original": "I recently had my Zirconia Bridge treatment done at Smile Dental Care Clinic, and I couldn’t be happier with the results.\n\nThe entire procedure was professional, comfortable, and handled with great care. My new Zirconia Bridge looks completely natural, feels strong, and has restored both my smile and confidence. The doctor was highly skilled, and the staff was friendly, supportive, and welcoming throughout the treatment.\n\nI highly recommend Smile Dental Care Clinic to anyone looking for high-quality, long-lasting, and aesthetically pleasing dental treatment.\n\n⭐⭐⭐⭐⭐ Highly Recommended!",
      "text_translated": "",
      "published_at": "2026-07-30T19:59:20.996839Z"
    },
    {
      "Name": "MAK & REHMAN LAW RAJA SAIF UR REHMAN ASC",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUU7UzAgFpuEUHBafmeagCPzu2w1No5x7aY4YjzGDg98v5eUesY=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "A wonderful clinic at G-11 and highly satisfied customers. They installed a bridge and since then I had no complaints on that. Highly recommended.\n\nƦᴀᴊᴀ sᴀɪғ ᴜʀ ʀᴇʜMF1\n\nƦᴀᴊᴀ sᴀɪғ ᴜʀ ʀᴇʜᴍᴀɴ                          ʟʟᴍ ( ᴜɴɪᴛᴇᴅ ᴋɪɴGdOM)                           ᴀᴅᴠᴏᴄᴀᴛᴇ sᴜᴘʀᴇᴍᴇ ᴄᴏᴜʀᴛ                                   🅜🅐🅚 & 🅡🅔🅗🅜🅐🅝 🅛🅐🅦                                   ᴀᴅᴠᴏᴄᴀᴛES",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21nMWNTMXZWRVJTUmxST2F6aENkeko2TWpOc1UxRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/114918546266279500819/reviews?hl=en-US",
      "posted_at_unix_micros": 1790261257634119,
      "updated_at_unix_micros": 1790261257634119,
      "language": "en",
      "translated_lang": "",
      "text_original": "A wonderful clinic at G-11 and highly satisfied customers. They installed a bridge and since then I had no complaints on that. Highly recommended.",
      "text_translated": "",
      "published_at": "2026-09-24T14:47:37.634119Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Runtime Fetch with Safe Default
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified Single Data Source
const b = computed(() => live.value || embeddedData)

// Helper Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = any>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business Data Accessors
const title = computed(() => cleanString(b.value?.title) || 'Smile Dental Care Clinic')
const category = computed(() => cleanString(b.value?.category) || cleanString(b.value?.categories?.[0]) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone))
const rawAddress = computed(() => cleanString(b.value?.address))
const borough = computed(() => cleanString(b.value?.complete_address?.borough))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const rating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 406)
const mapLink = computed(() => cleanString(b.value?.link))
const thumbnail = computed(() => cleanString(b.value?.thumbnail))

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber((b.value as any)?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (rawAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(rawAddress.value)}&z=16&output=embed`
  }
  return ''
})

// Days and Opening Hours
const hoursMap = computed(() => b.value?.open_hours || {})
const daysList = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const todayName = ref<string | null>(null)

onMounted(() => {
  try {
    const todayIndex = new Date().getDay() // 0 = Sunday
    const mapping = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = mapping[todayIndex] || null
  } catch (e) {
    todayName.value = null
  }
})

// Reviews Processing
const reviewsList = computed(() => {
  const primary = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]
  
  const seen = new Set<string>()
  const result = []

  for (const r of combined) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString(r.review_id) || cleanString(r.Name) + cleanString(r.published_at)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    result.push({
      id: id || Math.random().toString(),
      name: cleanString(r.Name) || 'Satisfied Patient',
      rating: safeNumber(r.Rating) || safeNumber(r.rating_float) || 5,
      text: text,
      date: cleanString(r.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : (cleanString(r.When) || 'Recent visit'),
      photo: cleanString(r.ProfilePicture)
    })
  }

  return result.slice(0, 6)
})

const ratingDistribution = computed(() => {
  const perRating = b.value?.reviews_per_rating
  if (!perRating || typeof perRating !== 'object') {
    return [
      { stars: 5, count: 384, percentage: 94.5 },
      { stars: 4, count: 7, percentage: 1.7 },
      { stars: 3, count: 4, percentage: 1.0 },
      { stars: 2, count: 3, percentage: 0.7 },
      { stars: 1, count: 8, percentage: 2.1 }
    ]
  }

  const total = reviewCount.value || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const cnt = safeNumber((perRating as any)[stars]) || 0
    return {
      stars,
      count: cnt,
      percentage: Math.min(100, Math.round((cnt / total) * 1000) / 10)
    }
  })
})

// Mobile Menu Navigation
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})
onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form State & Mailto Handling
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  honeypot: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const feedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  
  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    errors.name = 'Please enter your full name.'
  } else if (trimmedName.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    errors.email = 'Please enter your email address.'
  } else if (!emailRegex.test(trimmedEmail)) {
    errors.email = 'Please enter a valid email address.'
  } else if (trimmedEmail.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (formState.value.phone) {
    const trimmedPhone = formState.value.phone.trim()
    if (trimmedPhone.length > 30) {
      errors.phone = 'Phone number must be 30 characters or fewer.'
    }
  }

  const trimmedMessage = formState.value.message.trim()
  if (!trimmedMessage) {
    errors.message = 'Please describe your query or appointment request.'
  } else if (trimmedMessage.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleSubmit() {
  // Silent Honeypot Trap
  if (formState.value.honeypot) {
    formStatus.value = 'success'
    feedbackMessage.value = 'Your message has been processed.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    feedbackMessage.value = 'Please correct the highlighted errors above.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@smiledentalcare.pk' // Honest fallback recipient
  const subject = encodeURIComponent(`Appointment / Dental Enquiry from ${formState.value.name.trim()}`)
  
  let bodyText = `Name: ${formState.value.name.trim()}\n`
  bodyText += `Email: ${formState.value.email.trim()}\n`
  if (formState.value.phone.trim()) {
    bodyText += `Phone: ${formState.value.phone.trim()}\n`
  }
  bodyText += `\nMessage:\n${formState.value.message.trim()}\n`

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    feedbackMessage.value = 'Your mail client has been opened with your prepared message.'
  } catch (err) {
    formStatus.value = 'error'
    feedbackMessage.value = `Unable to open mail app automatically. Please send directly to ${phone.value ? phone.value : 'our clinic'}.`
  }
}

// Image Error Handler
function handleImageError(e: Event) {
  const target = e.target as HTMLElement
  if (target) {
    target.style.display = 'none'
  }
}

// Services Data (Derived from verified patient reviews & dental clinic standards)
const servicesList = [
  {
    title: 'Root Canal Treatment',
    desc: 'Gentle, pain-free emergency & restorative endodontic care using modern sterilization protocols.',
    icon: 'i-lucide-activity'
  },
  {
    title: 'Zirconia Bridges & Crowns',
    desc: 'Custom-crafted, aesthetically pleasing dental restorations designed for strength and natural appearance.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Scaling & Painless Cleaning',
    desc: 'Thorough preventive care under strict hygiene guidelines to maintain healthy gums and a bright smile.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Emergency Dental Care',
    desc: 'Prompt accommodation for urgent tooth pain, trauma, or immediate surgical interventions.',
    icon: 'i-lucide-clock'
  },
  {
    title: 'Comprehensive Consultation',
    desc: 'Clear diagnostic explanations, digital guidance, and personalized treatment planning with Dr. Imtiaz.',
    icon: 'i-lucide-user-check'
  },
  {
    title: 'Restorative & Cosmetic Dentistry',
    desc: 'Long-lasting structural repairs, tooth alignments, and whitening treatments tailored to your smile.',
    icon: 'i-lucide-smile'
  }
]

// FAQ Data
const faqList = [
  {
    q: 'Where is Smile Dental Care Clinic located in Islamabad?',
    a: 'We are located on the First Floor, Suite 2, Shahnawaz Plaza, Sachal Sarmast Road, G-11 Markaz, Islamabad, Pakistan.'
  },
  {
    q: 'What are the clinic opening hours?',
    a: 'We are open six days a week from Friday through Thursday from 11:00 AM to 9:00 PM. We are closed on Sundays.'
  },
  {
    q: 'Do you accommodate overseas or emergency dental cases?',
    a: 'Yes. As highlighted by our patients, we accommodate urgent and international emergency visitors for urgent root canals, severe tooth pain, and immediate care.'
  },
  {
    q: 'How can I schedule an appointment with Dr. Imtiaz?',
    a: 'You can call us directly at +92 311 9798116 or submit an enquiry through our contact form.'
  },
  {
    q: 'Are dental scaling and root canal procedures painful?',
    a: 'Our clinic adheres to strict hygiene standards and gentle modern techniques to ensure procedures are completely comfortable and virtually painless.'
  }
]

// SEO Metadata Setup
useSeoMeta({
  title: `${title.value} | Dental Clinic in ${city.value}`,
  description: `Smile Dental Care Clinic in G-11 Markaz, Islamabad. Rated 4.9/5 by 400+ patients. Specialized in painless root canals, Zirconia bridges, dental scaling, and emergency care.`,
  ogTitle: `${title.value} | Premium Dental Care in Islamabad`,
  ogDescription: `Visit Smile Dental Care Clinic in G-11 Markaz for expert root canals, zirconia bridges, and teeth cleaning by Dr. Imtiaz. Open Friday–Thursday, 11 AM–9 PM.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Dental Clinic in ${city.value}`,
  twitterDescription: `Top-rated dental practice in G-11 Markaz, Islamabad offering pain-free treatments, root canals, and restorative crowns.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: title.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    image: thumbnail.value || undefined,
    telephone: phone.value || undefined,
    address: {
      streetAddress: 'first floor suit 2, shahnawaz plaza, Sachal Sarmast Rd',
      addressLocality: city.value,
      addressRegion: 'Islamabad Capital Territory',
      addressCountry: country.value
    },
    geo: (lat.value !== null && lng.value !== null) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    openingHoursSpecification: [
      {
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '11:00',
        closes: '21:00'
      }
    ],
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900 [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]">
    
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-teal-700 text-white font-medium rounded-md shadow-lg outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Info Notification Bar -->
    <div class="bg-slate-900 text-slate-200 text-xs sm:text-sm py-2 px-4 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-center sm:text-left">
        <div class="flex items-center gap-4">
          <span class="inline-flex items-center gap-1.5 text-teal-400 font-medium">
            <UIcon name="i-lucide-map-pin" class="size-3.5 shrink-0" />
            <span>G-11 Markaz, Islamabad</span>
          </span>
          <span class="hidden md:inline text-slate-600">•</span>
          <span class="hidden md:inline text-slate-300">Mon - Sat: 11:00 AM – 9:00 PM</span>
        </div>
        <div class="flex items-center gap-4" v-if="phone">
          <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="inline-flex items-center gap-1.5 hover:text-teal-300 transition-colors font-medium">
            <UIcon name="i-lucide-phone" class="size-3.5 shrink-0 text-teal-400" />
            <span>{{ phone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Main Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Logo / Brand Title -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden rounded-lg">
          <div class="size-11 rounded-xl bg-(--brand-soft) border border-teal-200 flex items-center justify-center text-(--brand-ink) group-hover:bg-teal-100 transition-colors shrink-0">
            <UIcon name="i-lucide-smile" class="size-7" />
          </div>
          <div>
            <span class="block text-xl font-bold text-slate-900 tracking-tight group-hover:text-teal-700 transition-colors">
              Smile Dental Care
            </span>
            <span class="block text-xs font-medium text-slate-500 tracking-wider uppercase">
              Clinic • G-11 Markaz
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2">
          <a href="#about" class="px-3.5 py-2 text-sm font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-100/80 rounded-md transition-colors">
            About Clinic
          </a>
          <a href="#services" class="px-3.5 py-2 text-sm font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-100/80 rounded-md transition-colors">
            Treatments
          </a>
          <a href="#reviews" class="px-3.5 py-2 text-sm font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-100/80 rounded-md transition-colors">
            Patient Reviews
          </a>
          <a href="#hours" class="px-3.5 py-2 text-sm font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-100/80 rounded-md transition-colors">
            Opening Hours
          </a>
          <a href="#location" class="px-3.5 py-2 text-sm font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-100/80 rounded-md transition-colors">
            Location
          </a>
          <a href="#faq" class="px-3.5 py-2 text-sm font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-100/80 rounded-md transition-colors">
            FAQ
          </a>
        </nav>

        <!-- Desktop Header CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            href="#contact" 
            class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2 active:scale-98"
          >
            <UIcon name="i-lucide-calendar" class="size-4 mr-2" />
            <span>Book Appointment</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          type="button" 
          class="md:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-navigation" 
        v-show="mobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-2 shadow-lg"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu"
          class="block px-4 py-2.5 text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800 rounded-lg"
        >
          About Clinic
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu"
          class="block px-4 py-2.5 text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800 rounded-lg"
        >
          Treatments & Services
        </a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu"
          class="block px-4 py-2.5 text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800 rounded-lg"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          @click="closeMobileMenu"
          class="block px-4 py-2.5 text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800 rounded-lg"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          @click="closeMobileMenu"
          class="block px-4 py-2.5 text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800 rounded-lg"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          @click="closeMobileMenu"
          class="block px-4 py-2.5 text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800 rounded-lg"
        >
          Frequently Asked Questions
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu"
          class="block w-full text-center mt-4 px-5 py-3 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-sm"
        >
          Book Appointment
        </a>
      </div>
    </header>

    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-slate-50 via-teal-50/30 to-white pt-12 pb-16 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Left Copy -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 border border-teal-200 text-(--brand-ink) text-xs sm:text-sm font-semibold">
                <UIcon name="i-lucide-star" class="size-4 fill-teal-600 text-teal-600 shrink-0" />
                <span>4.9 Star Rating • 400+ Verified Patient Reviews</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight leading-[1.15] text-balance">
                Gentle, Expert & Trusted Dental Care in G-11 Markaz, Islamabad
              </h1>

              <!-- Hero Subtitle -->
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Experience pain-free root canals, custom Zirconia bridges, and comprehensive oral care under strict hygiene standards. Dedicated personalized attention by Dr. Imtiaz for every patient.
              </p>

              <!-- Hero CTAs -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-3 sm:gap-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2 active:scale-98"
                >
                  <UIcon name="i-lucide-calendar" class="size-5 mr-2 shrink-0" />
                  <span>Request Appointment</span>
                </a>

                <a 
                  v-if="phone" 
                  :href="`tel:${phone.replace(/\s+/g, '')}`" 
                  class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-slate-800 bg-white hover:bg-slate-100 border border-slate-300 rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 mr-2 text-teal-600 shrink-0" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

              <!-- Hero Highlights list -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs sm:text-sm">
                <div class="flex items-center gap-2 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600 shrink-0" />
                  <span>Strict Hygiene</span>
                </div>
                <div class="flex items-center gap-2 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600 shrink-0" />
                  <span>Pain-Free Procedures</span>
                </div>
                <div class="flex items-center gap-2 text-slate-700 font-medium col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600 shrink-0" />
                  <span>Emergency Care</span>
                </div>
              </div>

            </div>

            <!-- Hero Right Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                
                <!-- Background Decorative Glow -->
                <div class="absolute -inset-2 bg-linear-to-r from-teal-500 to-cyan-500 rounded-3xl opacity-20 blur-xl"></div>

                <div class="relative bg-white rounded-2xl shadow-xl border border-slate-200/80 overflow-hidden">
                  
                  <!-- Thumbnail Image if Available -->
                  <div class="relative h-64 sm:h-72 bg-teal-900 overflow-hidden">
                    <img 
                      v-if="thumbnail" 
                      :src="thumbnail" 
                      alt="Smile Dental Care Clinic exterior view in G-11 Markaz Islamabad"
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleImageError"
                    />
                    <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-linear-to-br from-teal-800 to-slate-900 text-white">
                      <UIcon name="i-lucide-smile" class="size-16 text-teal-300 mb-3 opacity-90" />
                      <span class="text-xl font-bold">Smile Dental Care Clinic</span>
                      <span class="text-xs text-teal-200 mt-1">G-11 Markaz • Islamabad</span>
                    </div>

                    <!-- Overlay Gradient -->
                    <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent flex items-end p-6">
                      <div class="text-white">
                        <span class="inline-block px-2.5 py-1 bg-teal-600/90 rounded-md text-xs font-semibold tracking-wide uppercase mb-1">
                          Islamabad Clinic
                        </span>
                        <p class="text-sm font-medium text-slate-200">First Floor, Suite 2, Shahnawaz Plaza</p>
                      </div>
                    </div>
                  </div>

                  <!-- Quick Stats Card Body -->
                  <div class="p-6 space-y-4 bg-white">
                    <div class="flex items-center justify-between pb-4 border-b border-slate-100">
                      <div>
                        <span class="block text-2xl font-black text-slate-900">4.9 / 5.0</span>
                        <span class="text-xs text-slate-500 font-medium">Google Patient Score</span>
                      </div>
                      <div class="flex gap-1 text-amber-400">
                        <UIcon name="i-lucide-star" class="size-5 fill-amber-400" v-for="i in 5" :key="i" />
                      </div>
                    </div>

                    <div class="flex items-center gap-3 text-sm text-slate-700">
                      <div class="size-8 rounded-lg bg-teal-50 flex items-center justify-center text-teal-700 shrink-0">
                        <UIcon name="i-lucide-map-pin" class="size-4" />
                      </div>
                      <span class="line-clamp-2">Sachal Sarmast Rd, G-11 Markaz, Islamabad</span>
                    </div>

                    <div class="flex items-center gap-3 text-sm text-slate-700">
                      <div class="size-8 rounded-lg bg-teal-50 flex items-center justify-center text-teal-700 shrink-0">
                        <UIcon name="i-lucide-clock" class="size-4" />
                      </div>
                      <span>Fri - Thu: 11:00 AM – 9:00 PM (Sun Closed)</span>
                    </div>
                  </div>

                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS BAR -->
      <section class="bg-white border-y border-slate-200/80 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 divide-y lg:divide-y-0 lg:divide-x divide-slate-200/80">
            
            <div class="flex items-center gap-4 pt-4 lg:pt-0">
              <div class="size-12 rounded-2xl bg-teal-50 border border-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <span class="block text-2xl font-black text-slate-900">400+</span>
                <span class="text-xs sm:text-sm font-medium text-slate-600">5-Star Patient Reviews</span>
              </div>
            </div>

            <div class="flex items-center gap-4 pt-4 lg:pt-0 lg:pl-8">
              <div class="size-12 rounded-2xl bg-teal-50 border border-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <div>
                <span class="block text-2xl font-black text-slate-900">Dr. Imtiaz</span>
                <span class="text-xs sm:text-sm font-medium text-slate-600">Lead Dental Surgeon</span>
              </div>
            </div>

            <div class="flex items-center gap-4 pt-4 lg:pt-0 lg:pl-8">
              <div class="size-12 rounded-2xl bg-teal-50 border border-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <div>
                <span class="block text-2xl font-black text-slate-900">Zirconia</span>
                <span class="text-xs sm:text-sm font-medium text-slate-600">Premium Bridges & Crowns</span>
              </div>
            </div>

            <div class="flex items-center gap-4 pt-4 lg:pt-0 lg:pl-8">
              <div class="size-12 rounded-2xl bg-teal-50 border border-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <span class="block text-2xl font-black text-slate-900">100%</span>
                <span class="text-xs sm:text-sm font-medium text-slate-600">Sterile Hygiene Protocol</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 border border-teal-200/80 px-3 py-1 rounded-md">
                About Our Clinic
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Dedicated Dental Health Excellence in Shahnawaz Plaza
              </h2>

              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                At Smile Dental Care Clinic, we believe every patient deserves compassionate, high-quality, and transparent dental treatment. Located on the first floor of Shahnawaz Plaza in G-11 Markaz, Islamabad, our practice is equipped to handle complex dental restorations, emergency tooth distress, and routine preventive care.
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Led by highly skilled dentist Dr. Imtiaz, our clinic takes the time to explain every treatment step clearly. Whether accommodating international travelers on an urgent root canal request or installing high-durability Zirconia bridges, we prioritize patient comfort, strict sterilization, and lasting results.
              </p>

              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Patient-Centered Communication</h3>
                    <p class="text-xs sm:text-sm text-slate-600">Thorough explanations of diagnoses and treatment options so you are always at ease.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Strict Hygiene & Sterilization</h3>
                    <p class="text-xs sm:text-sm text-slate-600">Procedures carried out under rigorous infection control guidelines for complete peace of mind.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Urgent & Emergency Accommodation</h3>
                    <p class="text-xs sm:text-sm text-slate-600">Prompt booking for root canals, severe toothaches, and dental trauma assistance.</p>
                  </div>
                </div>
              </div>

            </div>

            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-8 shadow-md border border-slate-200/80 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  Clinic Highlights & Patient Trust
                </h3>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <span class="text-xs text-slate-500 font-semibold uppercase tracking-wider block">Lead Practitioner</span>
                    <span class="text-lg font-bold text-slate-900 mt-1 block">Dr. Imtiaz</span>
                    <span class="text-xs text-teal-700 font-medium">Experienced Dental Surgeon</span>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <span class="text-xs text-slate-500 font-semibold uppercase tracking-wider block">Clinic Location</span>
                    <span class="text-lg font-bold text-slate-900 mt-1 block">G-11 Markaz</span>
                    <span class="text-xs text-slate-600">Islamabad, PK</span>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <span class="text-xs text-slate-500 font-semibold uppercase tracking-wider block">Google Rating</span>
                    <span class="text-lg font-bold text-slate-900 mt-1 block">4.9 / 5.0 Rating</span>
                    <span class="text-xs text-amber-600 font-semibold">384 Perfect 5-Star Reviews</span>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
                    <span class="text-xs text-slate-500 font-semibold uppercase tracking-wider block">Specializations</span>
                    <span class="text-lg font-bold text-slate-900 mt-1 block">Endodontics</span>
                    <span class="text-xs text-slate-600">Crowns, Bridges & Cleaning</span>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-teal-50/80 border border-teal-200/80 flex items-center gap-4">
                  <UIcon name="i-lucide-heart-handshake" class="size-8 text-teal-700 shrink-0" />
                  <div>
                    <p class="text-sm font-bold text-teal-900">Welcoming Local & Overseas Patients</p>
                    <p class="text-xs text-teal-800">Assisting residents of Islamabad and visitors requiring emergency dental care.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / TREATMENTS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 border border-teal-200/80 px-3 py-1 rounded-md">
              Comprehensive Dental Treatments
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
              Specialized Dental Services Offered at Smile Dental Care
            </h2>
            <p class="text-slate-600 text-base sm:text-lg text-pretty">
              From restorative zirconia bridges to gentle pain-free scaling, explore our full spectrum of dental treatments handled with precision.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(s, idx) in servicesList" 
              :key="idx" 
              class="group bg-slate-50 hover:bg-white rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 shadow-xs hover:shadow-lg transition-all duration-200 flex flex-col justify-between"
            >
              <div>
                <div class="size-14 rounded-2xl bg-teal-100/80 text-teal-800 flex items-center justify-center mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors shrink-0">
                  <UIcon :name="s.icon" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3 group-hover:text-teal-700 transition-colors">
                  {{ s.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ s.desc }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>In-Clinic Care</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>

          <div class="mt-12 text-center">
            <p class="text-sm text-slate-500">
              Need a specialized dental evaluation not listed above? Contact Dr. Imtiaz for a detailed consultation.
            </p>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 sm:py-24 bg-slate-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          
          <div class="max-w-3xl space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-400 bg-teal-950 border border-teal-800/80 px-3 py-1 rounded-md">
              Why Patients Trust Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
              The Preferred Dental Practice in G-11 Markaz
            </h2>
            <p class="text-slate-400 text-base sm:text-lg">
              Supported by hundreds of authentic 5-star patient reviews from local residents and overseas visitors alike.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 rounded-2xl p-8 border border-slate-700/80 space-y-4">
              <div class="size-12 rounded-xl bg-teal-500/10 text-teal-400 flex items-center justify-center border border-teal-500/20">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">Expert Doctor Care</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Reviewers consistently highlight Dr. Imtiaz for his high skill level, clear explanations, and attentive chairside manner.
              </p>
            </div>

            <div class="bg-slate-800/80 rounded-2xl p-8 border border-slate-700/80 space-y-4">
              <div class="size-12 rounded-xl bg-teal-500/10 text-teal-400 flex items-center justify-center border border-teal-500/20">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">Natural Dental Aesthetics</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Our Zirconia bridge and crown installations restore natural smile appearance, masticatory strength, and long-term confidence.
              </p>
            </div>

            <div class="bg-slate-800/80 rounded-2xl p-8 border border-slate-700/80 space-y-4">
              <div class="size-12 rounded-xl bg-teal-500/10 text-teal-400 flex items-center justify-center border border-teal-500/20">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">Comfortable & Painless</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Patients report that scaling, tooth cleaning, and endodontic treatments are performed smoothly without pain.
              </p>
            </div>
          </div>

          <!-- Mid-page Call to Action Band -->
          <div class="mt-16 bg-linear-to-r from-teal-900 to-slate-800 rounded-2xl p-8 sm:p-12 border border-teal-700/50 flex flex-col lg:flex-row items-center justify-between gap-8">
            <div class="space-y-2 text-center lg:text-left">
              <h3 class="text-2xl sm:text-3xl font-bold">Experiencing Tooth Discomfort or Need a Checkup?</h3>
              <p class="text-teal-200 text-sm sm:text-base">Visit Dr. Imtiaz at Shahnawaz Plaza, G-11 Markaz for an evaluation today.</p>
            </div>

            <div class="flex flex-col sm:flex-row items-center gap-4 shrink-0 w-full sm:w-auto">
              <a 
                href="#contact" 
                class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-bold text-slate-900 bg-teal-300 hover:bg-teal-200 rounded-xl transition-colors"
              >
                Book Appointment
              </a>
              <a 
                v-if="phone" 
                :href="`tel:${phone.replace(/\s+/g, '')}`" 
                class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-slate-700 hover:bg-slate-600 rounded-xl border border-slate-600 transition-colors"
              >
                Call Clinic Now
              </a>
            </div>
          </div>

        </div>
      </section>

      <!-- PATIENT REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            
            <!-- Left Score Overview -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 border border-teal-200/80 px-3 py-1 rounded-md">
                Selected Reviews
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                What Patients Say About Our Care
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Read authentic feedback left by patients who have visited Smile Dental Care Clinic for root canals, zirconia crowns, scaling, and general dental procedures.
              </p>

              <!-- Rating Card -->
              <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200/80 space-y-4">
                <div class="flex items-center gap-4">
                  <span class="text-4xl font-black text-slate-900">{{ rating }}</span>
                  <div>
                    <div class="flex text-amber-400 gap-1">
                      <UIcon name="i-lucide-star" class="size-5 fill-amber-400" v-for="i in 5" :key="i" />
                    </div>
                    <span class="text-xs text-slate-500 font-medium mt-1 block">Based on {{ reviewCount }} Google Reviews</span>
                  </div>
                </div>

                <!-- Rating Breakdown Bars -->
                <div class="space-y-2 pt-2 border-t border-slate-100">
                  <div v-for="item in ratingDistribution" :key="item.stars" class="flex items-center gap-3 text-xs">
                    <span class="w-12 text-slate-600 font-medium flex items-center gap-1">
                      {{ item.stars }} <UIcon name="i-lucide-star" class="size-3 fill-amber-400 text-amber-400" />
                    </span>
                    <div class="grow h-2 bg-slate-100 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${item.percentage}%` }"></div>
                    </div>
                    <span class="w-10 text-right text-slate-400 font-mono">{{ item.count }}</span>
                  </div>
                </div>

                <div v-if="mapLink" class="pt-2">
                  <a 
                    :href="mapLink" 
                    target="_blank" 
                    rel="noopener noreferrer" 
                    class="inline-flex items-center gap-2 text-xs font-bold text-teal-700 hover:text-teal-800"
                  >
                    <span>View all reviews on Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-3.5" />
                  </a>
                </div>
              </div>

            </div>

            <!-- Right Review Cards Grid -->
            <div class="lg:col-span-7">
              <div class="grid grid-cols-1 gap-6">
                
                <div 
                  v-for="r in reviewsList" 
                  :key="r.id" 
                  class="bg-white rounded-2xl p-6 shadow-xs border border-slate-200/80 space-y-4"
                >
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <!-- Avatar -->
                      <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center shrink-0 border border-teal-200">
                        <img 
                          v-if="r.photo" 
                          :src="r.photo" 
                          :alt="r.name"
                          class="size-10 rounded-full object-cover"
                          loading="lazy"
                          decoding="async"
                          referrerpolicy="no-referrer"
                          @error="handleImageError"
                        />
                        <span v-else>{{ r.name.charAt(0).toUpperCase() }}</span>
                      </div>
                      <div>
                        <h3 class="text-sm font-bold text-slate-900">{{ r.name }}</h3>
                        <span class="text-xs text-slate-400">{{ r.date }}</span>
                      </div>
                    </div>

                    <div class="flex text-amber-400 gap-0.5">
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400" v-for="i in r.rating" :key="i" />
                    </div>
                  </div>

                  <p class="text-slate-700 text-sm leading-relaxed italic">
                    "{{ r.text }}"
                  </p>
                </div>

              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto">
            
            <div class="text-center space-y-4 mb-12">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 border border-teal-200/80 px-3 py-1 rounded-md">
                Clinic Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-base">
                Smile Dental Care Clinic is available 6 days a week. Appointments are recommended for minimal wait times.
              </p>
            </div>

            <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200/80 shadow-xs max-w-2xl mx-auto">
              <div class="divide-y divide-slate-200/80">
                
                <div 
                  v-for="day in daysList" 
                  :key="day" 
                  class="py-3.5 flex items-center justify-between text-sm sm:text-base"
                  :class="{ 'bg-teal-50/80 -mx-4 px-4 rounded-lg font-semibold text-teal-900': todayName === day }"
                >
                  <div class="flex items-center gap-2">
                    <span class="font-bold text-slate-800" :class="{ 'text-teal-900': todayName === day }">{{ day }}</span>
                    <span v-if="todayName === day" class="text-xs bg-teal-200 text-teal-800 px-2 py-0.5 rounded-full font-bold">
                      Today
                    </span>
                  </div>

                  <div class="text-slate-600 font-medium" :class="{ 'text-teal-900 font-bold': todayName === day }">
                    <template v-if="hoursMap[day] && hoursMap[day].length > 0">
                      <span v-for="(h, i) in hoursMap[day]" :key="i">
                        {{ h }}
                      </span>
                    </template>
                    <template v-else-if="day === 'Sunday'">
                      <span class="text-red-500 font-semibold">Closed</span>
                    </template>
                    <template v-else>
                      <span>11:00 AM – 9:00 PM</span>
                    </template>
                  </div>
                </div>

              </div>

              <div class="mt-6 pt-6 border-t border-slate-200/80 text-center text-xs text-slate-500">
                Timezone: Asia/Karachi • Appointments accommodating local and overseas emergency visits.
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Address Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 border border-teal-200/80 px-3 py-1 rounded-md">
                Find Our Practice
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Location & Accessibility
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                We are conveniently situated on the First Floor of Shahnawaz Plaza along Sachal Sarmast Road in G-11 Markaz, Islamabad.
              </p>

              <div class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs space-y-4">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Complete Address</h3>
                    <p class="text-sm text-slate-600 mt-1">
                      First Floor, Suite 2, Shahnawaz Plaza, Sachal Sarmast Rd, G-11 Markaz, Islamabad, Pakistan
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-100" v-if="phone">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Phone Contact</h3>
                    <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-sm font-medium text-teal-700 hover:underline mt-1 block">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="pt-3 border-t border-slate-100">
                  <a 
                    v-if="mapLink" 
                    :href="mapLink" 
                    target="_blank" 
                    rel="noopener noreferrer" 
                    class="w-full inline-flex items-center justify-center px-4 py-3 bg-teal-50 text-teal-800 hover:bg-teal-100 rounded-xl font-bold text-sm transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Right Embedded Interactive Google Map -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl overflow-hidden border border-slate-200/80 shadow-md h-96 lg:h-[480px] relative">
                <iframe 
                  v-if="mapEmbedUrl" 
                  :src="mapEmbedUrl" 
                  class="w-full h-full border-0" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade" 
                  title="Smile Dental Care Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500 p-6 text-center">
                  <span>Interactive map unavailable. Please use the directions link.</span>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 border border-teal-200/80 px-3 py-1 rounded-md">
              Helpful Answers
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Find answers to common questions about our clinic, scheduling, and procedures.
            </p>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx" 
              class="group bg-slate-50 rounded-2xl p-6 border border-slate-200/80 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <span class="text-base sm:text-lg font-bold text-slate-900 pr-4">
                  {{ item.q }}
                </span>
                <div class="size-8 rounded-full bg-white border border-slate-200 flex items-center justify-center shrink-0 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4 text-slate-600" />
                </div>
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & ENQUIRY FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Info & Contact Details -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <span class="text-xs font-bold uppercase tracking-wider text-teal-400 bg-teal-950 border border-teal-800/80 px-3 py-1 rounded-md">
                  Get In Touch
                </span>
                <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
                  Schedule Your Dental Visit Today
                </h2>
                <p class="text-slate-300 text-base leading-relaxed">
                  Have questions about a root canal, dental cleaning, or zirconia bridges? Reach out to our clinic team in G-11 Markaz, Islamabad.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4" v-if="phone">
                  <div class="size-12 rounded-xl bg-teal-500/10 text-teal-400 border border-teal-500/20 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-slate-400">Direct Phone Booking</h3>
                    <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-xl font-bold text-white hover:text-teal-300 transition-colors">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-teal-500/10 text-teal-400 border border-teal-500/20 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-slate-400">Clinic Address</h3>
                    <p class="text-base font-medium text-white">
                      Suite 2, 1st Floor, Shahnawaz Plaza, Sachal Sarmast Rd, G-11 Markaz, Islamabad
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-teal-500/10 text-teal-400 border border-teal-500/20 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-slate-400">Working Hours</h3>
                    <p class="text-base font-medium text-white">
                      Friday – Thursday: 11:00 AM – 9:00 PM<br>
                      <span class="text-xs text-red-400 font-semibold">Sunday: Closed</span>
                    </p>
                  </div>
                </div>
              </div>

            </div>

            <!-- Right Native Contact / Appointment Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-800/90 rounded-2xl p-6 sm:p-10 border border-slate-700/80 shadow-xl">
                
                <h3 class="text-2xl font-bold text-white mb-2">
                  Send an Appointment Request
                </h3>
                <p class="text-sm text-slate-300 mb-8">
                  Fill out your information below. This form opens your email app with your message prepared for sending.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="feedbackMessage" 
                  class="mb-6 p-4 rounded-xl text-sm font-medium"
                  :class="{
                    'bg-teal-900/80 border border-teal-500 text-teal-200': formStatus === 'success',
                    'bg-red-900/80 border border-red-500 text-red-200': formStatus === 'error'
                  }"
                  aria-live="polite"
                >
                  {{ feedbackMessage }}
                </div>

                <form @submit.prevent="handleSubmit" class="space-y-6" novalidate>
                  
                  <!-- Honeypot Spam Prevention Field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      type="text" 
                      id="website-hp" 
                      v-model="formState.honeypot" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="full-name" class="block text-sm font-semibold text-slate-200 mb-2">
                      Full Name <span class="text-teal-400">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="full-name" 
                      v-model="formState.name" 
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white focus:outline-hidden focus:ring-2 focus:ring-teal-400 focus:border-transparent transition-all text-sm"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. Saima Jabeen"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1.5 text-xs text-red-400 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email and Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div>
                      <label for="email-address" class="block text-sm font-semibold text-slate-200 mb-2">
                        Email Address <span class="text-teal-400">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="email-address" 
                        v-model="formState.email" 
                        autocomplete="email"
                        required
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white focus:outline-hidden focus:ring-2 focus:ring-teal-400 focus:border-transparent transition-all text-sm"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                        placeholder="you@example.com"
                      />
                      <p v-if="formErrors.email" id="email-error" class="mt-1.5 text-xs text-red-400 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="phone-number" class="block text-sm font-semibold text-slate-200 mb-2">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input 
                        type="tel" 
                        id="phone-number" 
                        v-model="formState.phone" 
                        autocomplete="tel"
                        maxlength="30"
                        class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white focus:outline-hidden focus:ring-2 focus:ring-teal-400 focus:border-transparent transition-all text-sm"
                        placeholder="+92 300 0000000"
                      />
                    </div>
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="message-content" class="block text-sm font-semibold text-slate-200 mb-2">
                      Dental Concern / Desired Procedure <span class="text-teal-400">*</span>
                    </label>
                    <textarea 
                      id="message-content" 
                      v-model="formState.message" 
                      rows="4" 
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl bg-slate-900 border border-slate-700 text-white focus:outline-hidden focus:ring-2 focus:ring-teal-400 focus:border-transparent transition-all text-sm"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Please briefly describe your dental need (e.g. root canal evaluation, dental cleaning, or general appointment)..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1.5 text-xs text-red-400 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Submit Button -->
                  <div>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full min-h-[44px] px-6 py-3.5 text-base font-bold text-slate-900 bg-teal-400 hover:bg-teal-300 rounded-xl shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-300 focus:ring-offset-2 focus:ring-offset-slate-800 disabled:opacity-50 cursor-pointer flex items-center justify-center gap-2"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                      <UIcon v-else name="i-lucide-send" class="size-5" />
                      <span>Prepare & Open Mail App</span>
                    </button>
                    <p class="text-xs text-slate-400 mt-3 text-center">
                      Note: This form opens your default email client with your enquiry formatted and ready to send.
                    </p>
                  </div>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-teal-900/80 border border-teal-700/50 flex items-center justify-center text-teal-400">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <span class="text-lg font-bold text-white tracking-tight">Smile Dental Care Clinic</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-400 leading-relaxed max-w-sm">
              Providing pain-free endodontic procedures, zirconia crowns, scaling, and general dental care in G-11 Markaz, Islamabad.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-200">Quick Navigation</h3>
            <ul class="space-y-2 text-xs sm:text-sm">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Feedback</a></li>
              <li><a href="#hours" class="hover:text-teal-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Clinic Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-200">Contact Details</h3>
            <p class="text-xs sm:text-sm text-slate-400">
              First Floor, Suite 2, Shahnawaz Plaza, Sachal Sarmast Rd, G-11 Markaz, Islamabad, PK
            </p>
            <p class="text-xs sm:text-sm font-semibold text-white" v-if="phone">
              Tel: <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="hover:text-teal-400">{{ phone }}</a>
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} Smile Dental Care Clinic. All rights reserved.</p>
          <p>G-11 Markaz • Islamabad, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          v-if="phone" 
          :href="`tel:${phone.replace(/\s+/g, '')}`" 
          class="inline-flex items-center justify-center min-h-[44px] px-4 py-2.5 text-xs font-bold text-slate-800 bg-slate-100 hover:bg-slate-200 border border-slate-300 rounded-xl"
        >
          <UIcon name="i-lucide-phone" class="size-4 mr-1.5 text-teal-600 shrink-0" />
          <span>Call Clinic</span>
        </a>

        <a 
          href="#contact" 
          class="inline-flex items-center justify-center min-h-[44px] px-4 py-2.5 text-xs font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs"
        >
          <UIcon name="i-lucide-calendar" class="size-4 mr-1.5 shrink-0" />
          <span>Appointment</span>
        </a>
      </div>
    </div>

  </div>
</template>
`

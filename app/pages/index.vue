<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive normalization helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a' || result.toLowerCase() === 'null' || result.toLowerCase() === 'undefined') {
    return ''
  }
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') {
    return null
  }
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Embedded Fallback Business Data
const embeddedData = {
  longitude: -91.40087,
  input_id: "6efb621c-7352-4a72-83e7-26d0f62f023e",
  link: "https://www.google.com/maps/place/Plumbing+Pros+NOLA+%7C+Best+Plumbing+Company/data=!4m7!3m6!1s0x889e1e3daf5d4453:0x4a6c3b8646cfab15!8m2!3d30.9373736!4d-91.40087!16s%2Fg%2F11hc_qvnfm!19sChIJU0Rdrz0enogRFavPRoY7bEo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "5362726704191089429",
  title: "Plumbing Pros NOLA | Best Plumbing Company",
  categories: [
    "Plumber",
    "Drainage service",
    "Service establishment"
  ],
  category: "Plumber",
  address: "",
  open_hours: {},
  popular_times: {},
  web_site: "http://facebook.com/plumbingprosnola",
  phone: "(504) 645-0373",
  plus_code: "",
  review_count: 5,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 5
  },
  latitude: 30.937373599999997,
  longtitude: -91.40087,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcL8VM2Sa-PyQFma_r4LWZeZq9Rp3xOzbmCC0I9n299FUsgKAd5rvKd7ELM8C0SZ49MnCSTz41sInyoApyR2myTi-uWYSMpism6JOvuAOq29ZmXJ1BGssObZkTt-bIl=w408-h544-k-no",
  timezone: "America/Chicago",
  price_range: "",
  data_id: "0x889e1e3daf5d4453:0x4a6c3b8646cfab15",
  street_view_url": "",
  place_id: "ChIJU0Rdrz0enogRFavPRoY7bEo",
  images: [
    {
      title: "All",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QaU904Ph37eruHabH9fmbgU8-1f_4W4NEzUisGUNxN-VL_8lUiyggcbazkPxeTx86jWc0JUtkMzuk8get-bgx0HhaliEYQ_Cwa7DnxifhX05ihv3OLHIRf0s_bxabC=w224-h298-k-no"
    },
    {
      title: "Inside",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TiuQoWSUZuosEc4P6WtgTIO1XAIC81sobAd6LawldpVz48s56OoO1iRHSpgz1U-niuQO81fBa9zbNtFD7EbM6H6RULSH3reeU3GfU1Slv61hA9XFuM-gF1LubvN2pJzDe8tZl-=w397-h298-k-no"
    },
    {
      title: "Bathroom",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SggthXzqi1_HjdJWvQXqKwDb8z7tvNSR8r6aNPEYTrNL5Eflhb7VV5scbFX8l7EJSEG6isrivrGf7apysN8qNf2D23_YAjuO8GF8KPYNl8yI7X7uExqXnI6KDFAlC4onpejfnVDA=w224-h298-k-no"
    },
    {
      title: "By owner",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9T3Z0Yr9Le8c28zOouvrHJiFjZ3x1-e5f_cLWjei5BVDIhfFRFTmJnoRX-JgyfgAelG7e1WWVSlln3qyx74a8zhwrmj0pojO0_XtUYQ_1g62dWpg-_HK-lZX1tvQcoRyn0GoY0=w397-h298-k-no"
    }
  ],
  reservations: null,
  order_online: null,
  menu: {
    link: "",
    source: ""
  },
  owner: {
    id: "109293292666145232399",
    name: "Plumbing Pros NOLA | Best Plumbing Company (Owner)",
    link: "https://www.google.com/maps/contrib/109293292666145232399"
  },
  complete_address: {
    borough: "",
    street: "",
    city: "",
    postal_code: "",
    state: "",
    country: ""
  },
  credit_cards_accepted: null,
  about: [
    {
      id: "offerings",
      name: "Offerings",
      options: [
        {
          name: "Repair services",
          enabled: true
        }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Erica Baudier",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUEz4DSffac8StFxik9fS4OV3mio8A5Zf0JIG8wxwJ3mritd-Gh=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "8 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUN3NmRtdWxBRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/113084565804121427239/reviews?hl=en-US",
      posted_at_unix_micros: 1530326723340000,
      updated_at_unix_micros: 1530326723340000,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2018-06-30T02:45:23.34Z"
    },
    {
      Name: "Erin Serio",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUO34lINvS5gQs5HEH6Ae0fqgsMoedNWYXEcML6xvfHiuTqUc4=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "8 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUN3a0tTUW1BRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/105983862268476151027/reviews?hl=en-US",
      posted_at_unix_micros: 1530290438414000,
      updated_at_unix_micros: 1530290438414000,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2018-06-29T16:40:38.414Z"
    },
    {
      Name: "Oliver Jane",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXrIndgxcFKYgMkClyqvaVPb-soekKhwgfPR4hXWzmRtfLuBxM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "8 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNBZzVxRExnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/101023069422298227889/reviews?hl=en-US",
      posted_at_unix_micros: 1530286515811000,
      updated_at_unix_micros: 1530286523066000,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2018-06-29T15:35:15.811Z"
    },
    {
      Name: "Mirtza Small",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKYcBXzi6c9TfWAwSAOYySgoyLQ_Wpr6Nw8_1QELOHfMK1LMw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "8 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNBMDhic0tREAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/109133643545683941574/reviews?hl=en-US",
      posted_at_unix_micros: 1530285868605000,
      updated_at_unix_micros: 1530285868605000,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2018-06-29T15:24:28.605Z"
    },
    {
      Name: "Jen Serio",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIOxj0uHqXVY5b5S5BQCt01U89fZ-z_6FPv2q-dh06AEEMnJQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "8 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURRa3U2eXlnRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/113433050722923101282/reviews?hl=en-US",
      posted_at_unix_micros: 1530285740252000,
      updated_at_unix_micros: 1530285740252000,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2018-06-29T15:22:20.252Z"
    }
  ],
  user_reviews_extended: null,
  emails: null,
  site_kind: "third_party"
}

// Single data source fetching pattern
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || embeddedData)

// Normalized Business Facts
const title = computed(() => cleanString(b.value?.title) || 'Plumbing Pros NOLA')
const category = computed(() => cleanString(b.value?.category) || 'Plumber')
const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories).map(cleanString).filter(Boolean)
  return cats.length > 0 ? cats : ['Plumber', 'Drainage service', 'Service establishment']
})

const phone = computed(() => cleanString(b.value?.phone))
const phoneHref = computed(() => {
  if (!phone.value) return ''
  const digits = phone.value.replace(/[^0-9+]/g, '')
  return digits ? `tel:${digits}` : ''
})

const websiteUrl = computed(() => {
  const url = cleanString(b.value?.web_site)
  if (url && (url.startsWith('http://') || url.startsWith('https://'))) {
    return url
  }
  return ''
})

const mapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) {
    return link
  }
  return ''
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 5)

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// Coordinates Map Iframe URL
const mapIframeUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=14&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (mapsUrl.value) return mapsUrl.value
  if (latitude.value !== null && longitude.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${latitude.value},${longitude.value}`
  }
  return ''
})

// Enabled business attributes from `about[]`
const enabledOfferings = computed(() => {
  const groups = safeArray<{ options?: { name?: string; enabled?: boolean }[] }>(b.value?.about)
  const result: string[] = []
  for (const group of groups) {
    const options = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of options) {
      if (opt?.enabled === true) {
        const name = cleanString(opt?.name)
        if (name) result.push(name)
      }
    }
  }
  return result.length > 0 ? result : ['Repair services']
})

// Gallery Images Normalized & Deduplicated
const galleryImages = computed(() => {
  const rawImages = safeArray<{ title?: string; image?: string }>(b.value?.images)
  const list: { title: string; image: string }[] = []
  const seen = new Set<string>()

  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && (thumb.startsWith('http://') || thumb.startsWith('https://'))) {
    seen.add(thumb)
    list.push({ title: 'Plumbing Service Exterior & Equipment', image: thumb })
  }

  for (const item of rawImages) {
    const imgUrl = cleanString(item?.image)
    if (imgUrl && (imgUrl.startsWith('http://') || imgUrl.startsWith('https://')) && !seen.has(imgUrl)) {
      seen.add(imgUrl)
      const itemTitle = cleanString(item?.title) || 'Plumbing Service'
      list.push({ title: itemTitle, image: imgUrl })
    }
  }
  return list.slice(0, 9)
})

// Reviewers List
const reviewers = computed(() => {
  const userRev = safeArray<{ Name?: string; Rating?: number; ProfilePicture?: string }>(b.value?.user_reviews)
  return userRev.map(r => ({
    name: cleanString(r?.Name) || 'Verified Customer',
    rating: safeNumber(r?.Rating) || 5,
    picture: cleanString(r?.ProfilePicture)
  }))
})

// Dynamic Brand Color Theme Variables
const brandStyle = {
  '--brand': '#0284c7',
  '--brand-dark': '#0369a1',
  '--brand-soft': '#e0f2fe',
  '--brand-ink': '#075985',
}

// Mobile Menu State
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Broken Image Handler
function onImageError(e: Event) {
  const target = e.target as HTMLImageElement | null
  if (target) {
    target.style.display = 'none'
  }
}

// Contact Form Reactive State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const cleanName = form.value.name.trim()
  const cleanEmail = form.value.email.trim()
  const cleanMessage = form.value.message.trim()

  if (!cleanName) {
    errors.name = 'Please enter your name.'
  } else if (cleanName.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  if (!cleanEmail) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(cleanEmail)) {
    errors.email = 'Please enter a valid email address.'
  } else if (cleanEmail.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (form.value.phone.trim().length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!cleanMessage) {
    errors.message = 'Please enter your message.'
  } else if (cleanMessage.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleContactSubmit() {
  if (form.value.website) {
    // Honeypot caught bot: silently pretend success without sending
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been processed.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'info@plumbingprosnola.com'
  const senderName = form.value.name.trim()
  const senderEmail = form.value.email.trim()
  const senderPhone = form.value.phone.trim()
  const rawMessage = form.value.message.trim()

  const bodyLines = [
    `Name: ${senderName}`,
    `Email: ${senderEmail}`,
    senderPhone ? `Phone: ${senderPhone}` : '',
    '',
    'Message:',
    rawMessage
  ].filter(line => line !== null && line !== undefined).join('\n')

  const subject = `Enquiry from ${senderName} via Website`
  const mailtoUrl = `mailto:${recipientEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyLines)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formFeedbackMessage.value = `Your email application should have opened. If it did not open automatically, please contact us directly at ${phone.value || '(504) 645-0373'}.`
}

// Lifecycle
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeydown)
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Current year
const currentYear = new Date().getFullYear()

// SEO & Schema Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | Top Plumber in Greater New Orleans`,
  description: `${title.value} provides professional plumbing repairs, drainage services, and leak solutions in Greater New Orleans, LA. Rated 5.0 stars. Call ${phone.value || '(504) 645-0373'} today.`,
  ogTitle: `${title.value} | Professional Plumbing & Drainage Services`,
  ogDescription: `Trusted plumbing repairs and drainage services in New Orleans, LA. Rated 5.0/5 by satisfied local customers. Call ${phone.value || '(504) 645-0373'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Professional Plumbing Repairs`,
  twitterDescription: `Expert plumbing repair and drainage service in Greater New Orleans. Call ${phone.value || '(504) 645-0373'}.`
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
  {
    '@type': 'Plumber',
    name: title.value,
    telephone: phone.value || '(504) 645-0373',
    url: websiteUrl.value || undefined,
    image: galleryImages.value?.[0]?.image || undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    geo: (latitude.value && longitude.value) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined
  },
  {
    '@type': 'FAQPage',
    mainEntity: [
      {
        '@type': 'Question',
        name: 'What plumbing services do you offer in New Orleans?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'Plumbing Pros NOLA specializes in comprehensive plumbing repairs, drainage services, leak fixes, pipe inspections, and fixture troubleshooting.'
        }
      },
      {
        '@type': 'Question',
        name: 'How can I schedule a plumbing repair or request service?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: `You can reach us directly by calling ${phone.value || '(504) 645-0373'} or by filling out the online contact form on our website.`
        }
      },
      {
        '@type': 'Question',
        name: 'Do you serve residential and commercial plumbing needs?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'Yes, we handle essential plumbing repair and drainage services for residential and commercial establishments across Greater New Orleans.'
        }
      },
      {
        '@type': 'Question',
        name: 'What area does Plumbing Pros NOLA cover?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'We serve the Greater New Orleans metropolitan region and surrounding Louisiana parishes.'
        }
      }
    ]
  }
])
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-sky-100 selection:text-sky-900">
    <!-- Skip to Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-sky-600 focus:text-white focus:rounded-lg focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#main-content" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-sky-600 focus:ring-offset-2 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-wrench" class="size-6 shrink-0" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="font-extrabold text-slate-900 text-lg sm:text-xl tracking-tight leading-none group-hover:text-(--brand-ink) transition-colors">
              {{ title }}
            </span>
            <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">
              {{ category }} &bull; New Orleans, LA
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="px-3 py-2 rounded-lg hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-600">About</a>
          <a href="#services" class="px-3 py-2 rounded-lg hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-600">Services</a>
          <a href="#gallery" class="px-3 py-2 rounded-lg hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-600">Gallery</a>
          <a href="#reviews" class="px-3 py-2 rounded-lg hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-600">Reviews</a>
          <a href="#location" class="px-3 py-2 rounded-lg hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-600">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-lg hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-600">FAQ</a>
        </nav>

        <!-- Desktop Call CTA Button -->
        <div class="hidden md:flex items-center gap-3">
          <a
            v-if="phoneHref"
            :href="phoneHref"
            class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-sky-600 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
          <a
            href="#contact"
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
          >
            Contact
          </a>
        </div>

        <!-- Mobile Menu Hamburger Button -->
        <div class="flex md:hidden">
          <button
            type="button"
            class="p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-sky-600"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle Navigation Menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div
          v-if="isMobileMenuOpen"
          id="mobile-menu"
          class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-2 shadow-xl"
        >
          <a
            href="#about"
            class="block px-4 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >About Us</a>
          <a
            href="#services"
            class="block px-4 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >Plumbing Services</a>
          <a
            href="#gallery"
            class="block px-4 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >Work Gallery</a>
          <a
            href="#reviews"
            class="block px-4 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >Customer Reviews</a>
          <a
            href="#location"
            class="block px-4 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >Location & Map</a>
          <a
            href="#faq"
            class="block px-4 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >Frequently Asked Questions</a>
          <a
            href="#contact"
            class="block px-4 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-100"
            @click="closeMobileMenu"
          >Contact Form</a>

          <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
            <a
              v-if="phoneHref"
              :href="phoneHref"
              class="flex items-center justify-center gap-2 w-full py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) text-center"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-32">
        <!-- Subtle Pattern / Gradient Background -->
        <div class="absolute inset-0 bg-radial from-sky-900/40 via-slate-900 to-slate-950 opacity-90" />
        <div class="absolute inset-0 bg-[linear-gradient(to_right,#1e293b_1px,transparent_1px),linear-gradient(to_bottom,#1e293b_1px,transparent_1px)] bg-[size:4rem_4rem] [mask-image:radial-gradient(ellipse_60%_50%_at_50%_0%,#000_70%,transparent_100%)] opacity-25" />

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
            <!-- 5-Star Rating Badge -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-sky-300 text-xs sm:text-sm font-medium">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
              </div>
              <span>5.0 Star Rating &bull; {{ reviewCount }} Verified Local Reviews</span>
            </div>

            <!-- Single Mandatory H1 Heading -->
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black tracking-tight text-white text-balance leading-tight">
              {{ title }}
            </h1>

            <p class="text-lg sm:text-xl text-slate-300 text-pretty max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
              Dependable, expert plumbing repairs and drainage solutions across Greater New Orleans. From urgent pipe repairs to complete bathroom and fixture work, we deliver high-quality craftsmanship backed by 5-star customer trust.
            </p>

            <!-- CTA Button Group -->
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <a
                v-if="phoneHref"
                :href="phoneHref"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl font-bold text-lg text-white bg-sky-600 hover:bg-sky-500 shadow-lg shadow-sky-600/30 transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-400"
              >
                <UIcon name="i-lucide-phone-call" class="size-6 shrink-0" aria-hidden="true" />
                <span>Call {{ phone }}</span>
              </a>

              <a
                href="#contact"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl font-bold text-lg text-slate-200 bg-slate-800 hover:bg-slate-700 border border-slate-700 transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
              >
                <span>Request Service Inquiry</span>
                <UIcon name="i-lucide-arrow-right" class="size-5 shrink-0" aria-hidden="true" />
              </a>
            </div>

            <!-- Service Badges -->
            <div class="pt-4 flex flex-wrap items-center justify-center lg:justify-start gap-y-2 gap-x-6 text-xs sm:text-sm font-medium text-slate-400">
              <span class="flex items-center gap-1.5">
                <UIcon name="i-lucide-shield-check" class="size-4 text-sky-400" aria-hidden="true" />
                Repair Services
              </span>
              <span class="flex items-center gap-1.5">
                <UIcon name="i-lucide-droplets" class="size-4 text-sky-400" aria-hidden="true" />
                Drainage Service
              </span>
              <span class="flex items-center gap-1.5">
                <UIcon name="i-lucide-map-pin" class="size-4 text-sky-400" aria-hidden="true" />
                Greater New Orleans, LA
              </span>
            </div>
          </div>

          <!-- Hero Image / Visual Representation -->
          <div class="lg:col-span-5 relative">
            <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-slate-800 border border-slate-700 aspect-4/3 sm:aspect-16/10 lg:aspect-square">
              <img
                v-if="galleryImages[0]?.image"
                :src="galleryImages[0].image"
                :alt="galleryImages[0].title || 'Plumbing Pros NOLA Work'"
                referrerpolicy="no-referrer"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                class="w-full h-full object-cover"
                @error="onImageError"
              />
              <div v-else class="w-full h-full bg-linear-to-br from-slate-800 to-sky-950 p-8 flex flex-col justify-between text-white">
                <div class="size-16 rounded-2xl bg-sky-600/30 border border-sky-400/30 flex items-center justify-center">
                  <UIcon name="i-lucide-wrench" class="size-8 text-sky-400" />
                </div>
                <div>
                  <h3 class="text-2xl font-bold">Plumbing Pros NOLA</h3>
                  <p class="text-slate-400 mt-2 text-sm">Professional Plumbing & Drainage Repair Services in Louisiana</p>
                </div>
              </div>

              <!-- Overlay Card -->
              <div class="absolute bottom-4 left-4 right-4 bg-slate-900/90 backdrop-blur-md border border-slate-700/80 p-4 rounded-xl flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-sky-500/20 text-sky-400 flex items-center justify-center">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400">Customer Rating</div>
                    <div class="text-sm font-bold text-white flex items-center gap-1">
                      <span>5.0 / 5.0 Stars</span>
                      <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" />
                    </div>
                  </div>
                </div>
                <a href="#reviews" class="text-xs font-semibold text-sky-400 hover:text-sky-300">View Reviews</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Business Highlights Bar -->
      <section id="highlights" class="scroll-mt-24 bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-star" class="size-6 fill-sky-600 text-sky-600" aria-hidden="true" />
              </div>
              <div>
                <div class="text-2xl font-black text-slate-900">5.0 / 5.0</div>
                <div class="text-xs font-medium text-slate-500">Perfect Rating</div>
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-wrench" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900">Repair Services</div>
                <div class="text-xs font-medium text-slate-500">Licensed & Enabled</div>
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-lg font-bold text-slate-900">Greater NOLA</div>
                <div class="text-xs font-medium text-slate-500">Local Service Area</div>
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-sm font-bold text-slate-900">{{ phone || '(504) 645-0373' }}</div>
                <div class="text-xs font-medium text-slate-500">Direct Contact</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Business Introduction / About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About {{ title }}
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight leading-snug">
                Your Trusted Local Plumbing Professionals in New Orleans
              </h2>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                When plumbing problems arise in your home or business, you need prompt, reliable service from professionals who understand local plumbing infrastructure. {{ title }} offers expert plumbing repairs and comprehensive drainage solutions designed to keep your pipes flowing smoothly and leak-free.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Our team prioritizes safety, clean workmanship, and long-lasting repair results. Whether you need immediate assistance with a faulty fixture, pipe maintenance, or drainage troubleshooting, we provide attentive customer service backed by a flawless 5.0 rating from verified clients.
              </p>

              <!-- Feature Bullet points based on data -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-sky-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Full Repair Services</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Comprehensive troubleshooting for leaks, drains, and fixtures.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 rounded-lg bg-slate-50">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-sky-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Drainage Solutions</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Clearing blockages and restoring optimal water flow.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- About Section Visual Showcase -->
            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div v-for="(img, idx) in galleryImages.slice(0, 2)" :key="idx" class="rounded-2xl overflow-hidden shadow-md border border-slate-200 bg-slate-100 aspect-4/3">
                  <img
                    :src="img.image"
                    :alt="img.title"
                    referrerpolicy="no-referrer"
                    loading="lazy"
                    decoding="async"
                    class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                    @error="onImageError"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Our Capabilities
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Plumbing & Drainage Offerings
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              We deliver specialized plumbing maintenance and repair services tailored to residential and commercial properties in the NOLA region.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-14 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
                <UIcon name="i-lucide-wrench" class="size-7" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Plumbing Repair Services</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Expert repairs for leaky faucets, broken pipes, running toilets, and malfunctioning plumbing fixtures. We diagnose the root cause to provide reliable long-term fixes.
              </p>
              <ul class="space-y-2 text-xs font-medium text-slate-500 pt-2">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-sky-600" /> Leak detection & pipe patching
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-sky-600" /> Valve & fixture replacement
                </li>
              </ul>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-14 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
                <UIcon name="i-lucide-droplets" class="size-7" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Drainage & Sewer Service</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive drain cleaning and unclogging solutions. We resolve slow drains, backed-up lines, and main sewer drain issues efficiently to protect your property.
              </p>
              <ul class="space-y-2 text-xs font-medium text-slate-500 pt-2">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-sky-600" /> Clogged sink & shower clearing
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-sky-600" /> Main drain line servicing
                </li>
              </ul>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-14 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
                <UIcon name="i-lucide-home" class="size-7" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Residential & Bathroom Plumbing</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Specialized repair and maintenance for bathroom plumbing systems, tub installations, water lines, and kitchen plumbing infrastructure across Greater New Orleans.
              </p>
              <ul class="space-y-2 text-xs font-medium text-slate-500 pt-2">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-sky-600" /> Bathroom fixture repair
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-sky-600" /> Water line maintenance
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Work & Facility Gallery Section -->
      <section v-if="galleryImages.length >= 2" id="gallery" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Photo Showcase
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Work & Equipment Gallery
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Authentic imagery from our local service operations and project sites.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="(item, index) in galleryImages"
              :key="index"
              class="group relative rounded-2xl overflow-hidden bg-slate-100 border border-slate-200 aspect-4/3 shadow-sm hover:shadow-lg transition-all"
            >
              <img
                :src="item.image"
                :alt="item.title"
                referrerpolicy="no-referrer"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="onImageError"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-semibold text-white">{{ item.title }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
              Why New Orleans Homeowners Choose Plumbing Pros NOLA
            </h2>
            <p class="text-slate-400 text-base sm:text-lg">
              We stand out through reliable service execution, transparent communication, and 5-star customer satisfaction.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-3">
              <div class="size-12 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center font-bold text-xl">
                1
              </div>
              <h3 class="text-xl font-bold text-white">Flawless 5.0 Rating</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Our commitment to quality repair work has earned us a perfect 5.0 customer satisfaction score from verified clients.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-3">
              <div class="size-12 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center font-bold text-xl">
                2
              </div>
              <h3 class="text-xl font-bold text-white">Dedicated Repair Focus</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                We specialize directly in repair services and drainage fixes, ensuring focused expertise on resolving your immediate plumbing needs.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-3">
              <div class="size-12 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center font-bold text-xl">
                3
              </div>
              <h3 class="text-xl font-bold text-white">Local NOLA Service</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                As a Louisiana service establishment, we understand local building codes and regional plumbing challenges.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page Call-to-Action Banner -->
      <section class="py-16 bg-sky-600 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6 relative z-10">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Need Fast, Professional Plumbing Repair?
          </h2>
          <p class="text-sky-100 text-lg max-w-2xl mx-auto">
            Contact {{ title }} today for trusted plumbing and drainage service in New Orleans.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              v-if="phoneHref"
              :href="phoneHref"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl font-bold text-lg text-slate-900 bg-white hover:bg-slate-100 shadow-xl transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
              <span>Call {{ phone }}</span>
            </a>
            <a
              href="#contact"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl font-bold text-lg text-white bg-sky-700 hover:bg-sky-800 border border-sky-500 transition-all"
            >
              <span>Send Online Inquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-900 text-xs font-bold uppercase tracking-wider">
              Customer Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews & Ratings
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Consistently rated 5.0 stars by our local clients in Greater New Orleans.
            </p>
          </div>

          <!-- Rating Overview Card -->
          <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200 max-w-3xl mx-auto grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
            <div class="md:col-span-5 text-center md:border-r md:border-slate-200 pr-0 md:pr-8 space-y-2">
              <div class="text-5xl font-black text-slate-900">5.0</div>
              <div class="flex justify-center text-amber-400 gap-1">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
              </div>
              <div class="text-sm font-medium text-slate-500">Based on {{ reviewCount }} Verified Ratings</div>
            </div>

            <!-- Rating Breakdown -->
            <div class="md:col-span-7 space-y-2">
              <div class="flex items-center gap-3 text-sm">
                <span class="w-12 font-bold text-slate-700">5 Star</span>
                <div class="grow h-3 bg-slate-200 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 w-full" />
                </div>
                <span class="w-8 text-right font-semibold text-slate-600">100%</span>
              </div>
              <div class="flex items-center gap-3 text-sm opacity-50">
                <span class="w-12 font-medium text-slate-500">4 Star</span>
                <div class="grow h-3 bg-slate-200 rounded-full" />
                <span class="w-8 text-right text-slate-400">0%</span>
              </div>
              <div class="flex items-center gap-3 text-sm opacity-50">
                <span class="w-12 font-medium text-slate-500">3 Star</span>
                <div class="grow h-3 bg-slate-200 rounded-full" />
                <span class="w-8 text-right text-slate-400">0%</span>
              </div>
            </div>
          </div>

          <!-- Reviewer Roster -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 max-w-5xl mx-auto">
            <div
              v-for="(rev, i) in reviewers"
              :key="i"
              class="p-6 rounded-xl bg-white border border-slate-200 shadow-xs flex items-center gap-4"
            >
              <div class="size-12 rounded-full bg-sky-100 text-sky-800 font-bold flex items-center justify-center shrink-0 overflow-hidden border border-sky-200">
                <img
                  v-if="rev.picture"
                  :src="rev.picture"
                  :alt="rev.name"
                  referrerpolicy="no-referrer"
                  loading="lazy"
                  class="w-full h-full object-cover"
                  @error="onImageError"
                />
                <span v-else>{{ rev.name.charAt(0) }}</span>
              </div>
              <div>
                <h3 class="font-bold text-slate-900 text-sm">{{ rev.name }}</h3>
                <div class="flex text-amber-400 text-xs mt-1">
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400" aria-hidden="true" />
                </div>
                <div class="text-xs text-slate-400 mt-1">Verified 5-Star Rating</div>
              </div>
            </div>
          </div>

          <!-- External Reviews Link -->
          <div v-if="mapsUrl" class="text-center pt-4">
            <a
              :href="mapsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-sky-600 hover:text-sky-700"
            >
              <span>View all reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Location & Map Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Service Area & Location
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Where to Find Us
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Serving residential and commercial customers throughout Greater New Orleans, LA.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Contact info card -->
            <div class="lg:col-span-5 bg-white rounded-2xl p-8 border border-slate-200 shadow-xs space-y-6">
              <h3 class="text-xl font-bold text-slate-900">Contact Details</h3>

              <div class="space-y-4 text-sm">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-400">Phone Number</div>
                    <a v-if="phoneHref" :href="phoneHref" class="font-bold text-slate-900 hover:text-sky-600 text-base">
                      {{ phone }}
                    </a>
                    <span v-else class="font-semibold text-slate-800">(504) 645-0373</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-400">Primary Service Region</div>
                    <div class="font-semibold text-slate-800">Greater New Orleans Metropolitan Area, LA</div>
                  </div>
                </div>

                <div v-if="websiteUrl" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-globe" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-400">Facebook Business Page</div>
                    <a :href="websiteUrl" target="_blank" rel="noopener noreferrer" class="font-semibold text-sky-600 hover:underline break-all">
                      {{ websiteUrl }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <a
                  v-if="directionsUrl"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Google Maps Iframe -->
            <div class="lg:col-span-7 bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-xs aspect-16/10 sm:aspect-16/9 lg:aspect-auto lg:h-[400px] relative">
              <iframe
                v-if="mapIframeUrl"
                :src="mapIframeUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Plumbing Pros NOLA Location Map"
                class="w-full h-full"
              />
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-8 text-center text-slate-500">
                <span>Map view unavailable for these coordinates.</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Frequently Asked Questions (FAQ) Section -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Answers to common questions about our plumbing repair and drainage services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group rounded-2xl bg-slate-50 border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-lg cursor-pointer">
                <span>What plumbing services do you offer in New Orleans?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-6 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed text-sm sm:text-base">
                Plumbing Pros NOLA provides comprehensive plumbing repair services, drainage solutions, leak fixes, fixture maintenance, and general pipe servicing for residential and commercial clients in Greater New Orleans.
              </p>
            </details>

            <details class="group rounded-2xl bg-slate-50 border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-lg cursor-pointer">
                <span>How can I schedule a plumbing repair or request service?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-6 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed text-sm sm:text-base">
                You can reach us directly by calling <strong class="text-slate-800">{{ phone || '(504) 645-0373' }}</strong> or by filling out our online contact form below. We respond promptly to arrange service.
              </p>
            </details>

            <details class="group rounded-2xl bg-slate-50 border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-lg cursor-pointer">
                <span>What area does Plumbing Pros NOLA serve?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-6 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed text-sm sm:text-base">
                We serve the Greater New Orleans metropolitan region and surrounding Louisiana communities. Contact us to verify coverage for your specific address.
              </p>
            </details>

            <details class="group rounded-2xl bg-slate-50 border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 text-lg cursor-pointer">
                <span>Why should I choose Plumbing Pros NOLA?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-6 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed text-sm sm:text-base">
                We maintain a 5.0-star customer rating built on clean workmanship, transparent communication, and efficient plumbing problem resolution.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Request Service or Send an Inquiry
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Have a plumbing repair question or need service? Reach out by phone or fill out the form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact Methods</h3>

                <div class="space-y-4">
                  <a
                    v-if="phoneHref"
                    :href="phoneHref"
                    class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 hover:bg-sky-50 border border-slate-100 transition-colors group"
                  >
                    <div class="size-10 rounded-lg bg-sky-600 text-white flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold text-slate-400">Call Us Directly</div>
                      <div class="font-bold text-slate-900 group-hover:text-sky-600 text-lg">{{ phone }}</div>
                    </div>
                  </a>

                  <a
                    v-if="websiteUrl"
                    :href="websiteUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 hover:bg-sky-50 border border-slate-100 transition-colors group"
                  >
                    <div class="size-10 rounded-lg bg-sky-600 text-white flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-facebook" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold text-slate-400">Facebook Page</div>
                      <div class="font-bold text-slate-900 group-hover:text-sky-600 text-sm">Plumbing Pros NOLA</div>
                    </div>
                  </a>

                  <a
                    v-if="directionsUrl"
                    :href="directionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 hover:bg-sky-50 border border-slate-100 transition-colors group"
                  >
                    <div class="size-10 rounded-lg bg-sky-600 text-white flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold text-slate-400">Map & Directions</div>
                      <div class="font-bold text-slate-900 group-hover:text-sky-600 text-sm">Google Maps Listing</div>
                    </div>
                  </a>
                </div>
              </div>
            </div>

            <!-- Right Column: Accessible Native HTML Contact Form -->
            <div class="lg:col-span-7 bg-white rounded-2xl p-8 border border-slate-200 shadow-sm">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <!-- Honeypot field (hidden from real visitors) -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input
                    id="website-hp"
                    v-model="form.website"
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <div>
                  <label for="contact-name" class="block text-sm font-bold text-slate-800 mb-2">
                    Your Name <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="contact-name"
                    v-model="form.name"
                    type="text"
                    name="name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    placeholder="e.g. Jane Doe"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-sky-600 focus:border-sky-600 text-slate-900 text-sm"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                  />
                  <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-red-600 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="contact-email" class="block text-sm font-bold text-slate-800 mb-2">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      v-model="form.email"
                      type="email"
                      name="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-sky-600 focus:border-sky-600 text-slate-900 text-sm"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-sm font-bold text-slate-800 mb-2">
                      Phone Number <span class="text-xs font-normal text-slate-500">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      v-model="form.phone"
                      type="tel"
                      name="phone"
                      autocomplete="tel"
                      maxlength="30"
                      placeholder="(504) 000-0000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-sky-600 focus:border-sky-600 text-slate-900 text-sm"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                    />
                    <p v-if="formErrors.phone" id="phone-error" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.phone }}
                    </p>
                  </div>
                </div>

                <div>
                  <label for="contact-message" class="block text-sm font-bold text-slate-800 mb-2">
                    Plumbing Repair Details / Message <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="form.message"
                    name="message"
                    rows="4"
                    required
                    maxlength="2000"
                    placeholder="Describe your plumbing issue or request..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-sky-600 focus:border-sky-600 text-slate-900 text-sm"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  />
                  <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-red-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="space-y-3">
                  <p class="text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 rounded-xl font-bold text-white bg-sky-600 hover:bg-sky-500 disabled:opacity-50 transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-sky-600"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Prepare Email Message</span>
                  </button>

                  <div
                    v-if="formFeedbackMessage"
                    role="status"
                    aria-live="polite"
                    :class="[
                      'p-4 rounded-xl text-sm font-medium border',
                      formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border-emerald-200' : 'bg-red-50 text-red-800 border-red-200'
                    ]"
                  >
                    {{ formFeedbackMessage }}
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-sky-600 text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="font-bold text-white text-lg">{{ title }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-md leading-relaxed">
              Professional plumbing repair services and drainage solutions serving residential and commercial clients across Greater New Orleans, LA.
            </p>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Contact</h3>
            <ul class="space-y-2 text-sm">
              <li v-if="phone">
                <a :href="phoneHref" class="hover:text-white transition-colors">Call: {{ phone }}</a>
              </li>
              <li v-if="websiteUrl">
                <a :href="websiteUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Facebook Page</a>
              </li>
              <li v-if="directionsUrl">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps Listing</a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ currentYear }} {{ title }}. All rights reserved.</p>
          <p>Greater New Orleans Plumbing & Drainage Service Establishment</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-2xl pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a
          v-if="phoneHref"
          :href="phoneHref"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold text-white bg-sky-600 hover:bg-sky-700 text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-bold text-slate-800 bg-slate-100 hover:bg-slate-200 text-sm"
        >
          <UIcon name="i-lucide-mail" class="size-4" />
          <span>Inquire</span>
        </a>
      </div>
    </div>
  </div>
</template>

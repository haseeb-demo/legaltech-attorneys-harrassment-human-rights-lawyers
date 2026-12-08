<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const EMBEDDED_DATA = {
  longitude: 74.3096101,
  input_id: "539bb479-00ab-49a4-a9b9-233f59e27e52",
  link: "https://www.google.com/maps/place/LegalTech+Attorneys+%28Harrassment+%26+Human+Rights+Lawyers%29/data=!4m7!3m6!1s0x391903a94ad5fde1:0x2c14588c8be96393!8m2!3d31.5576404!4d74.3096101!16s%2Fg%2F11pznfjy6n!19sChIJ4f3VSqkDGTkRk2Ppi4xYFCw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "3176260997869036435",
  title: "LegalTech Attorneys (Harrassment & Human Rights Lawyers)",
  categories: ["Law firm"],
  category: "Law firm",
  address: "Office #12, Ground Floor, Sadiq Centre, Lytton Road, Mozang Chungi, Lahore, 54000, Pakistan",
  open_hours: {},
  popular_times: {},
  web_site: "",
  phone: "+92 322 4894197",
  plus_code: "H855+3R Lahore, Pakistan",
  review_count: 4,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 4
  },
  latitude: 31.557640399999997,
  longtitude: 74.3096101,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x391903a94ad5fde1:0x2c14588c8be96393",
  street_view_url: "",
  place_id: "ChIJ4f3VSqkDGTkRk2Ppi4xYFCw",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "", name: "LegalTech Attorneys", link: "" },
  complete_address: {
    borough: "Mozang Chungi",
    street: "Office #12, Ground Floor, Sadiq Centre, Lytton Road",
    city: "Lahore",
    postal_code: "54000",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Faiq Fazal",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUrpaQHWztGhAZcIElnBiy9VepDc3eW-A-gpdEOMRfrO9mkbOg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Very nice experience. They are very professional and technically sound lawyers. Today I got the order in which we won our case and it would not have been possible without their help.\n\nI would strongly recommend anyone to hire them for their legal issues of any kind.",
      Images: null,
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUR1dHZTSlZREAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/108284040456911619193/reviews?hl=en-US",
      published_at: "2022-08-20T11:01:02.730717Z",
      text_original: "Very nice experience. They are very professional and technically sound lawyers. Today I got the order in which we won our case and it would not have been possible without their help.\n\nI would strongly recommend anyone to hire them for their legal issues of any kind.",
      text_translated: ""
    },
    {
      Name: "Bilal Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWsDwG-KJqsmQbEABnUh9lIhBk5UWFyblZimS18f3ToGZ52jFvx=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Hi guys, they helped my cousin sister is getting her right back in her property which was stuck in courts for a long time back.",
      Images: null,
      When: "4 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURlMVo3dmpRRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/112992349575321210981/reviews?hl=en-US",
      published_at: "2022-10-15T20:26:05.17316Z",
      text_original: "Hi guys, they helped my cousin sister is getting her right back in her property which was stuck in courts for a long time back.",
      text_translated: ""
    },
    {
      Name: "Faisal Fareed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLBuA35nGiEYrBFE6EGI6b1WEu0G8OieMXR-N4Tjk25oYEF6g=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thank you for the consultation. Your legal notice was enough to solve my problem.",
      Images: null,
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUMtd0lxTmNREAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/106602969244400784633/reviews?hl=en-US",
      published_at: "2022-10-24T08:39:15.064968Z",
      text_original: "Thank you for the consultation. Your legal notice was enough to solve my problem.",
      text_translated: ""
    },
    {
      Name: "Muhammad AbuBakr",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWz4Br_qPGTa2RjiACzEVtAlK5t5yTjuoQlRea1Io4pzhBR9tPc=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Very professional and customer supportive team.",
      Images: null,
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUR1X3ByYll3EAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/103160604712254736666/reviews?hl=en-US",
      published_at: "2022-08-22T04:13:03.003378Z",
      text_original: "Very professional and customer supportive team.",
      text_translated: ""
    }
  ],
  user_reviews_extended: null,
  emails: null
}

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || EMBEDDED_DATA)

const isMounted = ref(false)

const title = computed(() => cleanString(b.value?.title) || 'LegalTech Attorneys')
const category = computed(() => cleanString(b.value?.category) || 'Law firm')
const phone = computed(() => cleanString(b.value?.phone))
const rawAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mozang Chungi')
const postalCode = computed(() => cleanString(b.value?.complete_address?.postal_code))
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const mapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) return link
  return null
})

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const embedMapUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
  }
  if (rawAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(rawAddress.value)}&z=16&output=embed`
  }
  return null
})

const directionUrl = computed(() => {
  if (mapsUrl.value) return mapsUrl.value
  const lat = latitude.value
  const lng = longitude.value
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  if (rawAddress.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(rawAddress.value)}`
  }
  return null
})

const telLink = computed(() => {
  const p = phone.value
  if (!p) return null
  const cleaned = p.replace(/[^\d+]/g, '')
  return cleaned ? `tel:${cleaned}` : null
})

const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 4)

const rawReviews = computed(() => {
  const primary = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]
  const map = new Map<string, any>()
  for (const item of combined) {
    if (!item || typeof item !== 'object') continue
    const id = cleanString(item.review_id) || cleanString(item.Name) + cleanString(item.Description)
    if (id && !map.has(id)) {
      map.set(id, item)
    }
  }
  return Array.from(map.values())
})

const processedReviews = computed(() => {
  return rawReviews.value
    .map((r) => {
      const name = cleanString(r?.Name) || 'Client'
      const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
      const rating = safeNumber(r?.Rating) || safeNumber(r?.rating_float) || 5
      const profilePic = cleanString(r?.ProfilePicture)
      const date = cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short' }) : (cleanString(r?.When) || '')
      const initials = name.split(' ').map((n: string) => n[0]).join('').slice(0, 2).toUpperCase() || 'C'
      return {
        id: cleanString(r?.review_id) || String(Math.random()),
        name,
        text,
        rating,
        profilePic,
        date,
        initials,
        authorUrl: cleanString(r?.author_url)
      }
    })
    .filter((r) => r.text.length > 0)
    .slice(0, 6)
})

const brokenAvatars = ref<Record<string, boolean>>({})
function handleAvatarError(id: string) {
  brokenAvatars.value[id] = true
}

const practiceAreas = [
  {
    title: 'Harassment & Cyber Harassment Defense',
    icon: 'i-lucide-shield-alert',
    description: 'Specialized legal representation for individuals facing online or workplace harassment, ensuring strict enforcement of constitutional rights and protective laws.'
  },
  {
    title: 'Human Rights & Civil Liberties',
    icon: 'i-lucide-scale',
    description: 'Dedicated litigation to safeguard fundamental human rights, equality, and protection against unjust state or organizational actions.'
  },
  {
    title: 'Property & Real Estate Litigation',
    icon: 'i-lucide-home',
    description: 'Proven legal support in resolving long-standing property disputes, securing lawful possession, and safeguarding real estate titles.'
  },
  {
    title: 'Legal Notices & Dispute Resolution',
    icon: 'i-lucide-file-check-2',
    description: 'Crafting precise, technically sound legal notices designed to resolve complex disputes swiftly prior to court litigation.'
  },
  {
    title: 'Court Representation & Advocacy',
    icon: 'i-lucide-gavel',
    description: 'Rigorous trial legal defense and petition drafting aimed at securing favourable court orders and legal relief.'
  },
  {
    title: 'Legal Consultation & Guidance',
    icon: 'i-lucide-message-square-quote',
    description: 'Clear, confidential, and professional strategic advice tailor-made to clarify rights and outline legal courses of action.'
  }
]

const whyChooseUsPoints = [
  {
    title: 'Technically Sound Advocates',
    description: 'Clients praise our deep technical law expertise and legal strategy when handling complex cases.',
    icon: 'i-lucide-award'
  },
  {
    title: 'Proven Track Record of Results',
    description: 'Successfully secured court orders and recovered trapped property rights for our clients.',
    icon: 'i-lucide-check-circle-2'
  },
  {
    title: 'Effective Pre-Litigation Notices',
    description: 'Our tailored legal notices frequently resolve high-stakes disputes swiftly without lengthy trial delays.',
    icon: 'i-lucide-file-text'
  },
  {
    title: 'Client-Centered & Supportive',
    description: 'We treat every legal matter with utmost confidentiality, empathy, and responsive communication.',
    icon: 'i-lucide-users'
  }
]

const faqItems = [
  {
    question: 'What legal areas do LegalTech Attorneys specialize in?',
    answer: 'We specialize primarily in Harassment & Cyber Harassment cases, Human Rights litigation, Property Rights disputes, Legal Notice preparation, and general legal advice.'
  },
  {
    question: 'Where is your law office located in Lahore?',
    answer: 'Our office is located at Office #12, Ground Floor, Sadiq Centre, Lytton Road, Mozang Chungi, Lahore, 54000, Pakistan.'
  },
  {
    question: 'How can I schedule a legal consultation?',
    answer: 'You can contact us by calling +92 322 4894197 or sending an enquiry through our online legal contact form to request an appointment.'
  },
  {
    question: 'Can a legal notice solve my issue without going to court?',
    answer: 'Yes, as highlighted by our clients, a precise and legally sound legal notice sent by our attorneys often resolves disputes effectively without needing prolonged court proceedings.'
  },
  {
    question: 'Do you handle property disputes stuck in court?',
    answer: 'Yes, we have experience representing clients in recovering their lawful rights in property matters that have been stalled in litigation.'
  }
]

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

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

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const nameVal = form.value.name.trim()
  const emailVal = form.value.email.trim()
  const messageVal = form.value.message.trim()

  if (!nameVal) {
    errors.name = 'Please enter your full name.'
  } else if (nameVal.length > 100) {
    errors.name = 'Name must be under 100 characters.'
  }

  if (!emailVal) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailVal)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailVal.length > 254) {
    errors.email = 'Email must be under 254 characters.'
  }

  if (form.value.phone && form.value.phone.length > 30) {
    errors.phone = 'Phone number must be under 30 characters.'
  }

  if (!messageVal) {
    errors.message = 'Please provide details about your legal enquiry.'
  } else if (messageVal.length > 2000) {
    errors.message = 'Message must be under 2000 characters.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleContactSubmit() {
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened. If it did not, contact us directly at our phone number.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'legaltech.attorneys@example.com'
  const subject = `Legal Enquiry from ${form.value.name.trim()} via Website`
  const bodyLines = [
    `Sender Name: ${form.value.name.trim()}`,
    `Sender Email: ${form.value.email.trim()}`,
    form.value.phone.trim() ? `Sender Phone: ${form.value.phone.trim()}` : null,
    ``,
    `Legal Details:`,
    form.value.message.trim()
  ].filter(Boolean)

  const body = bodyLines.join('\n')
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = 'Your email app should have opened with your message ready. If it did not open, please call us directly at ' + (phone.value || '+92 322 4894197') + '.'
  } catch (err) {
    formStatus.value = 'error'
    formFeedback.value = 'Unable to launch your email app automatically. Please reach out via phone at ' + (phone.value || '+92 322 4894197') + '.'
  }
}

onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

const seoTitle = `${title.value} | ${category.value} in ${city.value}`
const seoDesc = `Professional Harassment & Human Rights Lawyers in Lahore. Providing legal advocacy, property dispute resolution, legal notices, and consultation.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useSchemaOrg([
  {
    '@type': 'LegalService',
    name: title.value,
    description: seoDesc,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: rawAddress.value || undefined,
      addressLocality: city.value,
      postalCode: postalCode.value || undefined,
      addressCountry: country.value
    },
    geo: (latitude.value !== null && longitude.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  }
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-800 selection:text-white"
    style="--brand: #1e3a8a; --brand-dark: #1b2e4b; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;"
  >
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-slate-900 text-white px-4 py-2 rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-blue-500"
    >
      Skip to main content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden">
            <div class="size-10 rounded-lg bg-(--brand) flex items-center justify-center text-white shadow-xs group-hover:bg-(--brand-dark) transition-colors">
              <UIcon name="i-lucide-scale" class="size-6 shrink-0" aria-hidden="true" />
            </div>
            <div class="flex flex-col">
              <span class="text-lg font-bold tracking-tight text-slate-900 leading-tight">LegalTech Attorneys</span>
              <span class="text-xs font-medium text-slate-500">Harassment & Human Rights Lawyers</span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Practice Areas</a>
            <a href="#why-us" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Why Choose Us</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Client Reviews</a>
            <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">FAQ</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
          </nav>

          <!-- Desktop Header CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a
              v-if="telLink"
              :href="telLink"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call Advocate</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors"
            >
              <span>Book Consultation</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button
            type="button"
            class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a
          href="#why-us"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Client Reviews
        </a>
        <a
          href="#faq"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Contact
        </a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a
            v-if="telLink"
            :href="telLink"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg text-base font-semibold text-white bg-(--brand)"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ phone || '+92 322 4894197' }}</span>
          </a>
          <a
            href="#contact"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg text-base font-semibold text-slate-800 bg-slate-100"
            @click="closeMobileMenu"
          >
            <span>Request Consultation</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <!-- Subtle Pattern Background -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px]" aria-hidden="true"></div>
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-800/80 border border-slate-700 text-xs font-semibold text-blue-300">
                <UIcon name="i-lucide-shield-check" class="size-4" aria-hidden="true" />
                <span>Advocates & Legal Consultants • {{ city }}, {{ country }}</span>
              </div>
              
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white text-balance leading-tight">
                LegalTech Attorneys
                <span class="block text-blue-400 text-2xl sm:text-3xl lg:text-4xl font-semibold mt-2">
                  Harassment & Human Rights Lawyers
                </span>
              </h1>

              <p class="text-base sm:text-lg text-slate-300 max-w-2xl text-pretty leading-relaxed">
                Dedicated legal defense and advocacy in Lahore. We specialize in harassment cases, fundamental human rights protection, property litigation, and crafting effective legal notices to protect your legal standing.
              </p>

              <!-- Star Rating Bar -->
              <div class="flex items-center gap-4 py-2">
                <div class="flex items-center text-amber-400 gap-0.5">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <div class="text-sm text-slate-300 font-medium">
                  <strong class="text-white font-bold">5.0 / 5.0 Rating</strong> based on verified client reviews
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-slate-900 bg-white hover:bg-slate-100 transition-colors shadow-md text-center"
                >
                  <span>Request Legal Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" aria-hidden="true" />
                </a>

                <a
                  v-if="telLink"
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-blue-600 hover:bg-blue-700 transition-colors shadow-xs text-center"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>
            </div>

            <!-- Hero Feature Box -->
            <div class="lg:col-span-5">
              <div class="bg-slate-800/90 border border-slate-700/80 rounded-2xl p-6 sm:p-8 shadow-xl space-y-6">
                <h2 class="text-xl font-bold text-white flex items-center gap-2 border-b border-slate-700 pb-4">
                  <UIcon name="i-lucide-file-text" class="size-6 text-blue-400 shrink-0" aria-hidden="true" />
                  <span>Office & Legal Details</span>
                </h2>

                <dl class="space-y-4 text-sm">
                  <div>
                    <dt class="text-slate-400 text-xs font-semibold uppercase tracking-wider">Primary Practice Focus</dt>
                    <dd class="text-slate-200 font-medium mt-1">Harassment Law, Human Rights Protection, Property Disputes & Pre-litigation Legal Notices</dd>
                  </div>

                  <div>
                    <dt class="text-slate-400 text-xs font-semibold uppercase tracking-wider">Office Location</dt>
                    <dd class="text-slate-200 font-medium mt-1">
                      {{ rawAddress }}
                    </dd>
                  </div>

                  <div>
                    <dt class="text-slate-400 text-xs font-semibold uppercase tracking-wider">Direct Phone Consultation</dt>
                    <dd class="text-blue-300 font-bold mt-1 text-base">
                      {{ phone }}
                    </dd>
                  </div>

                  <div>
                    <dt class="text-slate-400 text-xs font-semibold uppercase tracking-wider">Consultation Availability</dt>
                    <dd class="text-slate-200 font-medium mt-1">
                      Available for scheduled in-person and phone legal consultations
                    </dd>
                  </div>
                </dl>

                <div class="pt-2 border-t border-slate-700">
                  <a
                    href="#contact"
                    class="block w-full text-center py-2.5 rounded-lg text-sm font-semibold bg-slate-700 hover:bg-slate-600 text-white transition-colors"
                  >
                    Send Direct Enquiry
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Key Metrics / Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand)">5.0 / 5</div>
              <div class="text-xs sm:text-sm text-slate-600 font-medium mt-1">Client Satisfaction</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand)">100%</div>
              <div class="text-xs sm:text-sm text-slate-600 font-medium mt-1">5-Star Google Reviews</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand)">Technically Sound</div>
              <div class="text-xs sm:text-sm text-slate-600 font-medium mt-1">Proven Court Advocates</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand)">Lahore</div>
              <div class="text-xs sm:text-sm text-slate-600 font-medium mt-1">Sadiq Centre, Lytton Road</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-100 text-blue-900 text-xs font-semibold">
                <UIcon name="i-lucide-info" class="size-4" aria-hidden="true" />
                <span>About LegalTech Attorneys</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Professional Legal Representation Built on Technical Excellence
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                LegalTech Attorneys is a law practice located in Mozang Chungi, Lahore, dedicated to providing sound legal guidance and strong advocacy. Our firm specializes in protecting individuals facing harassment, defending constitutional human rights, and resolving complex property disputes.
              </p>
              <p class="text-base text-slate-600 leading-relaxed">
                Client feedback highlights our technical proficiency in courtroom litigation and pre-trial procedures. From drafting decisive legal notices that resolve disputes out of court to securing favorable court orders in ongoing property trials, we prioritize client rights and confidential legal counsel.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3 rounded-lg bg-white border border-slate-200">
                  <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Confidential Defense</h3>
                    <p class="text-xs text-slate-500">Protection for harassment & sensitive personal matters.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-3 rounded-lg bg-white border border-slate-200">
                  <UIcon name="i-lucide-scale" class="size-6 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Proven Court Orders</h3>
                    <p class="text-xs text-slate-500">Effective advocacy securing legal victories in court.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Information Card -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" aria-hidden="true" />
                  <span>Office Location & Access</span>
                </h3>
                
                <div class="space-y-4 text-sm text-slate-600">
                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <UIcon name="i-lucide-building-2" class="size-5 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Street Address</strong>
                      <span>{{ rawAddress }}</span>
                    </div>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <UIcon name="i-lucide-navigation" class="size-5 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Borough & City</strong>
                      <span>{{ borough }}, {{ city }}, {{ postalCode }}</span>
                    </div>
                  </div>

                  <div v-if="phone" class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Direct Telephone</strong>
                      <a :href="telLink || '#'" class="text-(--brand) font-bold hover:underline">{{ phone }}</a>
                    </div>
                  </div>
                </div>

                <a
                  v-if="directionUrl"
                  :href="directionUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas / Services -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand)">Legal Services</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Practice Areas & Legal Solutions</p>
            <p class="text-base text-slate-600">
              Offering legal counsel tailored to your specific situation, focused on protecting your legal rights and securing clear legal remedies.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="area in practiceAreas"
              :key="area.title"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200 hover:border-slate-300 transition-all hover:shadow-md flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-blue-100 text-(--brand) flex items-center justify-center">
                  <UIcon :name="area.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">{{ area.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ area.description }}</p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60">
                <a
                  href="#contact"
                  class="inline-flex items-center gap-1.5 text-xs font-bold text-(--brand) hover:text-(--brand-dark)"
                >
                  <span>Enquire about this area</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="scroll-mt-24 py-16 lg:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-blue-400">Our Strengths</h2>
            <p class="text-3xl sm:text-4xl font-extrabold tracking-tight">Why Clients Trust LegalTech Attorneys</p>
            <p class="text-base text-slate-300">
              Supported by client reviews highlighting professional dedication and technical competence.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="point in whyChooseUsPoints"
              :key="point.title"
              class="bg-slate-800/80 rounded-2xl p-6 border border-slate-700/80 space-y-4"
            >
              <div class="size-10 rounded-lg bg-blue-900/60 text-blue-400 flex items-center justify-center">
                <UIcon :name="point.icon" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-white">{{ point.title }}</h3>
              <p class="text-sm text-slate-300 leading-relaxed">{{ point.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-100 text-blue-900 text-xs font-semibold">
              <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" aria-hidden="true" />
              <span>Verified Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Selected Client Reviews</h2>
            <p class="text-base text-slate-600">
              Read authentic feedback from individuals who have worked with LegalTech Attorneys.
            </p>

            <div class="flex items-center justify-center gap-3 pt-2">
              <div class="flex items-center text-amber-400">
                <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="text-lg font-bold text-slate-900">5.0 Out of 5.0</span>
              <span class="text-sm text-slate-500">({{ reviewCount }} Client Ratings)</span>
            </div>
          </div>

          <div v-if="processedReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="rev in processedReviews"
              :key="rev.id"
              class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <!-- Header with Avatar and Name -->
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full overflow-hidden bg-slate-200 shrink-0 flex items-center justify-center text-slate-700 font-bold text-base border border-slate-300">
                    <img
                      v-if="rev.profilePic && !brokenAvatars[rev.id]"
                      :src="rev.profilePic"
                      :alt="rev.name"
                      class="size-full object-cover"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleAvatarError(rev.id)"
                    />
                    <span v-else>{{ rev.initials }}</span>
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-slate-900">{{ rev.name }}</h3>
                    <div class="flex items-center gap-2 mt-0.5">
                      <div class="flex items-center text-amber-400">
                        <UIcon v-for="star in rev.rating" :key="star" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                      </div>
                      <span v-if="rev.date" class="text-xs text-slate-400">{{ rev.date }}</span>
                    </div>
                  </div>
                </div>

                <!-- Review Text -->
                <p
                  class="text-sm text-slate-600 leading-relaxed"
                  :class="{ 'line-clamp-4': !expandedReviews[rev.id] && rev.text.length > 200 }"
                >
                  "{{ rev.text }}"
                </p>

                <button
                  v-if="rev.text.length > 200"
                  type="button"
                  class="text-xs font-bold text-(--brand) hover:underline"
                  @click="toggleReviewExpand(rev.id)"
                >
                  {{ expandedReviews[rev.id] ? 'Show Less' : 'Read Full Review' }}
                </button>
              </div>

              <div class="pt-4 mt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Client Feedback</span>
                <a
                  v-if="rev.authorUrl"
                  :href="rev.authorUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="hover:text-slate-600 underline"
                >
                  View on Google
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand)">Questions & Answers</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Frequently Asked Questions</p>
            <p class="text-base text-slate-600">Find quick answers regarding our practice areas, consultations, and office details.</p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group border border-slate-200 rounded-xl bg-slate-50 transition-colors [&[open]]:bg-white [&[open]]:border-slate-300"
            >
              <summary class="flex items-center justify-between p-5 text-left font-bold text-slate-900 cursor-pointer list-none focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-xl">
                <span class="text-base pr-4">{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 shrink-0 transition-transform group-open:rotate-180" aria-hidden="true" />
              </summary>
              <div class="px-5 pb-5 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                {{ item.answer }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Location & Interactive Google Map -->
      <section id="location" class="py-16 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
            <div>
              <h2 class="text-2xl font-bold text-slate-900">Office Location</h2>
              <p class="text-sm text-slate-600 mt-1">{{ rawAddress }}</p>
            </div>
            <a
              v-if="directionUrl"
              :href="directionUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors self-start md:self-auto shrink-0"
            >
              <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
              <span>Open Directions in Maps</span>
            </a>
          </div>

          <div v-if="embedMapUrl" class="w-full h-80 sm:h-96 rounded-2xl overflow-hidden border border-slate-300 shadow-xs bg-slate-200">
            <iframe
              :src="embedMapUrl"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              title="LegalTech Attorneys Location Map"
            ></iframe>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Information Left Column -->
            <div class="lg:col-span-5 space-y-8">
              <div>
                <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand)">Get In Touch</h2>
                <p class="text-3xl font-extrabold text-slate-900 tracking-tight mt-2">Request a Legal Consultation</p>
                <p class="text-base text-slate-600 mt-3 leading-relaxed">
                  Have a legal matter regarding harassment, human rights, or property rights? Contact us directly or send an enquiry.
                </p>
              </div>

              <div class="space-y-6 text-sm text-slate-700">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <div class="size-10 rounded-lg bg-blue-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Direct Telephone</h3>
                    <p class="text-slate-600 mt-0.5">Call for legal consultations and enquiries</p>
                    <a v-if="telLink" :href="telLink" class="inline-block text-base font-bold text-(--brand) hover:underline mt-1">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <div class="size-10 rounded-lg bg-blue-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-building" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Law Chamber Address</h3>
                    <p class="text-slate-600 mt-0.5 leading-relaxed">
                      {{ rawAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <div class="size-10 rounded-lg bg-blue-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Consultation Hours</h3>
                    <p class="text-slate-600 mt-0.5">Consultations available by phone appointment.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Right Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900">Send an Enquiry</h3>
                <p class="text-xs text-slate-500 mt-1 mb-6">
                  Fill out the details below. This form opens your email app with your message ready to send.
                </p>

                <!-- Feedback Banner -->
                <div
                  v-if="formFeedback"
                  class="mb-6 p-4 rounded-xl text-sm font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 border border-emerald-200 text-emerald-800' : 'bg-rose-50 border border-rose-200 text-rose-800'"
                  aria-live="polite"
                >
                  {{ formFeedback }}
                </div>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Do not fill this</label>
                    <input id="website-hp" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <!-- Name Field -->
                  <div>
                    <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Full Name <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="form.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-colors"
                      :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 font-medium mt-1">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Field -->
                  <div>
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="contact-email"
                      v-model="form.email"
                      type="email"
                      name="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-colors"
                      :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 font-medium mt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Field -->
                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Phone Number (Optional)
                    </label>
                    <input
                      id="contact-phone"
                      v-model="form.phone"
                      type="tel"
                      name="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-colors"
                    />
                  </div>

                  <!-- Message Field -->
                  <div>
                    <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Legal Case Details / Enquiry <span class="text-rose-600">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="form.message"
                      name="message"
                      rows="4"
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-colors"
                      :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 font-medium mt-1">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <div class="pt-2">
                    <button
                      type="submit"
                      class="w-full h-12 inline-flex items-center justify-center gap-2 px-6 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs disabled:opacity-50"
                      :disabled="formStatus === 'sending'"
                    >
                      <UIcon name="i-lucide-send" class="size-4" aria-hidden="true" />
                      <span>Prepare Email Enquiry</span>
                    </button>
                    <p class="text-xs text-center text-slate-500 mt-2">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8">
          <div class="md:col-span-6 space-y-4">
            <div class="flex items-center gap-3 text-white">
              <div class="size-8 rounded-lg bg-blue-600 flex items-center justify-center text-white">
                <UIcon name="i-lucide-scale" class="size-5" aria-hidden="true" />
              </div>
              <span class="text-lg font-bold">LegalTech Attorneys</span>
            </div>
            <p class="text-sm text-slate-400 max-w-md leading-relaxed">
              Advocates specializing in Harassment Law, Human Rights Defense, Property Litigation, and Legal Advice in Lahore, Pakistan.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <strong class="block text-xs font-bold uppercase tracking-wider text-slate-200">Quick Navigation</strong>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Office</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-3">
            <strong class="block text-xs font-bold uppercase tracking-wider text-slate-200">Legal Office</strong>
            <p class="text-sm text-slate-400 leading-relaxed">
              {{ rawAddress }}
            </p>
            <p v-if="phone" class="text-sm text-blue-400 font-bold">
              {{ phone }}
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Lahore Advocates & Legal Consultants</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a
        v-if="telLink"
        :href="telLink"
        class="flex-1 h-11 inline-flex items-center justify-center gap-2 rounded-xl text-sm font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
        <span>Call Now</span>
      </a>

      <a
        href="#contact"
        class="flex-1 h-11 inline-flex items-center justify-center gap-2 rounded-xl text-sm font-bold text-slate-800 bg-slate-100 hover:bg-slate-200 transition-colors"
      >
        <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>

<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Embedded business data fallback
const initialData = {
  title: 'YZee Events',
  category: 'Event management company',
  categories: [
    'Event management company',
    'Catering food and drink supplier',
    'Event planner',
    'Event venue',
    'Musician',
    'Photography service',
    'Restaurant',
    'Wedding photographer',
    'Wedding planner',
    'Wedding service'
  ],
  description: 'YZee Events is a premier event management and wedding planning company in Rawalpindi & Islamabad, specializing in bespoke decor, lawn setups, birthday celebrations, lighting, and catering.',
  address: 'Paradise Commercial, Ground floor, Omnia Heghts, Islamabad, Phase IV, Rawalpindi, 46220, Pakistan',
  complete_address: {
    street: 'Paradise Commercial, Ground floor, Omnia Heghts, Islamabad',
    borough: 'Phase IV',
    city: 'Rawalpindi',
    state: '',
    postal_code: '46220',
    country: 'PK'
  },
  latitude: 33.5439256,
  longitude: 73.1151337,
  longtitude: 73.1151337,
  phone: '+92 328 5388662',
  web_site: '',
  link: 'https://www.google.com/maps/place/YZee+Events/data=!4m7!3m6!1s0x38dfedaac53d5fd9:0x14c857d462d605dc!8m2!3d33.5439256!4d73.1151337!16s%2Fg%2F11myl5rks6!19sChIJ2V89xart3zgR3AXWYtRXyBQ?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Monday: ['9 AM–3 AM'],
    Tuesday: ['9 AM–3 AM'],
    Wednesday: ['9 AM–4 AM'],
    Thursday: ['9 AM–4 AM'],
    Friday: ['9 AM–4 AM'],
    Saturday: ['9 AM–4 AM'],
    Sunday: ['9 AM–4 AM']
  },
  timezone: 'Asia/Karachi',
  review_count: 43,
  review_rating: 4.9,
  reviews_per_rating: {
    '1': 1,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 42
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLeYUfQbmBP_J3pYVKpJz_MmCRKNt_t9sxXY-T1MooG9d4md7CbJsayMPK-4M3E5VBYDV2mjF2MnD5Sw9C0PzJndZLYLGGGotEG9GNwd2O7P5EY1MhQ4EUtFgvpaj2aIlXx7IF6QpDj75qR-=w408-h544-k-no',
  order_online: [
    {
      link: 'https://wa.me/+923135306800',
      source: 'wa.me'
    }
  ],
  user_reviews: [
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2t4MVducHphalI1Tmw5VGVtaHBhVVoxWWw5WlZWRRAB',
      Name: 'Abdul Qasim',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWPIUcIv_Tao5B2XAVAzLhQQxoaqq1fQ1S-lDhrSQcN2hmyspM=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I recently hired Yzee Event for my daughter’s birthday party, and I’m really happy with their work. The decoration was absolutely beautiful, and everything looked neat, elegant, and professional. Mr. Mirza Zeeshan was very cooperative and made sure everything was arranged perfectly. The prices were also very reasonable considering the quality of work. We really loved the overall setup and had a wonderful experience with Yzee Event. Highly recommended!',
      text_original: 'I recently hired Yzee Event for my daughter’s birthday party, and I’m really happy with their work. The decoration was absolutely beautiful, and everything looked neat, elegant, and professional. Mr. Mirza Zeeshan was very cooperative and made sure everything was arranged perfectly. The prices were also very reasonable considering the quality of work. We really loved the overall setup and had a wonderful experience with Yzee Event. Highly recommended!',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdq56jG5P4dypkQxBwAG8GRqLWbv5kLFu7g4LKuim0Rxi1fygkrziVo2I-MdWWYPUkaxU1T2asgRFrZz4DBOenw84nsKzKKIwXtwcMfKR7aIR1RP4gKM28-AETtKRhYZ0SGzkV1WBURdYk=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfbjgTi6VfVSswGHqO504iROC6stmYnNaD2sWwdb4BKy3THHdj8YrRGTUmvk51TXltX3njWK9ZK6ETTCH3QWzG2mRuqSv-5tWK-1DcwSIu_V6B9eCyunbedV0s--zkJt35m29TrOuqLrOQ9=k-no'
      ],
      When: '3 months ago',
      published_at: '2026-08-31T12:09:39.347164Z'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT21wbVRESldjVkJuVmxWbWIwVnpURmhLZEVaSGQxRRAB',
      Name: 'inam shafqat',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjV48rb5xiyDkwj4g6cEs0gEKym5M6p50LACzShal16py_buNW_H=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Yzee Events delivered an absolutely spectacular experience! From our very first consultation, Mirza Zeeshan Baig proved to be an incredibly visionary, professional, and dedicated leader. He listens closely to your ideas and elevates them into something truly magical.\nThe attention to detail by the Yzee Events team is unmatched. The decor, the timing, the management, and the overall ambiance were perfect. They handled everything seamlessly, allowing us to completely relax and enjoy our special day without a single worry.\nIf you want an event that is stress-free, breathtaking, and memorable, I highly recommend Yzee Events. Thank you, Mirza Zeeshan Baig, for your outstanding leadership and for making our dream event a reality!',
      text_original: 'Yzee Events delivered an absolutely spectacular experience! From our very first consultation, Mirza Zeeshan Baig proved to be an incredibly visionary, professional, and dedicated leader. He listens closely to your ideas and elevates them into something truly magical.\nThe attention to detail by the Yzee Events team is unmatched. The decor, the timing, the management, and the overall ambiance were perfect. They handled everything seamlessly, allowing us to completely relax and enjoy our special day without a single worry.\nIf you want an event that is stress-free, breathtaking, and memorable, I highly recommend Yzee Events. Thank you, Mirza Zeeshan Baig, for your outstanding leadership and for making our dream event a reality!',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLexokJGO84JC1ib5mcb_m2qRkgJMA4CafuHkQiSJaP6bhPNgliAh-Aad350Eh11Y3cef6_1JpDk6vv3lHkHEwLBez5UVdBbH1rj8udvnwzNo54qVrh75314dnUKz4StuLwqh2qhiaa1OjuN=k-no'
      ],
      When: 'a month ago',
      published_at: '2026-10-31T19:45:33.955417Z'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xRM1J6SlFVVE42WjJ4YVRERkpia1F5VnpkSVlVRRAB',
      Name: 'Momina Haroon',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjX8cRythztrVb3OxfFMVLLq8sal1NqYx4-NfhkLCAkZ-oWKZO3xBA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I hired them to handle the decor for my birthday dinner setup (hosting 30 guests), and they completely exceeded my expectations! From the initial planning to the final execution on the lawn, the team was professional, punctual, and an absolute joy to work with.\nThe lighting, table settings, and overall aesthetic were breathtaking and created the exact warm, elegant vibe I was hoping for. All of my guests couldn\'t stop talking about how stunning everything looked. If you want stress-free, high-quality event styling that truly delivers, look no further. Highly recommended! 🎉✨',
      text_original: 'I hired them to handle the decor for my birthday dinner setup (hosting 30 guests), and they completely exceeded my expectations! From the initial planning to the final execution on the lawn, the team was professional, punctual, and an absolute joy to work with.\nThe lighting, table settings, and overall aesthetic were breathtaking and created the exact warm, elegant vibe I was hoping for. All of my guests couldn\'t stop talking about how stunning everything looked. If you want stress-free, high-quality event styling that truly delivers, look no further. Highly recommended! 🎉✨',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLeM22lfGbMW2b7GQpy4LrMx1VanNQ3lV6pYqiNdp5kQbHecjOnuuj5OaNo0PTzGsw5XmvbWAXw93onG2Nj3zxjOOqxNmYs1lGsQIStwRqQ8r4Dxz0htVLgnc2SQnIlgKVZZJPw0Kt4gl1Sa=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLd1oe1ePPFZ6CG5vhbnf6tEhPppXyNCnTi2po0WkdoaU18LjUdfaN94GdGw8luWqit0FyFZfQdw-rg16EFlkMfUdi19DYokuoKlsFEjI8PiEL6Rf9-xPzfH-iNgEKlEggW-SJR_zhb6zROh=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcQ9Gd5NM_7K1sX5N9RQfohFdlKhYJfhDrchVWoYknTMO1Zqt49y8bF4P1AqH_6OL8qwDjSnUdmwt-rfCg636JqimN8PFgD50RxUwjR8pJhPuCD-ZZpQ-tkRIQriXjiKbIDb96LbcgglkpL=k-no'
      ],
      When: '4 months ago',
      published_at: '2026-07-29T19:02:16.768209Z'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2pSUGFEUlZTbWxGTURORlRERndSa2xGZVhadmRHYxAB',
      Name: 'Bilal Ahmed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLCHodr8K18jP9HYEQkNWfJz6S947waRFN4aYPBljB-n13MJ7OQ=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Outstanding experience! The decor was exactly what we envisioned and went far beyond our expectations. Everything looked stunning, and Mr. Zeeshan was incredibly professional. Highly recommended!',
      text_original: 'Outstanding experience! The decor was exactly what we envisioned and went far beyond our expectations. Everything looked stunning, and Mr. Zeeshan was incredibly professional. Highly recommended!',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdozrUJPDDHXccRrONRXCfBvQzst4R10OZMDn5VP0iSVLTe-YQHJwB6B_LZuwDBPSmKWZPlqOeBhD6FOClJOcvNevNSmnkLCjj36D2YwgKVSRUPLapzuZzYXnupD-U9m2BxA-qrSuey5IB7=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcRZ5tdT_LuvlFGPfbuYTXkVAMuzBRNPcW19troTSNk9u9fpUns6L7taP5ND6TTv4kBKukmxo1XS6VDCzgb6JaTq6jlUZIPhS1bjFRsn8Bw0sDk2dIbAMoa2ggdVFFSqk1DYmMzJ-_buME=k-no'
      ],
      When: 'a month ago',
      published_at: '2026-10-04T20:22:21.505774Z'
    },
    {
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xCNFRucHlaVGxDWmxSSGFHSldiek5oV1MxWmJFRRAB',
      Name: 'Asif Ali Khayali Ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIU0q7YO3QIxac385_e3ZWaf5hTCV-emYCzstg2QrXU1X1hKg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Hiring YZee Events was the absolute best decision we made for our event! From start to finish, they turned our vision into an unforgettable reality. Everything was handled with incredible professionalism, creativity, and attention to detail from the stunning decor and lighting to the seamless coordination on the big day.',
      text_original: 'Hiring YZee Events was the absolute best decision we made for our event! From start to finish, they turned our vision into an unforgettable reality. Everything was handled with incredible professionalism, creativity, and attention to detail from the stunning decor and lighting to the seamless coordination on the big day.',
      Images: [],
      When: 'a week ago',
      published_at: '2026-11-24T14:33:59.230116Z'
    }
  ]
}

// Fetch live data with fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single computed data source
const b = computed(() => {
  return live.value || initialData
})

// Clean string helper
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

// Safe array helper
function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

// Defensive number helper
function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Format date helper
function formatDate(dateStr: unknown): string {
  if (typeof dateStr !== 'string' || !dateStr) return ''
  try {
    const d = new Date(dateStr)
    if (isNaN(d.getTime())) return ''
    return d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
  } catch {
    return ''
  }
}

// Page Metadata
const businessTitle = computed(() => cleanString(b.value?.title) || 'YZee Events')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Event Management Company')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Rawalpindi')
const businessPhone = computed(() => cleanString(b.value?.phone))
const whatsappUrl = computed(() => cleanString(b.value?.order_online?.[0]?.link) || 'https://wa.me/+923135306800')
const mapsUrl = computed(() => cleanString(b.value?.link))
const rawRating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 43)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | Event Management & Wedding Planner in ${businessCity.value}`,
  description: `${businessTitle.value} provides expert event management, wedding planning, lawn setups, birthday decor, lighting, and catering in ${businessCity.value} & Islamabad. Rated ${rawRating.value}/5 with ${reviewCount.value}+ reviews.`,
  ogTitle: `${businessTitle.value} | Premier Event Management & Wedding Planner`,
  ogDescription: `Transform your weddings, birthdays, and special dinners into unforgettable memories with ${businessTitle.value} in ${businessCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Event Management & Wedding Planner`,
  twitterDescription: `Bespoke decor, lawn setups, lighting, and catering services in ${businessCity.value}.`
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: `${businessTitle.value} Homepage`
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'EventVenue',
    name: businessTitle.value,
    telephone: businessPhone.value || undefined,
    url: whatsappUrl.value,
    image: cleanString(b.value?.thumbnail) || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || cleanString(b.value?.address),
      addressLocality: businessCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) || 33.5439256,
      longitude: safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 73.1151337
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rawRating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mobile Menu state
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Client-side timezone & Today's hours logic
const todayName = ref<string>('')

onMounted(() => {
  try {
    const now = new Date()
    const options: Intl.DateTimeFormatOptions = { weekday: 'Long', timeZone: cleanString(b.value?.timezone) || 'Asia/Karachi' }
    const formatter = new Intl.DateTimeFormat('en-US', options)
    todayName.value = formatter.format(now)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }

  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeyDown)
  onUnmounted(() => {
    window.removeEventListener('keydown', handleKeyDown)
  })
})

// Image handling & Gallery derivation
const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  brokenImages.value[url] = true
}

// Extract real review images for the gallery
const galleryItems = computed(() => {
  const list: Array<{ url: string; author: string; caption: string }> = []
  
  // Include main thumbnail if valid
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !brokenImages.value[thumb]) {
    list.push({
      url: thumb,
      author: 'YZee Events',
      caption: 'Signature Event Decor Setup'
    })
  }

  // Iterate user reviews
  const reviews = safeArray<any>(b.value?.user_reviews)
  for (const r of reviews) {
    const imgs = safeArray<string>(r?.Images)
    const author = cleanString(r?.Name) || 'Client Setup'
    for (const img of imgs) {
      const cleanImg = cleanString(img)
      if (cleanImg && !brokenImages.value[cleanImg] && !list.some(item => item.url === cleanImg)) {
        list.push({
          url: cleanImg,
          author,
          caption: `Event setup shared by ${author}`
        })
      }
    }
  }
  return list.slice(0, 9)
})

// Contact Form State & Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: ''
})
const honeypot = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

function submitContactForm() {
  formError.value = ''
  
  // Honeypot protection check
  if (honeypot.value) {
    formStatus.value = 'success'
    return
  }

  const nameTrim = form.name.trim()
  const emailTrim = form.email.trim()
  const phoneTrim = form.phone.trim()
  const messageTrim = form.message.trim()

  if (!nameTrim) {
    formError.value = 'Please provide your full name.'
    return
  }
  if (nameTrim.length > 100) {
    formError.value = 'Name must be under 100 characters.'
    return
  }

  if (!emailTrim || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailTrim)) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (emailTrim.length > 254) {
    formError.value = 'Email address is too long.'
    return
  }

  if (phoneTrim && phoneTrim.length > 30) {
    formError.value = 'Phone number must be under 30 characters.'
    return
  }

  if (!messageTrim) {
    formError.value = 'Please type your message or event requirements.'
    return
  }
  if (messageTrim.length > 2000) {
    formError.value = 'Message must be under 2000 characters.'
    return
  }

  formStatus.value = 'sending'

  // Build Mailto link
  const recipient = 'info@yzeeevents.example' // Direct fallback recipient
  const subject = encodeURIComponent(`Event Inquiry from ${nameTrim} via Website`)
  let bodyText = `Name: ${nameTrim}\nEmail: ${emailTrim}`
  if (phoneTrim) bodyText += `\nPhone: ${phoneTrim}`
  bodyText += `\n\nEvent Details / Message:\n${messageTrim}`

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formError.value = 'Unable to launch your email client automatically. Please contact us directly using WhatsApp or Phone.'
  }
}

// Current Year
const currentYear = new Date().getFullYear()

// Services offer breakdown derived from categories & reviews
const servicesList = [
  {
    title: 'Wedding Planning & Stage Decor',
    desc: 'Complete wedding coordination, breathtaking stage setups, floral decor, lighting design, and thematic entrance styling for your special day.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Lawn & Outdoor Dinner Setups',
    desc: 'Elegant lawn decor, ambient lighting, custom table arrangements, and cozy outdoor dinner settings tailored for intimate or grand gatherings.',
    icon: 'i-lucide-flower-2'
  },
  {
    title: 'Birthday Parties & Private Celebrations',
    desc: 'Fun, luxurious, and stress-free birthday styling. From themed backdrops to table accessories and guest seating arrangements.',
    icon: 'i-lucide-cake'
  },
  {
    title: 'Catering & Dining Management',
    desc: 'Comprehensive food and beverage coordination, serving setups, menu curation, and professional hospitality staff management.',
    icon: 'i-lucide-utensils'
  },
  {
    title: 'Photography & Videography Service',
    desc: 'Capturing your precious moments with high-definition event photography, cinematic videography, and portrait setups.',
    icon: 'i-lucide-camera'
  },
  {
    title: 'Live Music & Entertainment',
    desc: 'Acoustic sound systems, musician bookings, traditional Qawwali nights, and sound management for a lively ambiance.',
    icon: 'i-lucide-music'
  }
]

// FAQ Items derived strictly from data
const faqList = [
  {
    question: 'How do I book YZee Events for my upcoming event?',
    answer: 'You can easily reach out to us by clicking the "Contact on WhatsApp" button or calling us directly at +92 328 5388662. We will arrange a personal consultation to discuss your venue, decor preferences, guest size, and theme.'
  },
  {
    question: 'Where is YZee Events located in Rawalpindi / Islamabad?',
    answer: 'Our ground-floor office is located at Paradise Commercial, Omnia Heights, Phase IV, Rawalpindi, Pakistan.'
  },
  {
    question: 'What types of events do you handle?',
    answer: 'We specialize in wedding ceremonies, reception stages, lawn dinner setups, birthday parties, catering food and drink supply, private dinner arrangements, photography services, and live entertainment.'
  },
  {
    question: 'What are your operating hours?',
    answer: 'We are open 7 days a week! Monday & Tuesday from 9:00 AM to 3:00 AM, and Wednesday through Sunday from 9:00 AM to 4:00 AM.'
  },
  {
    question: 'Do you offer customized decor packages based on budget?',
    answer: 'Yes! As highlighted by our clients in customer reviews, we work closely with you to understand your budget and aesthetic expectations, offering high-quality decor and stress-free execution at reasonable prices.'
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="
      --brand: #C59B27;
      --brand-dark: #A47E18;
      --brand-soft: #FAF6E9;
      --brand-ink: #664E0C;
    "
  >
    <!-- Skip to Content Link for Accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:font-semibold focus:shadow-md focus:rounded-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header / Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200/80 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Brand Logo / Title -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-linear-to-br from-(--brand) to-(--brand-dark) flex items-center justify-center text-white shadow-sm font-serif text-2xl font-bold tracking-wider group-hover:scale-105 transition-transform">
              Y
            </div>
            <div>
              <span class="font-serif text-2xl font-bold text-slate-900 tracking-tight block leading-tight">
                {{ businessTitle }}
              </span>
              <span class="text-xs uppercase tracking-widest text-amber-700 font-medium block">
                Events & Wedding Planner
              </span>
            </div>
          </a>

          <!-- Desktop Anchor Navigation -->
          <nav class="hidden md:flex items-center gap-1 lg:gap-2">
            <a href="#about" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">About</a>
            <a href="#services" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">Services</a>
            <a href="#gallery" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">Gallery</a>
            <a href="#why-us" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">Why Choose Us</a>
            <a href="#reviews" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">Reviews</a>
            <a href="#hours" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">Hours</a>
            <a href="#location" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">Location</a>
            <a href="#faq" class="px-3 py-2 text-sm font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-lg transition-colors">FAQ</a>
          </nav>

          <!-- Action Button Desktop -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="whatsappUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm hover:shadow-md transition-all active:scale-[0.98]"
            >
              <UIcon name="i-lucide-message-circle" class="size-4" />
              <span>Book on WhatsApp</span>
            </a>
          </div>

          <!-- Mobile Navigation Toggle -->
          <button 
            type="button"
            class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-2 shadow-lg"
      >
        <a href="#about" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">Services</a>
        <a href="#gallery" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">Gallery</a>
        <a href="#why-us" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">Why Choose Us</a>
        <a href="#reviews" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)">Contact Us</a>
        <div class="pt-2">
          <a 
            :href="whatsappUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-2 w-full px-4 py-3 rounded-xl font-medium text-base text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm"
          >
            <UIcon name="i-lucide-message-circle" class="size-5" />
            <span>Book on WhatsApp</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Page Content -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-slate-900 text-white pt-16 pb-24 md:pt-24 md:pb-32">
        <!-- Elegant subtle background pattern & glow -->
        <div class="absolute inset-0 opacity-25 bg-[radial-gradient(#C59B27_1px,transparent_1px)] [background-size:24px_24px] pointer-events-none"></div>
        <div class="absolute top-1/4 -right-20 size-96 bg-(--brand)/20 rounded-full blur-3xl pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Left Column: Copy & CTAs -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Category Badge & Rating Pill -->
              <div class="flex flex-wrap items-center gap-3">
                <UBadge color="neutral" variant="subtle" class="px-3.5 py-1.5 text-xs font-semibold uppercase tracking-wider text-amber-300 bg-amber-950/60 border border-amber-500/30 rounded-full">
                  <UIcon name="i-lucide-sparkles" class="size-3.5 mr-1" />
                  {{ businessCategory }}
                </UBadge>

                <div class="flex items-center gap-2 bg-slate-800/80 border border-slate-700/80 px-3 py-1 rounded-full text-xs font-medium text-slate-200">
                  <div class="flex items-center text-amber-400">
                    <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400" />
                  </div>
                  <span class="font-bold text-white">{{ rawRating }}</span>
                  <span class="text-slate-400">({{ reviewCount }} Customer Reviews)</span>
                </div>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-white leading-[1.1] text-balance">
                Creating Breathtaking, Stress-Free Events in {{ businessCity }}
              </h1>

              <!-- Hero Supporting Statement (Tier 1 & Tier 2 truthful copy) -->
              <p class="text-lg sm:text-xl text-slate-300 max-w-2xl text-pretty font-normal">
                From magical wedding stage setups and lawn dinner decor to unforgettable birthday celebrations. We bring your vision to life with exquisite lighting, table styling, and complete event coordination.
              </p>

              <!-- Hero Location Summary -->
              <div class="flex items-center gap-2 text-sm text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                <span>Phase IV, Paradise Commercial, Rawalpindi & Islamabad</span>
              </div>

              <!-- CTA Group -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a 
                  :href="whatsappUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl font-semibold text-base text-white bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-amber-900/20 hover:shadow-amber-900/40 transition-all active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-message-circle" class="size-5" />
                  <span>Start WhatsApp Consultation</span>
                </a>

                <a 
                  v-if="businessPhone"
                  :href="`tel:${businessPhone}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl font-semibold text-base text-slate-100 bg-slate-800 hover:bg-slate-700 border border-slate-700 transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-400" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>

              <!-- Key Service Tags -->
              <div class="pt-6 border-t border-slate-800 flex flex-wrap gap-2 text-xs text-slate-400">
                <span class="px-2.5 py-1 rounded-md bg-slate-800/60 border border-slate-700/50">✨ Wedding Stages</span>
                <span class="px-2.5 py-1 rounded-md bg-slate-800/60 border border-slate-700/50">🌿 Lawn Setup Decor</span>
                <span class="px-2.5 py-1 rounded-md bg-slate-800/60 border border-slate-700/50">🎉 Birthday Dinners</span>
                <span class="px-2.5 py-1 rounded-md bg-slate-800/60 border border-slate-700/50">🍽️ Catering Supply</span>
              </div>

            </div>

            <!-- Hero Right Column: Image Display -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative backdrop frame -->
                <div class="absolute -inset-2 rounded-3xl bg-linear-to-tr from-(--brand) to-amber-600 opacity-30 blur-xl"></div>
                
                <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-slate-800 border border-slate-700">
                  <img 
                    v-if="cleanString(b?.thumbnail) && !brokenImages[cleanString(b?.thumbnail)]"
                    :src="cleanString(b?.thumbnail)" 
                    alt="YZee Events Signature Event Decor"
                    width="600"
                    height="500"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    class="w-full h-[420px] object-cover object-center transform hover:scale-105 transition-transform duration-700"
                    @error="handleImageError(cleanString(b?.thumbnail))"
                  />
                  <div v-else class="w-full h-[420px] bg-slate-800 flex flex-col items-center justify-center p-8 text-center">
                    <UIcon name="i-lucide-sparkles" class="size-16 text-(--brand) mb-4" />
                    <h3 class="text-xl font-serif font-bold text-white">YZee Events Setup</h3>
                    <p class="text-sm text-slate-400 mt-2">Bespoke Wedding & Party Planning</p>
                  </div>

                  <!-- Floating Review Callout Badge -->
                  <div class="absolute bottom-4 left-4 right-4 bg-slate-900/90 backdrop-blur-md border border-slate-700/80 p-4 rounded-xl flex items-center gap-3">
                    <div class="size-10 rounded-full bg-amber-500/20 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-heart" class="size-5 text-amber-400" />
                    </div>
                    <div class="text-xs">
                      <p class="text-white font-medium">"Beautiful lighting & breathtaking table settings!"</p>
                      <p class="text-slate-400 mt-0.5">— Momina H. (Verified Review)</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS BAR -->
      <section class="bg-white border-b border-slate-200 py-8 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-slate-100">
            
            <div class="p-2">
              <div class="text-3xl font-serif font-bold text-slate-900 flex items-center justify-center gap-1">
                <span>{{ rawRating }}</span>
                <UIcon name="i-lucide-star" class="size-6 text-amber-500 fill-amber-500" />
              </div>
              <p class="text-xs uppercase tracking-wider text-slate-500 mt-1 font-medium">Average Rating</p>
            </div>

            <div class="p-2">
              <div class="text-3xl font-serif font-bold text-slate-900">42 / 43</div>
              <p class="text-xs uppercase tracking-wider text-slate-500 mt-1 font-medium">5-Star Customer Reviews</p>
            </div>

            <div class="p-2">
              <div class="text-3xl font-serif font-bold text-slate-900">Phase IV</div>
              <p class="text-xs uppercase tracking-wider text-slate-500 mt-1 font-medium">Rawalpindi & Islamabad</p>
            </div>

            <div class="p-2">
              <div class="text-3xl font-serif font-bold text-slate-900">7 Days</div>
              <p class="text-xs uppercase tracking-wider text-slate-500 mt-1 font-medium">Open Late Night</p>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Text Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
                About YZee Events
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight text-balance">
                Dedicated Event Styling & Coordination Built Around Your Vision
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Located in Paradise Commercial, Omnia Heights, Phase IV, Rawalpindi, <strong class="text-slate-900">YZee Events</strong> is a trusted event management company and wedding planner. We transform ordinary venues into mesmerizing experiences with precise attention to decor, lighting ambiance, timing, and overall hospitality.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Whether you are hosting an intimate 30-guest birthday dinner on a private lawn or planning a grand wedding celebration, our dedicated management handles every single detail smoothly so you can relax and truly enjoy your special occasion.
              </p>

              <!-- Attribute Highlights -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-slate-200/80 shadow-xs">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h4 class="text-sm font-semibold text-slate-900">Punctual & Dedicated</h4>
                    <p class="text-xs text-slate-500 mt-0.5">Reliable execution and setup timings promised every time.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-white border border-slate-200/80 shadow-xs">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h4 class="text-sm font-semibold text-slate-900">Reasonable & Transparent</h4>
                    <p class="text-xs text-slate-500 mt-0.5">High-quality styling options customized to suit your budget.</p>
                  </div>
                </div>
              </div>

            </div>

            <!-- Right Visual Cards Stack -->
            <div class="lg:col-span-5">
              <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-md space-y-6">
                <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-100 pb-3">
                  Key Business Capabilities
                </h3>

                <ul class="space-y-4">
                  <li class="flex items-center justify-between text-sm">
                    <span class="text-slate-600">Primary Specialization</span>
                    <span class="font-semibold text-slate-900">Event Management</span>
                  </li>
                  <li class="flex items-center justify-between text-sm">
                    <span class="text-slate-600">Decor Expertise</span>
                    <span class="font-semibold text-slate-900">Lawn & Stage Styling</span>
                  </li>
                  <li class="flex items-center justify-between text-sm">
                    <span class="text-slate-600">Catering Services</span>
                    <span class="font-semibold text-slate-900">Food & Beverage Supply</span>
                  </li>
                  <li class="flex items-center justify-between text-sm">
                    <span class="text-slate-600">Service Region</span>
                    <span class="font-semibold text-slate-900">Rawalpindi / Islamabad</span>
                  </li>
                  <li class="flex items-center justify-between text-sm">
                    <span class="text-slate-600">Booking Channel</span>
                    <span class="font-semibold text-(--brand-ink)">WhatsApp Direct</span>
                  </li>
                </ul>

                <div class="pt-4 border-t border-slate-100">
                  <a 
                    :href="whatsappUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl font-medium text-sm text-white bg-(--brand) hover:bg-(--brand-dark) transition-all"
                  >
                    <UIcon name="i-lucide-calendar" class="size-4" />
                    <span>Inquire for Event Dates</span>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES & OFFERINGS SECTION -->
      <section id="services" class="py-20 bg-white scroll-mt-24 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
              Services & Capabilities
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Complete Event & Catering Solutions
            </h2>
            <p class="text-slate-600 text-base">
              From conception to execution, we manage all aspects of your celebration with meticulous care and flair.
            </p>
          </div>

          <!-- Services Grid (Max 6 curated cards) -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mt-14">
            <div 
              v-for="(service, idx) in servicesList" 
              :key="idx"
              class="p-7 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-amber-300 hover:shadow-md transition-all group flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900 mb-2">
                  {{ service.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ service.desc }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-400 uppercase">Consultation Available</span>
                <a 
                  :href="whatsappUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="text-xs font-bold text-(--brand-ink) hover:underline flex items-center gap-1"
                >
                  Book Setup <UIcon name="i-lucide-arrow-right" class="size-3" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- REAL GALLERY SECTION -->
      <section id="gallery" v-if="galleryItems.length >= 3" class="py-20 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
              <span class="text-xs font-bold uppercase tracking-widest text-amber-400 bg-slate-800 px-3 py-1 rounded-md">
                Actual Event Work
              </span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white mt-3">
                Decor & Lawn Setup Gallery
              </h2>
              <p class="text-slate-400 text-sm mt-2 max-w-xl">
                Explore real event setups created by YZee Events and photographed by our delighted clients.
              </p>
            </div>

            <a 
              :href="whatsappUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-5 py-3 rounded-xl text-sm font-semibold text-slate-900 bg-amber-400 hover:bg-amber-300 transition-colors shrink-0"
            >
              <UIcon name="i-lucide-camera" class="size-4" />
              <span>Request More Work Photos</span>
            </a>
          </div>

          <!-- Responsive Gallery Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(item, idx) in galleryItems" 
              :key="idx"
              class="group relative rounded-2xl overflow-hidden bg-slate-800 border border-slate-700/80 shadow-md aspect-4/3"
            >
              <img 
                :src="item.url" 
                :alt="item.caption"
                width="400"
                height="300"
                decoding="async"
                loading="lazy"
                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-500"
                @error="handleImageError(item.url)"
              />
              <div class="absolute inset-0 bg-linear-to-t from-slate-950/90 via-slate-950/20 to-transparent opacity-90 group-hover:opacity-100 transition-opacity p-5 flex flex-col justify-end">
                <p class="text-xs text-amber-400 font-medium">{{ item.author }}</p>
                <p class="text-sm font-serif font-semibold text-white mt-0.5">{{ item.caption }}</p>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="py-20 bg-slate-50 scroll-mt-24 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-14">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
              Why Choose YZee Events
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              The Pillars of Our Client Satisfaction
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">
                Visionary & Personalized Leadership
              </h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                As customer reviews highlight, our team listens closely to your unique concepts and turns them into magical setups with personal involvement.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">
                Breathtaking Ambiance & Lighting
              </h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Specializing in table settings, warm lighting, and lawn aesthetics that leave all your guests talking about how stunning everything looked.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-10 rounded-lg bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">
                Seamless, Stress-Free Execution
              </h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Punctual timing, neat management, and professional coordination allow you to relax and enjoy your event without a single worry.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION BAND -->
      <section class="bg-linear-to-r from-slate-900 via-slate-800 to-slate-900 text-white py-16 relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-white max-w-2xl mx-auto">
            Ready to Make Your Dream Event a Reality?
          </h2>
          <p class="text-slate-300 text-base sm:text-lg max-w-xl mx-auto">
            Contact YZee Events today to reserve your event dates in Rawalpindi & Islamabad.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="whatsappUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl font-semibold text-slate-900 bg-amber-400 hover:bg-amber-300 shadow-lg transition-all"
            >
              <UIcon name="i-lucide-message-circle" class="size-5" />
              <span>WhatsApp Consultation</span>
            </a>
            <a 
              href="#contact" 
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl font-semibold text-white bg-slate-800 hover:bg-slate-700 border border-slate-700 transition-all"
            >
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-white scroll-mt-24 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-14">
            <div>
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
                Selected Reviews
              </span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mt-3">
                Loved by Our Clients
              </h2>
              <p class="text-slate-600 text-sm mt-1">
                Authentic feedback from recent hosts and families.
              </p>
            </div>

            <!-- Overall Rating Callout -->
            <div class="flex items-center gap-4 bg-slate-50 border border-slate-200 p-4 rounded-xl">
              <div class="text-center">
                <span class="text-3xl font-serif font-bold text-slate-900 leading-none">{{ rawRating }}</span>
                <span class="text-xs text-slate-500 block mt-1">out of 5</span>
              </div>
              <div class="border-l border-slate-200 pl-4">
                <div class="flex items-center text-amber-500 gap-0.5">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-500" v-for="i in 5" :key="i" />
                </div>
                <p class="text-xs text-slate-600 font-medium mt-1">Based on {{ reviewCount }} reviews</p>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in safeArray<any>(b?.user_reviews).slice(0, 6)" 
              :key="rev?.review_id || idx"
              class="bg-slate-50 p-7 rounded-2xl border border-slate-200/90 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <!-- Rating Stars -->
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon 
                    name="i-lucide-star" 
                    class="size-4 fill-amber-500" 
                    v-for="s in (safeNumber(rev?.Rating) || 5)" 
                    :key="s" 
                  />
                </div>

                <!-- Original Review Text -->
                <p class="text-slate-700 text-sm leading-relaxed text-pretty italic">
                  "{{ cleanString(rev?.text_original) || cleanString(rev?.Description) }}"
                </p>
              </div>

              <!-- Author Info -->
              <div class="pt-6 mt-6 border-t border-slate-200/80 flex items-center gap-3">
                <img 
                  v-if="cleanString(rev?.ProfilePicture) && !brokenImages[cleanString(rev?.ProfilePicture)]"
                  :src="cleanString(rev?.ProfilePicture)" 
                  :alt="cleanString(rev?.Name) || 'Reviewer'"
                  width="40"
                  height="40"
                  decoding="async"
                  loading="lazy"
                  class="size-10 rounded-full object-cover shrink-0"
                  @error="handleImageError(cleanString(rev?.ProfilePicture))"
                />
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center shrink-0 text-sm">
                  {{ (cleanString(rev?.Name) || 'C').charAt(0).toUpperCase() }}
                </div>

                <div>
                  <h4 class="text-sm font-semibold text-slate-900">
                    {{ cleanString(rev?.Name) || 'Client' }}
                  </h4>
                  <p class="text-xs text-slate-500">
                    {{ formatDate(rev?.published_at) || cleanString(rev?.When) || 'Verified Client' }}
                  </p>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-slate-50 scroll-mt-24 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-md p-8 sm:p-10">
            <div class="text-center space-y-2 mb-8">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
                Schedule & Timings
              </span>
              <h2 class="text-3xl font-serif font-bold text-slate-900">
                Operating Hours
              </h2>
              <p class="text-slate-500 text-sm">
                Timezone: {{ cleanString(b?.timezone) || 'Asia/Karachi' }}
              </p>
            </div>

            <!-- Hours Table -->
            <div class="divide-y divide-slate-100">
              <div 
                v-for="(times, day) in (b?.open_hours || {})" 
                :key="day"
                class="py-3.5 flex items-center justify-between text-sm px-3 rounded-lg transition-colors"
                :class="todayName.toLowerCase() === String(day).toLowerCase() ? 'bg-amber-50 font-semibold text-amber-950 border border-amber-200/80' : 'text-slate-700'"
              >
                <div class="flex items-center gap-2">
                  <span class="w-24 font-medium">{{ day }}</span>
                  <UBadge 
                    v-if="todayName.toLowerCase() === String(day).toLowerCase()" 
                    color="warning" 
                    variant="soft" 
                    class="text-[10px] px-2 py-0.5"
                  >
                    Today
                  </UBadge>
                </div>
                <div class="font-mono text-slate-800">
                  {{ safeArray(times).join(', ') || 'Closed' }}
                </div>
              </div>
            </div>

            <div class="mt-8 pt-6 border-t border-slate-100 text-center">
              <p class="text-xs text-slate-500">
                Late night consultation appointments available on request via WhatsApp.
              </p>
            </div>
          </div>

        </div>
      </section>

      <!-- LOCATION SECTION & MAP -->
      <section id="location" class="py-20 bg-white scroll-mt-24 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Address Details -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
                Visit Us
              </span>
              
              <h2 class="text-3xl font-serif font-bold text-slate-900">
                Office & Event Base Location
              </h2>

              <div class="space-y-4">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Address</h4>
                    <p class="text-slate-600 text-sm mt-0.5 leading-relaxed">
                      {{ cleanString(b?.address) || 'Paradise Commercial, Ground floor, Omnia Heights, Phase IV, Rawalpindi, Pakistan' }}
                    </p>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Phone Contact</h4>
                    <a :href="`tel:${businessPhone}`" class="text-slate-700 hover:text-(--brand-ink) font-medium text-sm mt-0.5 block">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-2 flex flex-wrap gap-4">
                <a 
                  v-if="mapsUrl" 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl text-sm font-semibold text-white bg-slate-900 hover:bg-slate-800 transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 text-amber-400" />
                  <span>Get Google Maps Directions</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md h-[400px] bg-slate-100 relative">
                <iframe
                  title="YZee Events Location Map"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  src="https://maps.google.com/maps?q=33.5439256,73.1151337&hl=en&z=15&output=embed"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-20 bg-slate-50 scroll-mt-24 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
              Got Questions?
            </span>
            <h2 class="text-3xl font-serif font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
          </div>

          <!-- FAQ Native Accordion list -->
          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200/90 shadow-xs p-5 transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-serif text-lg font-bold text-slate-900 list-none">
                <span>{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0 ml-2" />
              </summary>
              <p class="text-slate-600 text-sm leading-relaxed mt-4 pt-3 border-t border-slate-100">
                {{ faq.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-white scroll-mt-24 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-md">
                Get In Touch
              </span>
              
              <h2 class="text-3xl font-serif font-bold text-slate-900">
                Let's Discuss Your Special Event
              </h2>

              <p class="text-slate-600 text-sm leading-relaxed">
                Send us a message with your event dates, guest count, and decor preferences. Our event coordinator will get back to you promptly.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-medium">Direct Phone</p>
                    <a :href="`tel:${businessPhone}`" class="text-slate-900 font-semibold text-sm hover:underline">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-message-circle" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-medium">WhatsApp Booking</p>
                    <a :href="whatsappUrl" target="_blank" rel="noopener noreferrer" class="text-slate-900 font-semibold text-sm hover:underline">
                      Chat on WhatsApp (+92 313 5306800)
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-medium">Location</p>
                    <p class="text-slate-900 font-semibold text-sm">Phase IV, Rawalpindi, Pakistan</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Native HTML Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-md">
                <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2">
                  Send Event Inquiry
                </h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill out the details below. This form prepares your email client ready to send.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formError" 
                  aria-live="polite"
                  class="mb-6 p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm flex items-center gap-2"
                >
                  <UIcon name="i-lucide-alert-circle" class="size-5 shrink-0" />
                  <span>{{ formError }}</span>
                </div>

                <div 
                  v-if="formStatus === 'success'" 
                  aria-live="polite"
                  class="mb-6 p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm space-y-1"
                >
                  <p class="font-bold flex items-center gap-1.5">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600" />
                    <span>Email App Prepared!</span>
                  </p>
                  <p class="text-xs text-emerald-700">
                    Your email client should have opened with your message. If it did not open, please contact us directly on WhatsApp or call {{ businessPhone }}.
                  </p>
                </div>

                <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Input -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      type="text" 
                      id="website-hp" 
                      v-model="honeypot" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="contact-name" 
                      type="text" 
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your full name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    />
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input 
                        id="contact-email" 
                        type="email" 
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="you@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      />
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Phone Number
                      </label>
                      <input 
                        id="contact-phone" 
                        type="tel" 
                        v-model="form.phone"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 1234567"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      />
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Event Details & Message <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="contact-message" 
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Tell us about your event type (Wedding, Birthday, Lawn Setup), estimated guests, and preferred dates..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    ></textarea>
                  </div>

                  <!-- Submit Action -->
                  <div>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 px-6 rounded-xl font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-md flex items-center justify-center gap-2 disabled:opacity-50"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Prepare Email Message</span>
                    </button>
                    <p class="text-[11px] text-slate-400 text-center mt-2">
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

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          
          <!-- Col 1: Brand -->
          <div class="space-y-4 md:col-span-1">
            <div class="flex items-center gap-2">
              <div class="size-8 rounded-lg bg-(--brand) flex items-center justify-center text-white font-serif font-bold text-lg">
                Y
              </div>
              <span class="font-serif text-xl font-bold text-white tracking-wide">
                {{ businessTitle }}
              </span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Bespoke event planning, lawn setups, lighting, and catering food supply in Rawalpindi & Islamabad.
            </p>
          </div>

          <!-- Col 2: Navigation Anchors -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4">Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Operating Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4">Hours Summary</h4>
            <p class="text-xs text-slate-400">Monday - Tuesday: 9 AM – 3 AM</p>
            <p class="text-xs text-slate-400 mt-1">Wednesday - Sunday: 9 AM – 4 AM</p>
            <p class="text-xs text-amber-400 font-medium mt-3">Open 7 Days a Week</p>
          </div>

          <!-- Col 4: Contact & Directions -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200 mb-4">Direct Contact</h4>
            <p class="text-xs text-slate-300 font-medium">{{ businessPhone }}</p>
            <p class="text-xs text-slate-400 mt-1">Paradise Commercial, Phase IV, Rawalpindi</p>
            <div class="mt-4">
              <a 
                :href="whatsappUrl" 
                target="_blank" 
                rel="noopener noreferrer" 
                class="inline-flex items-center gap-1.5 text-xs text-amber-400 hover:underline"
              >
                <UIcon name="i-lucide-message-circle" class="size-3.5" />
                <span>WhatsApp Direct Chat</span>
              </a>
            </div>
          </div>

        </div>

        <!-- Copyright Line -->
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <p>Phase IV, Rawalpindi, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        v-if="businessPhone"
        :href="`tel:${businessPhone}`"
        class="flex-1 py-3 px-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-900 font-semibold text-xs flex items-center justify-center gap-1.5 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-amber-600" />
        <span>Call Now</span>
      </a>

      <a 
        :href="whatsappUrl" 
        target="_blank" 
        rel="noopener noreferrer"
        class="flex-1 py-3 px-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-xs flex items-center justify-center gap-1.5 transition-colors shadow-sm"
      >
        <UIcon name="i-lucide-message-circle" class="size-4" />
        <span>Book WhatsApp</span>
      </a>
    </div>

  </div>
</template>

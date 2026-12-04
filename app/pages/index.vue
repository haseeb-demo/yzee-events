<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

// --- Business Data Embed ---
const business = {
  title: "YZee Events",
  category: "Event management company",
  categories: [
    "Event management company",
    "Catering food and drink supplier",
    "Event planner",
    "Event venue",
    "Musician",
    "Photography service",
    "Restaurant",
    "Wedding photographer",
    "Wedding planner",
    "Wedding service"
  ],
  address: "Paradise Commercial, Ground floor, Omnia Heghts, Islamabad, Phase IV, Rawalpindi, 46220, Pakistan",
  complete_address: {
    street: "Paradise Commercial, Ground floor, Omnia Heghts, Islamabad",
    borough: "Phase IV",
    city: "Rawalpindi",
    postal_code: "46220",
    state: "",
    country: "PK"
  },
  phone: "+92 328 5388662",
  latitude: 33.5439256,
  longitude: 73.1151337,
  place_id: "ChIJ2V89xart3zgR3AXWYtRXyBQ",
  link: "https://www.google.com/maps/place/YZee+Events/data=!4m7!3m6!1s0x38dfedaac53d5fd9:0x14c857d462d605dc!8m2!3d33.5439256!4d73.1151337!16s%2Fg%2F11myl5rks6!19sChIJ2V89xart3zgR3AXWYtRXyBQ?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  review_count: 43,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 42
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeYUfQbmBP_J3pYVKpJz_MmCRKNt_t9sxXY-T1MooG9d4md7CbJsayMPK-4M3E5VBYDV2mjF2MnD5Sw9C0PzJndZLYLGGGotEG9GNwd2O7P5EY1MhQ4EUtFgvpaj2aIlXx7IF6QpDj75qR-=w408-h544-k-no",
  timezone: "Asia/Karachi",
  order_online: [
    {
      link: "https://wa.me/+923135306800",
      source: "wa.me"
    }
  ],
  open_hours: {
    Monday: ["9 AM–3 AM"],
    Tuesday: ["9 AM–3 AM"],
    Wednesday: ["9 AM–4 AM"],
    Thursday: ["9 AM–4 AM"],
    Friday: ["9 AM–4 AM"],
    Saturday: ["9 AM–4 AM"],
    Sunday: ["9 AM–4 AM"]
  },
  user_reviews: [
    {
      Name: "Abdul Qasim",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWPIUcIv_Tao5B2XAVAzLhQQxoaqq1fQ1S-lDhrSQcN2hmyspM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I recently hired Yzee Event for my daughter’s birthday party, and I’m really happy with their work. The decoration was absolutely beautiful, and everything looked neat, elegant, and professional. Mr. Mirza Zeeshan was very cooperative and made sure everything was arranged perfectly. The prices were also very reasonable considering the quality of work. We really loved the overall setup and had a wonderful experience with Yzee Event. Highly recommended!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdq56jG5P4dypkQxBwAG8GRqLWbv5kLFu7g4LKuim0Rxi1fygkrziVo2I-MdWWYPUkaxU1T2asgRFrZz4DBOenw84nsKzKKIwXtwcMfKR7aIR1RP4gKM28-AETtKRhYZ0SGzkV1WBURdYk=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfbjgTi6VfVSswGHqO504iROC6stmYnNaD2sWwdb4BKy3THHdj8YrRGTUmvk51TXltX3njWK9ZK6ETTCH3QWzG2mRuqSv-5tWK-1DcwSIu_V6B9eCyunbedV0s--zkJt35m29TrOuqLrOQ9=k-no"
      ],
      published_at: "2026-08-31T12:09:39.347164Z"
    },
    {
      Name: "inam shafqat",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV48rb5xiyDkwj4g6cEs0gEKym5M6p50LACzShal16py_buNW_H=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Yzee Events delivered an absolutely spectacular experience! From our very first consultation, Mirza Zeeshan Baig proved to be an incredibly visionary, professional, and dedicated leader. He listens closely to your ideas and elevates them into something truly magical.\nThe attention to detail by the Yzee Events team is unmatched. The decor, the timing, the management, and the overall ambiance were perfect. They handled everything seamlessly, allowing us to completely relax and enjoy our special day without a single worry.\nIf you want an event that is stress-free, breathtaking, and memorable, I highly recommend Yzee Events. Thank you, Mirza Zeeshan Baig, for your outstanding leadership and for making our dream event a reality!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLexokJGO84JC1ib5mcb_m2qRkgJMA4CafuHkQiSJaP6bhPNgliAh-Aad350Eh11Y3cef6_1JpDk6vv3lHkHEwLBez5UVdBbH1rj8udvnwzNo54qVrh75314dnUKz4StuLwqh2qhiaa1OjuN=k-no"
      ],
      published_at: "2026-10-31T19:45:33.955417Z"
    },
    {
      Name: "Momina Haroon",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX8cRythztrVb3OxfFMVLLq8sal1NqYx4-NfhkLCAkZ-oWKZO3xBA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I hired them to handle the decor for my birthday dinner setup (hosting 30 guests), and they completely exceeded my expectations! From the initial planning to the final execution on the lawn, the team was professional, punctual, and an absolute joy to work with.\nThe lighting, table settings, and overall aesthetic were breathtaking and created the exact warm, elegant vibe I was hoping for. All of my guests couldn't stop talking about how stunning everything looked. If you want stress-free, high-quality event styling that truly delivers, look no further. Highly recommended!\nMr Zeeshan (the owner) was so humble, supportive, and understanding that I don't need to put any effort he understands the client's needs and gives his best opinion and done his work perfectly.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeM22lfGbMW2b7GQpy4LrMx1VanNQ3lV6pYqiNdp5kQbHecjOnuuj5OaNo0PTzGsw5XmvbWAXw93onG2Nj3zxjOOqxNmYs1lGsQIStwRqQ8r4Dxz0htVLgnc2SQnIlgKVZZJPw0Kt4gl1Sa=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd1oe1ePPFZ6CG5vhbnf6tEhPppXyNCnTi2po0WkdoaU18LjUdfaN94GdGw8luWqit0FyFZfQdw-rg16EFlkMfUdi19DYokuoKlsFEjI8PiEL6Rf9-xPzfH-iNgEKlEggW-SJR_zhb6zROh=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcQ9Gd5NM_7K1sX5N9RQfohFdlKhYJfhDrchVWoYknTMO1Zqt49y8bF4P1AqH_6OL8qwDjSnUdmwt-rfCg636JqimN8PFgD50RxUwjR8pJhPuCD-ZZpQ-tkRIQriXjiKbIDb96LbcgglkpL=k-no"
      ],
      published_at: "2026-07-29T19:02:16.768209Z"
    },
    {
      Name: "Bilal Ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLCHodr8K18jP9HYEQkNWfJz6S947waRFN4aYPBljB-n13MJ7OQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Outstanding experience! The decor was exactly what we envisioned and went far beyond our expectations. Everything looked stunning, and the Mr Zeeshan was incredibly professional. Highly recommended!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdozrUJPDDHXccRrONRXCfBvQzst4R10OZMDn5VP0iSVLTe-YQHJwB6B_LZuwDBPSmKWZPlqOeBhD6FOClJOcvNevNSmnkLCjj36D2YwgKVSRUPLapzuZzYXnupD-U9m2BxA-qrSuey5IB7=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcRZ5tdT_LuvlFGPfbuYTXkVAMuzBRNPcW19troTSNk9u9fpUns6L7taP5ND6TTv4kBKukmxo1XS6VDCzgb6JaTq6jlUZIPhS1bjFRsn8Bw0sDk2dIbAMoa2ggdVFFSqk1DYmMzJ-_buME=k-no"
      ],
      published_at: "2026-10-04T20:22:21.505774Z"
    },
    {
      Name: "Asif Ali Khayali Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIU0q7YO3QIxac385_e3ZWaf5hTCV-emYCzstg2QrXU1X1hKg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Hiring YZee Events was the absolute best decision we made for our event! From start to finish, they turned our vision into an unforgettable reality. Everything was handled with incredible professionalism, creativity, and attention to detail from the stunning decor and lighting to the seamless coordination on the big day.\nA massive thank you to the owner, Mirza Zeeshan Baig, who was personally involved and made the entire planning process completely stress-free. His dedication, warm attitude, and ability to bring fresh ideas to the table truly set this company apart. If you are looking for an event planner who genuinely cares about making your occasion special, YZee Events is the top choice out there.",
      Images: null,
      published_at: "2026-11-24T14:33:59.230116Z"
    }
  ]
}

// --- Dynamic Styling Variables (Rose / Celebration Accent) ---
const brandStyles = {
  '--brand': '#9f1239',       // rose-800
  '--brand-dark': '#881337',  // rose-900
  '--brand-soft': '#fff1f2',  // rose-50
  '--brand-ink': '#9f1239'    // rose-800
}

// --- State & Computed ---
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)
const expandedReviews = ref<Record<number, boolean>>({})

const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    business.complete_address.country
  ].filter(Boolean)
  return parts.join(', ').replace(/\s+/g, ' ').trim()
})

const cleanPhone = computed(() => business.phone.replace(/[^\d+]/g, ''))
const whatsappUrl = computed(() => business.order_online?.[0]?.link || '')

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(formattedAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return ''
})

const todaysHoursText = computed(() => {
  if (!currentDay.value) return null
  const dayKey = currentDay.value as keyof typeof business.open_hours
  const hours = business.open_hours[dayKey]
  return hours ? hours.join(', ') : null
})

// Gallery Images extraction from user reviews + thumbnail
const galleryImages = computed(() => {
  const list: Array<{ url: string; author: string }> = []
  if (business.thumbnail) {
    // Upscale thumbnail parameter for crisp gallery rendering
    const highResThumb = business.thumbnail.replace(/=w\d+-h\d+-k-no/, '=w1200-k-no')
    list.push({ url: highResThumb, author: business.title })
  }
  for (const r of business.user_reviews) {
    if (r.Images && r.Images.length > 0) {
      for (const imgUrl of r.Images) {
        // Ensure higher resolution display for customer photos
        const highResUrl = imgUrl.replace(/=k-no/, '=w1000-k-no')
        list.push({ url: highResUrl, author: r.Name })
      }
    }
  }
  // Deduplicate by URL
  const seen = new Set<string>()
  return list.filter(item => {
    if (seen.has(item.url)) return false
    seen.add(item.url)
    return true
  }).slice(0, 9)
})

const servicesList = computed(() => [
  {
    name: 'Event Management & Planning',
    desc: 'Complete end-to-end event execution, timelines, and coordination for seamless celebrations.'
  },
  {
    name: 'Wedding Services & Planning',
    desc: 'Breathtaking wedding setups, floral design, lighting, and stage decor customized to your vision.'
  },
  {
    name: 'Theme & Birthday Decor',
    desc: 'Tailored aesthetic setups, table arrangements, lawn styling, and ambient lighting for private dinners and parties.'
  },
  {
    name: 'Catering & Beverage Management',
    desc: 'Professional food and drink coordination to delight guests at any event scale.'
  },
  {
    name: 'Photography & Media Services',
    desc: 'Capturing memorable event moments with coverage by wedding and event media specialists.'
  }
])

const whyChooseUsPoints = computed(() => [
  {
    title: 'Breathtaking Decor & Lighting',
    snippet: 'The lighting, table settings, and overall aesthetic were breathtaking and created the exact warm, elegant vibe.',
    author: 'Momina Haroon'
  },
  {
    title: 'Stress-Free & Seamless Execution',
    snippet: 'They handled everything seamlessly, allowing us to completely relax and enjoy our special day without a single worry.',
    author: 'inam shafqat'
  },
  {
    title: 'Reasonable & Transparent Pricing',
    snippet: 'The decoration was absolutely beautiful... The prices were also very reasonable considering the quality of work.',
    author: 'Abdul Qasim'
  }
])

// Helpers
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

const formatDate = (isoStr: string) => {
  try {
    const d = new Date(isoStr)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement
  const container = target.closest('.img-container')
  if (container) {
    container.classList.add('hidden')
  } else {
    target.classList.add('hidden')
  }
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMenuOpen.value) {
    isMenuOpen.value = false
  }
}

onMounted(() => {
  try {
    const day = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
    currentDay.value = day
  } catch {
    currentDay.value = null
  }
  window.addEventListener('keydown', handleKeyDown)
})

// --- SEO Configuration ---
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | Event Management & Wedding Planner in Rawalpindi`,
  description: `Official website for ${business.title} in Phase IV, Rawalpindi. Premium wedding planning, birthday setups, lighting, decor and event management services. Rated ${business.review_rating} stars on Google.`,
  ogTitle: `${business.title} | Event Management & Wedding Planner in Rawalpindi`,
  ogDescription: `Transform your special occasions with ${business.title} in Rawalpindi. Wedding styling, lawn decor, lighting setups, and full event management. Rated ${business.review_rating} stars by clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Event Management & Wedding Planner`,
  twitterDescription: `Transform your special occasions with ${business.title} in Rawalpindi. Wedding styling, lawn decor, lighting setups, and full event management.`
})

// Mandatory OG Image calls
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
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-slate-50 font-sans text-slate-800 antialiased">
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:rounded-sm focus:bg-white focus:px-4 focus:py-2 focus:text-slate-900 focus:shadow-md focus:ring-2 focus:ring-(--brand) focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 border-b border-slate-200/80 bg-white/95 backdrop-blur-xs">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900 hover:text-(--brand-ink) transition-colors">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden items-center gap-x-7 text-sm font-medium text-slate-600 md:flex" aria-label="Main navigation">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand-ink) transition-colors">Gallery</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors">Contact</a>
        </nav>

        <!-- Header Actions -->
        <div class="flex items-center gap-x-3">
          <a
            v-if="whatsappUrl"
            :href="whatsappUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="hidden rounded-md bg-(--brand) px-4 py-2 text-xs font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden sm:inline-flex items-center gap-x-1.5 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-3.5" aria-hidden="true" />
            Book via WhatsApp
          </a>

          <!-- Mobile Hamburger Toggle -->
          <button
            type="button"
            class="inline-flex size-10 items-center justify-center rounded-md p-2 text-slate-700 hover:bg-slate-100 focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden md:hidden"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="isMenuOpen = !isMenuOpen"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div
        id="mobile-menu"
        v-show="isMenuOpen"
        class="border-b border-slate-200 bg-white px-4 pt-3 pb-6 shadow-lg md:hidden"
      >
        <nav class="flex flex-col gap-y-3 font-medium text-slate-700">
          <a href="#about" class="px-2 py-1.5 rounded-xs hover:bg-slate-50" @click="closeMenu">About</a>
          <a href="#services" class="px-2 py-1.5 rounded-xs hover:bg-slate-50" @click="closeMenu">Services</a>
          <a href="#gallery" class="px-2 py-1.5 rounded-xs hover:bg-slate-50" @click="closeMenu">Gallery</a>
          <a href="#why-us" class="px-2 py-1.5 rounded-xs hover:bg-slate-50" @click="closeMenu">Why Choose Us</a>
          <a href="#reviews" class="px-2 py-1.5 rounded-xs hover:bg-slate-50" @click="closeMenu">Reviews</a>
          <a href="#hours" class="px-2 py-1.5 rounded-xs hover:bg-slate-50" @click="closeMenu">Hours</a>
          <a href="#contact" class="px-2 py-1.5 rounded-xs hover:bg-slate-50" @click="closeMenu">Contact</a>
        </nav>
        <div class="mt-4 pt-4 border-t border-slate-100 flex flex-col gap-y-2">
          <a
            v-if="whatsappUrl"
            :href="whatsappUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-x-2 rounded-md bg-(--brand) px-4 py-2.5 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
            @click="closeMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            Book via WhatsApp
          </a>
          <a
            :href="`tel:${cleanPhone}`"
            class="flex items-center justify-center gap-x-2 rounded-md border border-slate-300 bg-white px-4 py-2.5 text-sm font-semibold text-slate-700 hover:bg-slate-50 transition-colors"
            @click="closeMenu"
          >
            Call {{ business.phone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-white py-12 sm:py-16 lg:py-24 border-b border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 items-center gap-y-10 lg:grid-cols-12 lg:gap-x-12">
            
            <div class="lg:col-span-7">
              <!-- Category & Location Chip -->
              <div class="inline-flex items-center gap-x-2 rounded-full bg-(--brand-soft) px-3 py-1 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-3.5 fill-current" aria-hidden="true" />
                <span>{{ business.category }} • {{ business.complete_address.borough }}, {{ business.complete_address.city }}</span>
              </div>

              <!-- Main Heading -->
              <h1 class="mt-4 text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-balance">
                {{ business.title }}
              </h1>

              <!-- Subhead -->
              <p class="mt-4 text-lg text-slate-600 sm:text-xl text-pretty max-w-2xl">
                Premier wedding planning, birthday dinner decor, lawn setups, and event management. We bring your vision to life with neat, breathtaking styling and seamless execution.
              </p>

              <!-- Rating Badge -->
              <div class="mt-6 flex items-center gap-x-3">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                </div>
                <span class="text-sm font-semibold text-slate-900">{{ business.review_rating }} out of 5</span>
                <span class="text-sm text-slate-400">•</span>
                <a href="#reviews" class="text-sm font-medium text-slate-600 underline hover:text-(--brand-ink)">
                  {{ business.review_count }} Google reviews
                </a>
              </div>

              <!-- Action CTAs -->
              <div class="mt-8 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  v-if="whatsappUrl"
                  :href="whatsappUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex justify-center items-center gap-x-2 rounded-md bg-(--brand) px-6 py-3.5 text-base font-semibold text-white shadow-sm hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  Inquire via WhatsApp
                </a>

                <a
                  :href="`tel:${cleanPhone}`"
                  class="inline-flex justify-center items-center gap-x-2 rounded-md border border-slate-300 bg-white px-6 py-3.5 text-base font-semibold text-slate-700 shadow-xs hover:bg-slate-50 focus-visible:ring-2 focus-visible:ring-slate-400 focus-visible:outline-hidden transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-slate-500" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>
              </div>
            </div>

            <!-- Hero Image Frame -->
            <div class="lg:col-span-5 img-container">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl bg-slate-100 p-2 shadow-xl ring-1 ring-slate-900/10">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="408"
                  height="544"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 lg:h-112 object-cover rounded-xl"
                  @error="handleImageError"
                />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STRIP -->
      <section class="bg-slate-900 text-white py-6">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 md:grid-cols-4 md:gap-8 text-center divide-x divide-slate-800/80">
            <div class="p-2">
              <div class="text-2xl font-bold text-amber-400">{{ business.review_rating }} ★</div>
              <div class="text-xs text-slate-300 mt-1 font-medium">{{ business.review_count }} Verified Ratings</div>
            </div>
            <div class="p-2">
              <div class="text-2xl font-bold text-white">Phase IV</div>
              <div class="text-xs text-slate-300 mt-1 font-medium">Rawalpindi / Islamabad</div>
            </div>
            <div class="p-2">
              <div class="text-2xl font-bold text-white">Full Service</div>
              <div class="text-xs text-slate-300 mt-1 font-medium">Planning & Decor</div>
            </div>
            <div class="p-2">
              <div class="text-2xl font-bold text-white">
                <template v-if="todaysHoursText">{{ todaysHoursText }}</template>
                <template v-else>Open Daily</template>
              </div>
              <div class="text-xs text-slate-300 mt-1 font-medium">
                <template v-if="currentDay">Today's Operating Hours</template>
                <template v-else>Late Night Event Support</template>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-y-12 lg:grid-cols-2 lg:gap-x-16 items-center">
            
            <div>
              <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">About Us</h2>
              <p class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Crafting Stress-Free & Unforgettable Celebrations
              </p>
              <div class="mt-6 space-y-4 text-base text-slate-600 leading-relaxed">
                <p>
                  Located in Paradise Commercial, Phase IV, Rawalpindi, <strong>{{ business.title }}</strong> specializes in professional event styling, wedding planning, lawn setups, and celebratory dinner decors.
                </p>
                <p>
                  Whether hosting an intimate birthday gathering for 30 guests or a grand wedding reception, our team handles planning, aesthetic lighting, table settings, and overall management with unmatched attention to detail.
                </p>
                <p>
                  Client feedback highlights our punctuality, creative vision, and commitment to executing neat, elegant, and warm atmospheres tailored perfectly to your requirements.
                </p>
              </div>

              <div class="mt-8 grid grid-cols-2 gap-4">
                <div class="flex items-start gap-x-3 rounded-lg border border-slate-100 bg-slate-50 p-3.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">Wedding & Lawn Styling</span>
                </div>
                <div class="flex items-start gap-x-3 rounded-lg border border-slate-100 bg-slate-50 p-3.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">Custom Lighting & Themes</span>
                </div>
                <div class="flex items-start gap-x-3 rounded-lg border border-slate-100 bg-slate-50 p-3.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">Catering & Media Support</span>
                </div>
                <div class="flex items-start gap-x-3 rounded-lg border border-slate-100 bg-slate-50 p-3.5">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">Transparent & Fair Pricing</span>
                </div>
              </div>
            </div>

            <!-- Secondary Image / Showcase -->
            <div class="img-container">
              <div class="relative overflow-hidden rounded-2xl bg-slate-100 shadow-md">
                <img
                  v-if="galleryImages[1]"
                  :src="galleryImages[1].url"
                  :alt="`${business.title} setup photo`"
                  width="1000"
                  height="750"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-96 lg:h-120 object-cover"
                  @error="handleImageError"
                />
                <img
                  v-else
                  :src="business.thumbnail"
                  :alt="`${business.title} photo`"
                  width="408"
                  height="544"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-96 lg:h-120 object-cover"
                  @error="handleImageError"
                />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-16 lg:py-24 border-y border-slate-200/60">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Our Offerings</h2>
            <p class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Comprehensive Event & Wedding Solutions
            </p>
            <p class="mt-4 text-base text-slate-600">
              Derived from our full service spectrum across planning, decor, catering, and event photography.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div
              v-for="(service, idx) in servicesList"
              :key="idx"
              class="rounded-xl border border-slate-200 bg-white p-6 shadow-xs hover:shadow-md transition-shadow"
            >
              <div class="inline-flex size-10 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="mt-4 text-lg font-bold text-slate-900">{{ service.name }}</h3>
              <p class="mt-2 text-sm text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <!-- Section Action -->
          <div class="mt-10 text-center">
            <a
              v-if="whatsappUrl"
              :href="whatsappUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-x-2 rounded-md bg-(--brand) px-6 py-3 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
            >
              Discuss Your Event Requirements
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="scroll-mt-24 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-10">
            <div>
              <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Event Showcase</h2>
              <p class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Photos Shared by Our Clients
              </p>
            </div>
            <p class="mt-2 md:mt-0 text-sm text-slate-500">
              Real event setups and decor from verified client experiences.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="img-container relative group overflow-hidden rounded-xl bg-slate-100 aspect-4/3"
            >
              <img
                :src="img.url"
                :alt="`Photo shared by ${img.author} in a Google review for ${business.title}`"
                width="800"
                height="600"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                @error="handleImageError"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity p-4 flex items-end">
                <span class="text-xs font-medium text-white">Shared by {{ img.author }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="scroll-mt-24 bg-slate-900 text-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <h2 class="text-xs font-bold uppercase tracking-wider text-rose-400">Why YZee Events</h2>
            <p class="mt-2 text-3xl font-extrabold tracking-tight sm:text-4xl">
              Trusted Excellence Backed by Client Feedback
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-8 md:grid-cols-3">
            <div
              v-for="(point, idx) in whyChooseUsPoints"
              :key="idx"
              class="rounded-xl border border-slate-800 bg-slate-800/50 p-6 flex flex-col justify-between"
            >
              <div>
                <div class="inline-flex size-8 items-center justify-center rounded-full bg-rose-900/50 text-rose-300 text-xs font-bold">
                  0{{ idx + 1 }}
                </div>
                <h3 class="mt-4 text-xl font-bold text-white">{{ point.title }}</h3>
                <p class="mt-3 text-sm text-slate-300 leading-relaxed italic">
                  "{{ point.snippet }}"
                </p>
              </div>
              <p class="mt-6 text-xs font-semibold text-rose-400">— Verified review by {{ point.author }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 bg-white py-16 lg:py-24 border-b border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Rating Overview & Bar Chart -->
            <div class="lg:col-span-4 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200/80">
              <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Reviews Overview</h2>
              <div class="mt-4 flex items-baseline gap-x-3">
                <span class="text-5xl font-extrabold text-slate-900">{{ business.review_rating }}</span>
                <div class="text-sm">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                  </div>
                  <span class="text-slate-500 font-medium">Based on {{ business.review_count }} ratings</span>
                </div>
              </div>

              <!-- Distribution Bars -->
              <div class="mt-6 space-y-2">
                <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-x-3 text-xs">
                  <span class="w-3 font-semibold text-slate-700">{{ star }}</span>
                  <UIcon name="i-lucide-star" class="size-3 text-slate-400 fill-current" />
                  <div class="grow h-2 rounded-full bg-slate-200 overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: `${((Number(business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || 0) / business.review_count) * 100)}%` }"
                    ></div>
                  </div>
                  <span class="w-6 text-right text-slate-500 font-medium">
                    {{ business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || 0 }}
                  </span>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-slate-200">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-x-2 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <UIcon name="i-lucide-globe" class="size-4" />
                  Read all reviews on Google Maps
                </a>
              </div>
            </div>

            <!-- Selected Reviews Grid -->
            <div class="lg:col-span-8">
              <div class="flex items-center justify-between mb-6">
                <h3 class="text-xl font-bold text-slate-900">Selected Client Feedback</h3>
                <span class="text-xs text-slate-500">Authentic Google Reviews</span>
              </div>

              <div class="space-y-6">
                <div
                  v-for="(review, idx) in business.user_reviews"
                  :key="idx"
                  class="rounded-xl border border-slate-200 bg-white p-6 shadow-xs"
                >
                  <div class="flex items-start justify-between gap-x-4">
                    <div class="flex items-center gap-x-3">
                      <UAvatar
                        :src="review.ProfilePicture"
                        :alt="review.Name"
                        size="md"
                      />
                      <div>
                        <h4 class="text-sm font-bold text-slate-900">{{ review.Name }}</h4>
                        <p class="text-xs text-slate-400">{{ formatDate(review.published_at) }}</p>
                      </div>
                    </div>
                    <div class="flex text-amber-400">
                      <UIcon
                        v-for="i in review.Rating"
                        :key="i"
                        name="i-lucide-star"
                        class="size-4 fill-current"
                        aria-hidden="true"
                      />
                    </div>
                  </div>

                  <div class="mt-4 text-sm text-slate-700 leading-relaxed whitespace-pre-line">
                    <p :class="{ 'line-clamp-4': !expandedReviews[idx] }">
                      {{ review.Description }}
                    </p>
                    <button
                      v-if="review.Description.length > 240"
                      type="button"
                      class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                      @click="toggleReview(idx)"
                    >
                      {{ expandedReviews[idx] ? 'Show less' : 'Read full review' }}
                    </button>
                  </div>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 bg-slate-50 py-16 lg:py-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Business Hours</h2>
            <p class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Operating & Consultation Schedule
            </p>
            <p class="mt-2 text-sm text-slate-600">
              Available standard hours and late-night event coordination.
            </p>
          </div>

          <div class="mt-8 overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-xs">
            <div class="divide-y divide-slate-100">
              <div
                v-for="(hours, dayName) in business.open_hours"
                :key="dayName"
                class="flex items-center justify-between px-6 py-4 text-sm transition-colors"
                :class="{ 'bg-(--brand-soft) font-semibold text-(--brand-ink)': currentDay === dayName }"
              >
                <div class="flex items-center gap-x-2">
                  <UIcon v-if="currentDay === dayName" name="i-lucide-clock" class="size-4 text-(--brand-ink)" />
                  <span :class="currentDay === dayName ? 'font-bold' : 'text-slate-900'">{{ dayName }}</span>
                  <UBadge v-if="currentDay === dayName" color="neutral" variant="subtle" size="xs" class="ml-2">
                    Today
                  </UBadge>
                </div>
                <span :class="currentDay === dayName ? 'text-(--brand-ink)' : 'text-slate-600'">
                  {{ hours.join(', ') }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- VISIT US & MAP SECTION -->
      <section class="bg-white py-16 lg:py-24 border-t border-slate-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5">
              <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Location</h2>
              <p class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Visit Our Office
              </p>

              <div class="mt-6 space-y-6 text-sm text-slate-600">
                <div class="flex items-start gap-x-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Address</h3>
                    <p class="mt-1 leading-relaxed">{{ formattedAddress }}</p>
                    <p class="mt-1 text-xs text-slate-500">Plus code: {{ business.plus_code }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-x-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Phone</h3>
                    <a :href="`tel:${cleanPhone}`" class="mt-1 block text-slate-700 hover:text-(--brand-ink) font-medium">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="mt-8 flex flex-col sm:flex-row gap-4">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex justify-center items-center gap-x-2 rounded-md bg-slate-900 px-5 py-3 text-sm font-semibold text-white shadow-xs hover:bg-slate-800 transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  Get Directions
                </a>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex justify-center items-center gap-x-2 rounded-md border border-slate-300 bg-white px-5 py-3 text-sm font-semibold text-slate-700 shadow-xs hover:bg-slate-50 transition-colors"
                >
                  <UIcon name="i-lucide-globe" class="size-4 text-slate-500" />
                  View on Google Maps
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-slate-200 bg-slate-100 shadow-md h-96">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border: 0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing location of ${business.title}`"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="flex h-full items-center justify-center p-6 text-center text-slate-500">
                  <p>Map view unavailable. Please use the Get Directions link above.</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- CONTACT CTA BANNER -->
      <section id="contact" class="scroll-mt-24 bg-(--brand-soft) py-16 lg:py-20 border-t border-rose-100">
        <div class="mx-auto max-w-5xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
            Ready to Plan Your Special Occasion?
          </h2>
          <p class="mt-4 text-lg text-slate-600 text-pretty">
            Contact {{ business.title }} today to discuss themes, decor, lighting, lawn setups, and full event coordination in Rawalpindi & Islamabad.
          </p>

          <div class="mt-8 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              v-if="whatsappUrl"
              :href="whatsappUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex justify-center items-center gap-x-2 rounded-md bg-(--brand) px-8 py-4 text-base font-semibold text-white shadow-md hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              Book via WhatsApp
            </a>

            <a
              :href="`tel:${cleanPhone}`"
              class="w-full sm:w-auto inline-flex justify-center items-center gap-x-2 rounded-md border border-slate-300 bg-white px-8 py-4 text-base font-semibold text-slate-800 shadow-xs hover:bg-slate-50 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-slate-500" />
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-2">
            <h3 class="text-xl font-bold text-white">{{ business.title }}</h3>
            <p class="mt-3 text-sm text-slate-400 max-w-md leading-relaxed">
              Full-service event management, wedding planning, decor styling, catering coordination, and media coverage in Rawalpindi, Pakistan.
            </p>
            <div class="mt-4 text-xs text-slate-400">
              Address: {{ formattedAddress }}
            </div>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="mt-4 space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Contact</h4>
            <ul class="mt-4 space-y-2 text-sm">
              <li>
                <a :href="`tel:${cleanPhone}`" class="hover:text-white transition-colors">
                  {{ business.phone }}
                </a>
              </li>
              <li v-if="whatsappUrl">
                <a :href="whatsappUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">
                  WhatsApp Consultation
                </a>
              </li>
              <li>
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">
                  Google Maps Profile
                </a>
              </li>
            </ul>
          </div>

        </div>

        <div class="mt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-400 gap-y-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Paradise Commercial, Phase IV, Rawalpindi</p>
        </div>
      </div>
    </footer>
  </div>
</template>

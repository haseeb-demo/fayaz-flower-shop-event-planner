<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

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

const business = {
  title: 'Fayaz flower Shop & event planner',
  categories: ['Wedding planner', 'Dried flower shop'],
  category: 'Wedding planner',
  address: 'Tarlai Kalan, Islamabad, 64000, Pakistan',
  complete_address: {
    borough: 'Tarlai Kalan',
    street: '',
    city: 'Islamabad',
    postal_code: '64000',
    state: '',
    country: 'PK',
  },
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours'],
  },
  phone: '+92 309 4592256',
  review_count: 62,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 2, '5': 60 },
  latitude: 33.6390057,
  longitude: 73.1535839,
  thumbnail:
    'https://lh3.googleusercontent.com/grass-cs/AABkmLe6kvq1ZrY8FErDqYfXiDv47zFAvKH6B40nZA2033GJKvBDKnO46KfIc6bhBS5Fgjwd-FRQdgiiAXVDggDzGK-ly8nZOTKZbWaIg3s9nPoA7ZPXuuNQslUh3qJAJCLmPxw2Wr304ejPo-et=w408-h306-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/Fayaz+flower+Shop+%26+event+planner/data=!4m7!3m6!1s0x38dfbf5a6e693e57:0xa10e5b265e2db069!8m2!3d33.6390057!4d73.1535839!16s%2Fg%2F11vkggcqjl!19sChIJVz5pblq_3zgRabAtXiZbDqE?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [{ name: 'Wheelchair accessible parking lot', enabled: true }],
    },
  ],
  user_reviews: [
    {
      Name: 'Syed Muhammad Ali Akbar',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocLsBf93xpAjdyw-YfgHTW_Dcv1AjTvllhKtHHYY54a4nmTVtg=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'Fayyaz Decoration and event management made my Nikkah event stage look absolutely beautiful! ❤️ Everything was perfectly arranged, and the decoration was completed on time as promised. The curtains were clean, the lights were working perfectly, and every little detail was taken care of. I truly loved the overall setup, and you made my special day even more memorable. 🥰✨\nThank you, Fayyaz Decor, for making my day so beautiful! Highly recommended to everyone looking for beautiful decoration with excellent service. ❤️🌸',
      Images: null,
      published_at: '2026-10-28T17:34:48.614241Z',
    },
    {
      Name: 'Malik Faizan',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocK_O_edH8zjuadtcNvp2jrDx0FpMQZQKEWte-6ass7zxCY21Q=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Beautiful decor and very cooperative and decent ppl. Highly recommended',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdsdnFQHyKU1tZfWeTVI8sV2m5GYv_UHil-uhFt_ueq2UUW1Ub_CHe4NgOHS27qJ3cHiAZ_d5C3WO0XhLfbOqbtFHfBciaKFRYoVBcC9qS4KSu9WmaTX37RxYEJfqUcZsAKnSEMPmUjcwls=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLerDnrUfg_djdlUsBp_drX54HqWDfuWZ-pWas7afQMYKCz_Oflm65E8rE2nloy3wUbDITB2mMF6SGXgjnLYgdhk3uIalsZpanUJjZMEajU1fACZyd-aSFb29smRhijJGPx8v3Z7caUmpSE=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcRiURW2GNB9bKhdn8zpy9-uJPpdwdpEQDjluSd6HcvY2q2Fe7XwUViV1PKWFoCAl5anJXHJkddDwRaqIQnpVz4UTq6rizmXqw2YtUZ3UdH4GZ6GiSq8DFzY5bZcgrLAPF3Z8B0rxDvcZT7=k-no',
      ],
      published_at: '2026-11-23T14:49:29.875664Z',
    },
    {
      Name: 'Raja Umer',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjWrg9iG6P-xHWW4E8LnDFEyEi_D5Gvq_uWnz0JGXsO56EsI3kcOOg=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'thats a good and decent work from fayaz flower shop ... we liked it very much ... keep it up the good work',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdeNbL_FSCZWgOuLuI323m6m2XMVSSvYjLydK5iO1ZJIkrCIPfmUh13oObse2F_NVxIi4wm6FqJeJpZbabxwSQi93deAFWTqdM_AhwhrMCnVWcClhpCxR8TP34fqePSgrZ4Y0oIACzM5QY=k-no',
      ],
      published_at: '2026-11-24T16:24:35.986972Z',
    },
    {
      Name: 'haiqa faheem',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjXUdVDDMqiPfcl5122UdFw4PxpHvvFv1S_UcE8dxXNkl9I_EJg=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'A huge thank you to the decoration team for making our dholki look absolutely beautiful! 💛\nEvery little detail was thoughtfully done and looked stunning.\nThe setup created such a warm, vibrant, and festive atmosphere.\nYour creativity and hard work truly made the event extra special.\nHighly recommended for anyone looking for elegant and memorable decorations!',
      Images: null,
      published_at: '2026-07-05T18:13:43.333202Z',
    },
    {
      Name: 'Wasiqa Waheed',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocJydKcVVCfJ_MNtgVaPr8TPg5JsXMKIJmeWhR2WEslREmIPMw=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Beautiful decor and very cooperative and decent ppl. Highly recommended.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcRPPiG0R5tW0is-mKBiZ0TvkeZTd0FVVCMI3zQ6op2fVg_aacan8pUzZpLkcNBpvJjdrmghGg2HPII59L8Qxg0dH68heTgkUbUufDQNFPEkoJU-MiJzqtaYjsRaNXDgVG9_rLd_vt3_5U_=k-no',
      ],
      published_at: '2026-10-30T07:42:34.273093Z',
    },
  ],
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
})

const siteTitle = `${business.title} | ${business.category} in ${business.complete_address.borough}`
const siteDescription = `Professional wedding planning and dried flower shop services in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} out of 5 stars by ${business.review_count} clients on Google.`

useSeoMeta({
  title: siteTitle,
  description: siteDescription,
  ogTitle: siteTitle,
  ogDescription: siteDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: siteTitle,
  twitterDescription: siteDescription,
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    },
  }),
])

const brandVars = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239',
} as const

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    todayDayName.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone,
    }).format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanedAddress = computed(() => {
  const parts = [
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address.replace(/\|/g, '').trim()
})

const telLink = computed(() => `tel:${business.phone.replace(/[^\d+]/g, '')}`)
const directionsLink = computed(
  () =>
    `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
)

const galleryImages = computed(() => {
  const imgs: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    imgs.push({ url: business.thumbnail, alt: `${business.title} – ${business.category}` })
  }
  for (const r of business.user_reviews) {
    if (r.Images) {
      for (const imgUrl of r.Images) {
        imgs.push({
          url: imgUrl,
          alt: `Event decor photo shared by ${r.Name} in a Google review`,
        })
      }
    }
  }
  return imgs.slice(0, 9)
})

const expandedReviews = ref<Record<number, boolean>>({})
function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function formatDate(iso: string) {
  try {
    const d = new Date(iso)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}
</script>

<template>
  <div :style="brandVars" class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900 focus:shadow-md"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-semibold tracking-tight text-zinc-900 max-w-[280px] sm:max-w-md truncate">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-full text-sm font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          v-if="galleryImages.length > 0"
          href="#gallery"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-zinc-700 hover:bg-zinc-50"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="w-full flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-(--brand) text-white shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-medium">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" aria-hidden="true" />
                <span>{{ business.review_rating }} out of 5 · {{ business.review_count }} Google Reviews</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl text-pretty">
                Exquisite wedding planning and dried flower arrangements crafted with care in {{ cleanedAddress }}. Making your special moments unforgettable.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-white text-zinc-900 border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-zinc-200 aspect-[4/3]">
                <img
                  v-if="business.thumbnail"
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="408"
                  height="306"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  class="w-full h-full object-cover"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <div class="border-b border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-500 font-semibold">Specialty</p>
              <p class="text-base font-medium text-zinc-900">{{ business.category }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-500 font-semibold">Location</p>
              <p class="text-base font-medium text-zinc-900">{{ business.complete_address.borough || 'Islamabad' }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-500 font-semibold">Google Rating</p>
              <p class="text-base font-medium text-zinc-900">★ {{ business.review_rating }} / 5.0</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider text-zinc-500 font-semibold">Availability</p>
              <p class="text-base font-medium text-zinc-900">Open 7 Days a Week</p>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">About the Service</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
                Crafting memorable moments and flawless event decor
              </h3>
              <p class="text-lg text-zinc-600 leading-relaxed">
                Specializing in wedding planning and dried flower arrangements, {{ business.title }} brings professional decoration and meticulous attention to detail to every stage and venue. Clients highlight punctual setups, clean curtains, vibrant lighting, and cooperative service tailored to traditional celebrations and joyous milestones.
              </p>

              <div class="pt-4 border-t border-zinc-200">
                <h4 class="text-sm font-semibold text-zinc-900 mb-3">Accessibility Features</h4>
                <ul class="space-y-2">
                  <li v-for="opt in business.about[0]?.options" :key="opt.name" class="flex items-center text-zinc-600 text-sm">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-(--brand) mr-2 shrink-0" aria-hidden="true" />
                    {{ opt.name }}
                  </li>
                </ul>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-200 space-y-6">
                <h4 class="text-xl font-serif font-semibold text-zinc-900">What clients appreciate</h4>
                <blockquote class="text-zinc-600 italic text-base leading-relaxed border-l-2 border-(--brand) pl-4">
                  "Everything was perfectly arranged, and the decoration was completed on time as promised. The curtains were clean, the lights were working perfectly, and every little detail was taken care of."
                </blockquote>
                <p class="text-sm font-medium text-zinc-500">— Verified Google Review</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-28 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Expertise & Offerings</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Curated Services for Your Special Day
            </h3>
            <p class="text-zinc-600 text-base">
              Dedicated professional planning and floral artistry tailored to your celebration requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div
              v-for="cat in business.categories"
              :key="cat"
              class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4"
            >
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-semibold text-lg">
                ✨
              </div>
              <h4 class="text-xl font-serif font-semibold text-zinc-900">{{ cat }}</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional execution and custom styling designed to provide an elegant atmosphere for weddings, Nikkahs, dholkis, and special events.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Visual Showcase</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Photos shared by guests on Google
            </h3>
            <p class="text-zinc-600 text-base">
              A glimpse of past event setups and floral arrangements.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="relative rounded-2xl overflow-hidden aspect-[4/3] bg-zinc-100 shadow-xs group"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                width="600"
                height="450"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Client Feedback</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Selected reviews from Google
            </h3>
            <div class="flex items-center justify-center space-x-2">
              <span class="text-2xl font-bold text-zinc-900">{{ business.review_rating }}</span>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" aria-hidden="true" />
              </div>
              <span class="text-zinc-500 text-sm">({{ business.review_count }} reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(rev, idx) in business.user_reviews"
              :key="rev.review_id"
              class="bg-white p-6 rounded-2xl border border-zinc-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <img
                      :src="rev.ProfilePicture"
                      :alt="rev.Name"
                      width="40"
                      height="40"
                      loading="lazy"
                      class="w-10 h-10 rounded-full object-cover bg-zinc-200"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div>
                      <h4 class="text-sm font-semibold text-zinc-900">{{ rev.Name }}</h4>
                      <p class="text-xs text-zinc-400">{{ formatDate(rev.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" aria-hidden="true" />
                  </div>
                </div>

                <p
                  class="text-zinc-600 text-sm whitespace-pre-line leading-relaxed"
                  :class="{ 'line-clamp-4': !expandedReviews[idx] }"
                >
                  "{{ rev.Description }}"
                </p>
              </div>

              <button
                v-if="rev.Description && rev.Description.length > 150"
                type="button"
                class="text-xs font-medium text-(--brand-ink) hover:underline self-start pt-1"
                @click="toggleReview(idx)"
              >
                {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
              </button>
            </div>
          </div>

          <div class="text-center mt-12">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center text-sm font-medium text-(--brand-ink) hover:underline"
            >
              Read all reviews on Google
              <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-20 sm:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Hours</h2>
            <h3 class="text-3xl font-serif font-bold text-zinc-900 tracking-tight">Opening Hours</h3>
            <p class="text-zinc-600 text-sm">Available throughout the week for event planning and floral services.</p>
          </div>

          <div class="bg-zinc-50 rounded-2xl border border-zinc-200 divide-y divide-zinc-200 overflow-hidden shadow-xs">
            <div
              v-for="(times, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 text-sm"
              :class="{ 'bg-(--brand-soft) font-semibold': todayDayName === day }"
            >
              <span class="text-zinc-900 flex items-center">
                {{ day }}
                <span v-if="todayDayName === day" class="ml-2 px-2 py-0.5 text-xs rounded-full bg-(--brand) text-white font-normal">Today</span>
              </span>
              <span class="text-zinc-600">
                {{ times.join(', ') }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Map Section -->
      <section id="contact" class="py-20 sm:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Location & Contact</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
                Visit Us in Islamabad
              </h3>
              <p class="text-zinc-600 text-base">
                Get in touch to discuss your upcoming event or floral requirements. We are ready to make your celebration special.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start space-x-3 text-zinc-600">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <span>{{ business.address }}</span>
                </div>
                <div class="flex items-center space-x-3 text-zinc-600">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0" aria-hidden="true" />
                  <a :href="telLink" class="hover:text-(--brand) transition-colors font-medium">{{ business.phone }}</a>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Call Now
                </a>
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-white text-zinc-900 border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-2xl overflow-hidden shadow-xl border border-zinc-200 aspect-[16/10] bg-zinc-200">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  :title="`Map showing ${business.title}`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <h3 class="text-white font-serif text-lg font-semibold">{{ business.title }}</h3>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional wedding planning and dried flower services in {{ cleanedAddress }}. Rated 5.0 on Google.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white text-sm font-semibold uppercase tracking-wider">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white text-sm font-semibold uppercase tracking-wider">Connect</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="telLink" class="hover:text-white transition-colors">{{ business.phone }}</a></li>
              <li>
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">
                  View on Google Maps
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Powered by verified Google Business data.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
/**
 * Business: Bearcat Tax Services
 * Archetype: Professional Services (Tax Preparation)
 * Location: Salt Lake City, UT
 */

definePageMeta({
  colorMode: 'light'
});

const business = {
  title: "Bearcat Tax Services",
  category: "Tax preparation service",
  categories: ["Tax preparation service"],
  address: "1996 W 4700 S, Salt Lake City, UT 84129",
  complete_address: {
    street: "1996 W 4700 S",
    city: "Salt Lake City",
    state: "Utah",
    postal_code: "84129",
    country: "US"
  },
  phone: "(801) 263-0598",
  latitude: 40.6678937,
  longitude: -111.9445374,
  review_count: 38,
  review_rating: 4.4,
  reviews_per_rating: {
    "1": 5,
    "2": 0,
    "3": 1,
    "4": 0,
    "5": 32
  },
  open_hours: {
    "Monday": ["8 AM–9 PM"],
    "Tuesday": ["8 AM–9 PM"],
    "Wednesday": ["8 AM–9 PM"],
    "Thursday": ["8 AM–9 PM"],
    "Friday": ["8 AM–9 PM"],
    "Saturday": ["8 AM–9 PM"],
    "Sunday": ["Closed"]
  },
  timezone: "America/Denver",
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=tTr8IxNKQMf31eqBcvO2bA&cb_client=search.gws-prod.grass&w=1200&h=630&yaw=2.5321455&pitch=0.38714406&thumbfov=100",
  about: [
    { name: "Identifies as veteran-owned", enabled: true },
    { name: "Wheelchair accessible parking lot", enabled: true },
    { name: "Appointment required", enabled: true },
    { name: "Appointments recommended", enabled: true }
  ],
  user_reviews: [
    {
      Name: "Tiffany Peart",
      Rating: 5,
      Description: "Bearcat Tax Service is by far the best my husband and I have ever been to. They are always professional, knowledgeable, and make the whole process easy and stress-free. Our sons go there as well, and they have had great experiences too.",
      published_at: "2026-04-14T22:53:51.051566Z",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVic6Fs8hXTZYNU6wMxnoVTfcheRSOmSeO4ToM12LY-ds2Kfjl6-Q=s120-c-rp-mo-ba12-br100"
    },
    {
      Name: "Toni Moore",
      Rating: 5,
      Description: "My husband and I have been going to Bear Cat for over 25 years. They get us in quickly, even toward the deadline for filing, and we have never had to wait longer than 10 to 15 minutes. The charges for what they do are extremely reasonably priced.",
      published_at: "2024-02-12T16:33:36.281837Z",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVo8uLukmk6KmFq030a6hb69XOcZfDSrOlXmQg-j-2eT9geKo1Q=s120-c-rp-mo-ba12-br100"
    },
    {
      Name: "Jen sandoval",
      Rating: 5,
      Description: "I have been working with Justin for the past few years. He is always friendly, professional, and provides outstanding service. His price is very reasonable, and I’m consistently impressed with the level of care and expertise he offers.",
      published_at: "2025-01-10T15:35:45.027184Z",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXEUPLnLg95eyzHnFq1UHe_EsR3lL_JEwkJroax4OQZlzKLq7rKWQ=s120-c-rp-mo-ba12-br100"
    },
    {
      Name: "Anastacha Smith",
      Rating: 5,
      Description: "Jetti is an amazing guy to work with!! I have been going there for years with my grandpa and this year I brought my, newly married, husband and he was super helpful!! Customer service and genuine personality makes him great to work with!",
      published_at: "2024-03-16T06:01:10.491995Z",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLl7JNdbY90HprITpi-UtZxq93ivSOwEWqySLalqyRxzM9kyw=s120-c-rp-mo-br100"
    }
  ]
};

// State
const isMenuOpen = ref(false);
const today = ref<string | null>(null);

onMounted(() => {
  try {
    today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date());
  } catch (e) {
    today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date());
  }
});

// Helpers
const brandStyles = {
  '--brand': '#1d4ed8', // blue-700
  '--brand-dark': '#1e40af', // blue-800
  '--brand-soft': '#eff6ff', // blue-50
  '--brand-ink': '#1e3a8a', // blue-900
};

const formatTel = (phone: string) => `tel:${phone.replace(/[^\d+]/g, '')}`;
const mapsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`);

const enabledAttributes = computed(() => business.about.flatMap(group => group.options).filter(opt => opt.enabled));

const formatDate = (dateStr: string) => {
  const date = new Date(dateStr);
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date);
};

const closeMenu = () => {
  isMenuOpen.value = false;
};

// SEO
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
});

useSeoMeta({
  title: `${business.title} | Tax Preparation in Salt Lake City`,
  description: `Bearcat Tax Services provides professional, affordable tax preparation in Salt Lake City. Veteran-owned family business with over 25 years of experience.`,
  ogTitle: `${business.title} | Salt Lake City Tax Preparation`,
  ogDescription: `Trusted tax preparation services in Salt Lake City. Professional, knowledgeable, and affordable state and federal tax filing.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
});

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
]);

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
);

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
);
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-slate-900 antialiased">
    <!-- Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-200 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex shrink-0 items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ business.title }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-x-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Hours</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Contact</a>
          <a :href="formatTel(business.phone)" class="inline-flex items-center justify-center rounded-lg bg-(--brand) px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) motion-safe:transition-colors">
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <div class="flex md:hidden">
          <button 
            type="button" 
            class="inline-flex items-center justify-center rounded-md p-2 text-slate-700"
            :aria-expanded="isMenuOpen"
            @click="isMenuOpen = !isMenuOpen"
          >
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Nav Overlay -->
      <div v-if="isMenuOpen" class="fixed inset-0 z-50 bg-white px-6 py-6 md:hidden">
        <div class="flex items-center justify-between">
          <span class="text-xl font-bold text-(--brand-ink)">{{ business.title }}</span>
          <button type="button" class="rounded-md p-2 text-slate-700" @click="closeMenu">
            <UIcon name="i-lucide-x" class="size-6" />
          </button>
        </div>
        <div class="mt-8 flow-root">
          <div class="space-y-4">
            <a href="#about" class="block text-lg font-semibold text-slate-900" @click="closeMenu">About</a>
            <a href="#reviews" class="block text-lg font-semibold text-slate-900" @click="closeMenu">Reviews</a>
            <a href="#hours" class="block text-lg font-semibold text-slate-900" @click="closeMenu">Hours</a>
            <a href="#contact" class="block text-lg font-semibold text-slate-900" @click="closeMenu">Contact</a>
          </div>
          <div class="mt-8">
            <a :href="formatTel(business.phone)" class="flex w-full items-center justify-center rounded-lg bg-(--brand) py-4 text-center text-lg font-bold text-white shadow-sm">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-50 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12">
            <div class="lg:col-span-7">
              <div class="flex items-center gap-2 text-sm font-medium text-(--brand-ink)">
                <UBadge color="neutral" variant="subtle" size="sm" class="bg-(--brand-soft) text-(--brand-ink)">{{ business.category }}</UBadge>
                <span class="text-slate-400">•</span>
                <span>Salt Lake City, UT</span>
              </div>
              <h1 class="mt-4 text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl">
                Expert Tax Preparation You Can Trust
              </h1>
              <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
                Professional, knowledgeable, and affordable tax services for individuals and families. A family-owned Salt Lake City staple dedicated to making your tax season easy and stress-free.
              </p>
              
              <div class="mt-8 flex flex-wrap items-center gap-4">
                <a :href="formatTel(business.phone)" class="rounded-xl bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-md hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) motion-safe:transition-all motion-safe:hover:scale-105">
                  Call to Schedule
                </a>
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="rounded-xl border border-slate-300 bg-white px-8 py-4 text-lg font-bold text-slate-700 shadow-sm hover:bg-slate-50 motion-safe:transition-all">
                  Get Directions
                </a>
              </div>

              <div class="mt-10 flex items-center gap-4">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.floor(business.review_rating) ? 'text-slate-300' : ''" />
                </div>
                <span class="text-sm font-semibold text-slate-700">
                  {{ business.review_rating }} Rating · {{ business.review_count }} Google Reviews
                </span>
              </div>
            </div>

            <div class="mt-12 lg:col-span-5 lg:mt-0">
              <div class="relative aspect-video overflow-hidden rounded-2xl shadow-2xl lg:aspect-square">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} exterior in Salt Lake City`"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-slate-200 bg-white py-6">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 md:grid-cols-4 lg:gap-8">
            <div v-for="attr in enabledAttributes.slice(0, 4)" :key="attr.name" class="flex items-center gap-2">
              <div class="flex size-8 shrink-0 items-center justify-center rounded-full bg-(--brand-soft)">
                <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" />
              </div>
              <span class="text-xs font-semibold text-slate-700 sm:text-sm">{{ attr.name }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:items-center lg:gap-16">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Trusted in Salt Lake City for Decades</h2>
              <p class="mt-6 text-lg leading-relaxed text-slate-600">
                Bearcat Tax Services is a local, family-owned business that has been serving the community for over 25 years. We pride ourselves on being professional, knowledgeable, and genuinely friendly. Whether you are filing a simple return or need help with complex IRS issues, our team—including Ray and Justin—is here to ensure your experience is outstanding and affordable.
              </p>
              <div class="mt-8 space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-users" class="mt-1 size-5 text-(--brand-ink)" />
                  <div>
                    <h3 class="font-bold text-slate-900">Family-Owned & Operated</h3>
                    <p class="text-sm text-slate-600">Personalized service with a local touch you won't find at big national chains.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-badge-check" class="mt-1 size-5 text-(--brand-ink)" />
                  <div>
                    <h3 class="font-bold text-slate-900">Veteran-Owned Business</h3>
                    <p class="text-sm text-slate-600">Proudly serving those who serve, with integrity and dedication.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="mt-12 lg:mt-0">
              <div class="rounded-3xl bg-slate-100 p-8">
                <h3 class="text-xl font-bold text-slate-900">Why Residents Choose Us</h3>
                <ul class="mt-6 space-y-4">
                  <li v-for="point in ['Quick, 15-minute average wait times', 'Reasonable and transparent pricing', 'Decades of federal and state tax expertise', 'Friendly, non-judgmental environment']" :key="point" class="flex items-center gap-3">
                    <UIcon name="i-lucide-circle-check" class="size-5 text-emerald-600" />
                    <span class="font-medium text-slate-700">{{ point }}</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 bg-slate-50 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">What Our Clients Say</h2>
            <div class="mt-4 flex flex-col items-center justify-center gap-2">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" :class="i > Math.floor(business.review_rating) ? 'text-slate-300' : ''" />
              </div>
              <p class="text-lg font-bold text-slate-900">{{ business.review_rating }} out of 5 based on {{ business.review_count }} reviews</p>
            </div>
          </div>

          <div class="mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in business.user_reviews" :key="review.Name" class="flex flex-col rounded-2xl bg-white p-6 shadow-sm ring-1 ring-slate-200">
              <div class="flex items-center gap-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <h3 class="text-sm font-bold text-slate-900">{{ review.Name }}</h3>
                  <div class="flex items-center text-xs text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" :class="i > review.Rating ? 'text-slate-200' : ''" />
                    <span class="ml-2 text-slate-500">{{ formatDate(review.published_at) }}</span>
                  </div>
                </div>
              </div>
              <blockquote class="mt-4 flex-grow text-sm leading-relaxed text-slate-600 italic">
                "{{ review.Description }}"
              </blockquote>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-bold text-(--brand-ink) hover:underline">
              Read all reviews on Google
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Hours Section -->
      <section id="hours" class="scroll-mt-24 py-20">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="overflow-hidden rounded-2xl bg-white shadow-lg ring-1 ring-slate-200">
            <div class="bg-(--brand) px-6 py-4">
              <h2 class="flex items-center gap-2 text-xl font-bold text-white">
                <UIcon name="i-lucide-clock" class="size-5" />
                Office Hours
              </h2>
            </div>
            <div class="p-6">
              <div class="space-y-3">
                <div 
                  v-for="(times, day) in business.open_hours" 
                  :key="day" 
                  class="flex items-center justify-between rounded-lg px-3 py-2"
                  :class="today === day ? 'bg-(--brand-soft) ring-1 ring-(--brand)/20' : ''"
                >
                  <span class="font-bold text-slate-700" :class="today === day ? 'text-(--brand-ink)' : ''">{{ day }}</span>
                  <div class="flex flex-col items-end">
                    <span 
                      v-for="time in times" 
                      :key="time" 
                      class="text-sm font-medium"
                      :class="[
                        time === 'Closed' ? 'text-rose-600' : 'text-slate-600',
                        today === day ? 'text-(--brand-ink)' : ''
                      ]"
                    >
                      {{ time }}
                    </span>
                  </div>
                </div>
              </div>
              <div class="mt-6 border-t border-slate-100 pt-6">
                <p class="text-center text-sm font-medium text-slate-500">
                  <UIcon name="i-lucide-info" class="mr-1 inline size-4" />
                  Appointments are recommended for the best experience.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Map -->
      <section id="contact" class="scroll-mt-24 bg-slate-900 py-20 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16">
            <div>
              <h2 class="text-3xl font-bold tracking-tight">Visit Our Office</h2>
              <p class="mt-6 text-lg text-slate-300">
                We are conveniently located in Salt Lake City on W 4700 S. Stop by or call us today to handle your tax preparation needs.
              </p>
              
              <div class="mt-10 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white/10">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold">Address</h3>
                    <p class="text-slate-300">{{ business.address }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white/10">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold">Phone</h3>
                    <a :href="formatTel(business.phone)" class="text-slate-300 hover:text-white">{{ business.phone }}</a>
                  </div>
                </div>
              </div>
              
              <div class="mt-10">
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 rounded-xl bg-white px-8 py-4 text-lg font-bold text-slate-900 hover:bg-slate-100 motion-safe:transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  Get Directions
                </a>
              </div>
            </div>
            
            <div class="mt-12 lg:mt-0">
              <div class="relative h-96 overflow-hidden rounded-2xl shadow-xl grayscale contrast-125">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="h-full w-full border-0"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Map showing Bearcat Tax Services location"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col items-center justify-between gap-8 md:flex-row">
          <div>
            <span class="text-lg font-bold text-(--brand-ink)">{{ business.title }}</span>
            <p class="mt-2 text-sm text-slate-500">Expert Tax Preparation in Salt Lake City, UT</p>
          </div>
          <div class="flex flex-wrap justify-center gap-x-8 gap-y-4">
            <a href="#about" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink)">About</a>
            <a href="#reviews" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink)">Reviews</a>
            <a href="#hours" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink)">Hours</a>
            <a href="#contact" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink)">Contact</a>
          </div>
        </div>
        <div class="mt-12 border-t border-slate-100 pt-8 text-center text-xs text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-2 italic">A family-owned business for over 25 years.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@font-face {
  font-family: 'Inter';
  font-style: normal;
  font-weight: 100 900;
  font-display: swap;
  src: url('https://fonts.gstatic.com/s/inter/v13/UcCO3FwrK3iLTeHuS_fvQtMwCp50KnMw2boKoduKmMEVuLyfAZ9hjp-Ek-_EeA.woff2') format('woff2');
}

:root {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}
</style>

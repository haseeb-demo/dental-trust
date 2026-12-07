<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: 'Dental Trust',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'R2PG+JRC Dental Trust, Kachi Abadi St, Tekri Colony Bath Island, Karachi, 75500, Pakistan',
  open_hours: {
    Friday: ['2:30–6:30 PM'],
    Monday: ['2:30–6:30 PM'],
    Saturday: ['2:30–6:30 PM'],
    Sunday: ['Closed'],
    Thursday: ['2:30–6:30 PM'],
    Tuesday: ['2:30–6:30 PM'],
    Wednesday: ['Closed']
  },
  phone: '+92 302 2264432',
  review_count: 2,
  review_rating: 5,
  latitude: 24.8365509,
  longitude: 67.0270216,
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Tekri Colony Bath Island',
    street: 'R2PG+JRC, Kachi Abadi St',
    city: 'Karachi',
    postal_code: '75500',
    country: 'PK'
  },
  user_reviews: [
    {
      Name: 'cmanager khi',
      Rating: 5,
      text_translated: 'Very good doctor, expert and experienced.',
      published_at: '2026-07-30T12:12:11.18912Z'
    }
  ]
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Trust'} | Dental clinic in Karachi`,
  description: `Professional dental care services at ${b.value?.title || 'Dental Trust'} in Karachi. Read patient reviews, check operating hours, and book your visit.`,
  ogTitle: `${b.value?.title || 'Dental Trust'} | Dental clinic in Karachi`,
  ogDescription: `Professional dental care services at ${b.value?.title || 'Dental Trust'} in Karachi. Read patient reviews, check operating hours, and book your visit.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Trust'} | Dental clinic in Karachi`,
  twitterDescription: `Professional dental care services at ${b.value?.title || 'Dental Trust'} in Karachi.`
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
  defineLocalBusiness({
    name: b.value?.title,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    openingHoursSpecification: b.value?.open_hours ? Object.entries(b.value.open_hours).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[0] : undefined,
      closes: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[1] : undefined
    })).filter(spec => spec.opens) : undefined,
    aggregateRating: b.value?.review_count ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    currentDay.value = formatter.format(new Date())
  } catch {
    currentDay.value = ''
  }
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function submitContactForm() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    formFeedback.value = 'Thank you for your message. We will get back to you soon.'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formFeedback.value = 'Please enter a valid email address.'
    return
  }

  const businessEmail = Array.isArray(b.value?.emails) && b.value.emails[0] ? b.value.emails[0] : 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  formFeedback.value = `Your email app should have opened with your message. If it did not, contact us directly at ${businessEmail}.`

  window.location.href = `mailto:${businessEmail}?subject=${subject}&body=${body}`
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-neutral-100">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-xl tracking-tight text-neutral-900 flex items-center gap-2">
          <UIcon name="i-lucide-cross" class="size-6 text-(--brand)" />
          <span>{{ b?.title || 'Dental Trust' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 bg-neutral-100 hover:bg-neutral-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl transition-colors shadow-xs">
            <span>Book Appointment</span>
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 text-neutral-700 hover:text-neutral-900 rounded-lg hover:bg-neutral-100 transition-colors"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle mobile menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900">Hours</a>
        <a href="#location" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900">Location</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full text-center py-3 bg-neutral-100 font-semibold text-neutral-900 rounded-xl">
            Call {{ b.phone }}
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="w-full text-center py-3 bg-(--brand) text-white font-semibold rounded-xl shadow-xs">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden bg-(--brand-soft)">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 bg-white px-3.5 py-1.5 rounded-full border border-neutral-200 text-xs font-semibold text-neutral-700 shadow-xs">
                <UIcon name="i-lucide-award" class="size-4 text-(--brand)" />
                <span>{{ b?.category || 'Dental Clinic' }} in {{ b?.complete_address?.city || 'Karachi' }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ b?.title || 'Dental Trust' }}
              </h1>
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl text-pretty leading-relaxed">
                Expert and experienced dental care in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}. Providing professional treatments with a commitment to your oral health and comfortable smile.
              </p>
              
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 py-3.5 rounded-xl transition-colors shadow-sm text-base">
                  <span>Book an Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 bg-white hover:bg-neutral-50 text-neutral-900 border border-neutral-200 font-semibold px-6 py-3.5 rounded-xl transition-colors text-base">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>{{ b.phone }}</span>
                </a>
              </div>

              <div v-if="b?.review_count && b.review_count > 0" class="pt-4 flex items-center gap-4 border-t border-neutral-200/60 max-w-md">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
                </div>
                <div>
                  <div class="text-sm font-bold text-neutral-900">{{ b.review_rating }} out of 5 stars</div>
                  <div class="text-xs text-neutral-500">Based on {{ b.review_count }} patient {{ b.review_count === 1 ? 'review' : 'reviews' }}</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="bg-white p-6 sm:p-8 rounded-3xl border border-neutral-200/80 shadow-xl space-y-6">
                <div class="flex items-center justify-between pb-4 border-b border-neutral-100">
                  <span class="font-bold text-neutral-900 text-lg">Quick Info</span>
                  <UBadge variant="subtle" color="primary" class="bg-(--brand-soft) text-(--brand-ink) font-semibold">Verified Practice</UBadge>
                </div>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <div class="p-2 bg-neutral-100 rounded-lg text-neutral-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                    </div>
                    <div>
                      <div class="font-medium text-neutral-900">Location</div>
                      <div class="text-neutral-600 mt-0.5">{{ b?.address || 'Karachi, Pakistan' }}</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2 bg-neutral-100 rounded-lg text-neutral-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                    </div>
                    <div>
                      <div class="font-medium text-neutral-900">Operating Hours</div>
                      <div class="text-neutral-600 mt-0.5">Monday – Saturday: 2:30 PM – 6:30 PM</div>
                      <div class="text-neutral-500 text-xs mt-1">Sunday: Closed</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2 bg-neutral-100 rounded-lg text-neutral-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                    </div>
                    <div>
                      <div class="font-medium text-neutral-900">Direct Contact</div>
                      <div class="text-neutral-600 mt-0.5">{{ b?.phone || 'Available via phone' }}</div>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a href="#contact" class="w-full flex items-center justify-center gap-2 bg-neutral-900 hover:bg-neutral-800 text-white font-medium py-3 rounded-xl transition-colors">
                    <span>Send a Message</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-neutral-200 bg-white py-8">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-neutral-900">Expert Care</div>
              <div class="text-xs sm:text-sm text-neutral-500">Experienced specialist</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-neutral-900">5.0 ★</div>
              <div class="text-xs sm:text-sm text-neutral-500">Patient satisfaction</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-neutral-900">Bath Island</div>
              <div class="text-xs sm:text-sm text-neutral-500">Karachi location</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-neutral-900">Daily Slots</div>
              <div class="text-xs sm:text-sm text-neutral-500">Mon–Sat afternoon hours</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 bg-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">
                About the Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Dedicated dental healthcare in a trusted environment
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed text-pretty">
                Located in Tekri Colony Bath Island, Karachi, {{ b?.title || 'Dental Trust' }} offers professional dental care focused on patient comfort and clinical excellence. Patients frequently highlight the expert and experienced treatment received at the clinic.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-1.5 bg-emerald-50 text-emerald-600 rounded-full shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Professional expertise</h3>
                    <p class="text-neutral-500 text-xs mt-0.5">Skilled dental practitioners dedicated to quality treatments.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1.5 bg-emerald-50 text-emerald-600 rounded-full shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Convenient scheduling</h3>
                    <p class="text-neutral-500 text-xs mt-0.5">Afternoon sessions available Monday through Saturday.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1.5 bg-emerald-50 text-emerald-600 rounded-full shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Patient-first approach</h3>
                    <p class="text-neutral-500 text-xs mt-0.5">Clear communication and attentive care for every visitor.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 relative space-y-6">
                <div class="absolute -top-4 -right-4 bg-(--brand) text-white p-4 rounded-2xl shadow-lg hidden sm:block">
                  <UIcon name="i-lucide-shield-check" class="size-8" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Practice Overview</h3>
                <div class="space-y-4 text-sm text-neutral-600">
                  <div class="flex justify-between py-2 border-b border-neutral-200/60">
                    <span class="font-medium text-neutral-900">Primary Category</span>
                    <span>{{ b?.category || 'Dental Clinic' }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-neutral-200/60">
                    <span class="font-medium text-neutral-900">City</span>
                    <span>{{ b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-neutral-200/60">
                    <span class="font-medium text-neutral-900">Area</span>
                    <span>{{ b?.complete_address?.borough || 'Bath Island' }}</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="font-medium text-neutral-900">Rating</span>
                    <span class="font-semibold text-amber-600">5.0 / 5.0 (2 reviews)</span>
                  </div>
                </div>
                <div class="pt-4">
                  <a href="#contact" class="block w-full text-center bg-neutral-900 hover:bg-neutral-800 text-white font-semibold py-3 rounded-xl transition-colors">
                    Get in Touch
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 md:py-32 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">
              Our Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Professional dental treatments
            </h2>
            <p class="text-neutral-600 text-base">
              Comprehensive dental care services tailored to your oral health requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-2">General Dentistry</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Routine check-ups, diagnostics, and preventative care to maintain your dental health and hygiene.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                  <span>Enquire about visits</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-2">Restorative Care</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Treatments designed to restore tooth function, improve appearance, and ensure long-lasting oral wellness.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                  <span>Enquire about visits</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-user-check" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-2">Consultation & Advice</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Expert consultations with experienced practitioners to address your specific dental concerns.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                  <span>Enquire about visits</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-neutral-900 text-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
            Ready to schedule your visit with {{ b?.title || 'Dental Trust' }}?
          </h2>
          <p class="text-neutral-400 max-w-xl mx-auto text-base">
            Contact us today or call {{ b?.phone || 'our office' }} to book your appointment during our afternoon operating hours.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="bg-(--brand) hover:bg-sky-600 text-white font-semibold px-8 py-3.5 rounded-xl transition-colors">
              Book Appointment
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="bg-neutral-800 hover:bg-neutral-700 text-white font-semibold px-8 py-3.5 rounded-xl transition-colors">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-32 bg-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">
                Patient Feedback
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected reviews
              </h2>
              <p class="text-neutral-600 text-base">
                Read what our patients have to say about their experience.
              </p>
            </div>
            <div v-if="b?.review_count" class="bg-neutral-50 border border-neutral-200/80 px-6 py-4 rounded-2xl flex items-center gap-4">
              <div class="text-3xl font-bold text-neutral-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <div class="text-xs text-neutral-500 mt-0.5">Based on {{ b.review_count }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(review, index) in (b?.user_reviews || [])" :key="index" class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200/80 space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :alt="review.Name || 'Patient'" size="md" />
                    <div>
                      <div class="font-bold text-neutral-900 text-sm">{{ review.Name || 'Verified Patient' }}</div>
                      <div class="text-xs text-neutral-500">{{ review.When || 'Recent review' }}</div>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ review.text_translated || review.text_original || review.Description || 'Excellent professional care.' }}"
                </p>
              </div>
              <div v-if="review.text_original && review.text_original !== review.text_translated" class="text-xs text-neutral-400 pt-2 border-t border-neutral-200/60">
                Original: {{ review.text_original }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 md:py-32 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening hours
            </h2>
            <p class="text-neutral-600 text-base">
              Visit our clinic during regular operational hours.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-neutral-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-neutral-100">
              <div 
                v-for="(hours, day) in (b?.open_hours || {})" 
                :key="day" 
                class="px-6 sm:px-8 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': currentDay === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-neutral-900">{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <div>
                  <span v-if="Array.isArray(hours) && hours[0] && hours[0] !== 'Closed'" class="text-neutral-900 font-medium">
                    {{ hours.join(', ') }}
                  </span>
                  <span v-else class="text-neutral-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-32 bg-white border-t border-neutral-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Clinic location
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                {{ b?.address || 'R2PG+JRC Dental Trust, Kachi Abadi St, Tekri Colony Bath Island, Karachi, 75500, Pakistan' }}
              </p>
              
              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-sm text-neutral-700">
                  <div class="p-2 bg-neutral-100 rounded-lg text-neutral-900">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <div class="font-medium text-neutral-900">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-(--brand) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-sm text-neutral-700">
                  <div class="p-2 bg-neutral-100 rounded-lg text-neutral-900">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <div class="font-medium text-neutral-900">Area</div>
                    <div>{{ b?.complete_address?.borough || 'Tekri Colony Bath Island, Karachi' }}</div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 bg-neutral-900 hover:bg-neutral-800 text-white font-semibold px-6 py-3.5 rounded-xl transition-colors shadow-xs"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-96 rounded-3xl overflow-hidden border border-neutral-200 shadow-lg bg-neutral-100">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Dental Trust Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                  Map location coordinates unavailable.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 md:py-32 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">
              Support
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently asked questions
            </h2>
            <p class="text-neutral-600 text-base">
              Common questions about visits, hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>What are the operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We are open Monday through Saturday from 2:30 PM to 6:30 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                {{ b?.address || 'R2PG+JRC Dental Trust, Kachi Abadi St, Tekri Colony Bath Island, Karachi, 75500, Pakistan' }}
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                You can reach us directly by phone at {{ b?.phone || 'our listed number' }} or by using the contact form on this page.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/80 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-neutral-900 cursor-pointer list-none">
                <span>Are consultations available daily?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                Consultations are available during our operating hours from Monday to Saturday, 2:30 PM – 6:30 PM.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-32 bg-white border-t border-neutral-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact our practice
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Send us an enquiry using the form or reach us via phone or address details.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3 text-sm text-neutral-700">
                  <div class="p-2 bg-neutral-100 rounded-lg text-neutral-900">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <div class="font-medium text-neutral-900">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-(--brand) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-sm text-neutral-700">
                  <div class="p-2 bg-neutral-100 rounded-lg text-neutral-900">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <div class="font-medium text-neutral-900">Address</div>
                    <div>{{ b?.address || 'Karachi, Pakistan' }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 shadow-xs">
                <form @submit.prevent="submitContactForm" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-neutral-900">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100" 
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="Enter your full name"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254" 
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                        placeholder="your.email@example.com"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="phone" class="block text-sm font-semibold text-neutral-900">Phone Number <span class="text-neutral-400 font-normal">(Optional)</span></label>
                      <input 
                        type="tel" 
                        id="phone" 
                        v-model="formPhone" 
                        maxlength="30" 
                        autocomplete="tel"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                        placeholder="+92 ..."
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none"
                      placeholder="Please describe your enquiry..."
                    ></textarea>
                  </div>

                  <div v-if="formFeedback" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-emerald-50 text-emerald-700 border border-emerald-200'" aria-live="polite">
                    {{ formFeedback }}
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      class="w-full flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-4 rounded-xl transition-colors shadow-sm text-base"
                    >
                      <span>Send Enquiry</span>
                      <UIcon name="i-lucide-send" class="size-4" />
                    </button>
                    <p class="text-xs text-neutral-500 text-center mt-3">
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
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-white font-bold text-xl">
              <UIcon name="i-lucide-cross" class="size-6 text-(--brand)" />
              <span>{{ b?.title || 'Dental Trust' }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental clinic providing expert and experienced care in Karachi.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm">Contact Info</h3>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></li>
              <li>Address: {{ b?.complete_address?.borough || 'Bath Island, Karachi' }}</li>
              <li>Hours: Mon–Sat, 2:30 PM – 6:30 PM</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Trust' }}. All rights reserved.</div>
          <div>Professional Healthcare Services</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 flex items-center justify-center gap-2 bg-neutral-100 hover:bg-neutral-200 text-neutral-900 font-semibold py-3 rounded-xl transition-colors text-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl transition-colors text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book</span>
      </a>
    </div>
  </div>
</template>

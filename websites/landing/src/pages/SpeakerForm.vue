<script lang="ts" setup>
/**
 * Speaker application - submits directly to Google Form (owned by hackerhousecn@gmail.com)
 * Form: https://docs.google.com/forms/d/e/1FAIpQLSf8o6uieY-qm4Jjiia3fKPePMiFe61g9AG34_YthohZxk11nA/viewform
 * Responses: Google Form "ETHChiangmai 2026 Speaker Application" → Responses tab / linked Sheet
 */
const GOOGLE_FORM_ACTION = 'https://docs.google.com/forms/d/e/1FAIpQLSf8o6uieY-qm4Jjiia3fKPePMiFe61g9AG34_YthohZxk11nA/formResponse'
const GOOGLE_FORM_VIEW = 'https://docs.google.com/forms/d/e/1FAIpQLSf8o6uieY-qm4Jjiia3fKPePMiFe61g9AG34_YthohZxk11nA/viewform'

// Google Form entry IDs
const ENTRY_IDS = {
  name: 'entry.1352732351',
  email: 'entry.1948240090',
  telegram: 'entry.602943801',
  titleOrg: 'entry.1102152568',
  bio: 'entry.1251059325',
  social: 'entry.1339582323',
  talkTitle: 'entry.448465980',
  abstract: 'entry.1647916103',
  format: 'entry.971153045',
}

const FORMAT_OPTIONS = ['Talk', 'Panel', 'Workshop'] as const

import { ref, onMounted, onUnmounted } from 'vue'
import { RouterLink } from 'vue-router'
import LogoDark from '@/assets/logo-figma.png'
import LogoLight from '@/assets/logo-long.svg'

const navScrolled = ref(false)
function onScroll() { navScrolled.value = window.scrollY > 30 }
onMounted(() => window.addEventListener('scroll', onScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', onScroll))

const form = ref({
  name: '',
  email: '',
  telegram: '',
  titleOrg: '',
  bio: '',
  social: '',
  talkTitle: '',
  abstract: '',
  format: [] as string[],
})

const status = ref<'idle' | 'sending' | 'done' | 'error'>('idle')
const formatError = ref(false)

async function submit() {
  if (form.value.format.length === 0) {
    formatError.value = true
    return
  }
  formatError.value = false
  status.value = 'sending'

  const body = new URLSearchParams()
  body.append(ENTRY_IDS.name, form.value.name)
  body.append(ENTRY_IDS.email, form.value.email)
  body.append(ENTRY_IDS.telegram, form.value.telegram)
  body.append(ENTRY_IDS.titleOrg, form.value.titleOrg)
  body.append(ENTRY_IDS.bio, form.value.bio)
  body.append(ENTRY_IDS.social, form.value.social)
  body.append(ENTRY_IDS.talkTitle, form.value.talkTitle)
  body.append(ENTRY_IDS.abstract, form.value.abstract)
  for (const f of form.value.format) body.append(ENTRY_IDS.format, f)

  try {
    // Google Forms does not send CORS headers, so the response is opaque.
    await fetch(GOOGLE_FORM_ACTION, { method: 'POST', mode: 'no-cors', body })
    status.value = 'done'
    window.scrollTo({ top: 0, behavior: 'smooth' })
  } catch {
    status.value = 'error'
  }
}
</script>

<template>
  <div class="min-h-screen" style="background: #faf0e8">

    <!-- NAV -->
    <header
      class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
      :class="navScrolled ? 'bg-[#faf0e8]/95 backdrop-blur-md shadow-sm' : 'bg-transparent'"
    >
      <div class="max-w-5xl mx-auto px-6 py-4 flex items-center justify-between">
        <RouterLink to="/">
          <img :src="navScrolled ? LogoDark : LogoLight" alt="ETHChiangmai" class="h-8 w-auto object-contain" />
        </RouterLink>
        <RouterLink
          to="/participate"
          class="inline-flex items-center gap-2 text-xs font-medium px-3 py-1.5 rounded-full border transition-colors"
          :class="navScrolled
            ? 'border-[#0d0918]/25 text-[#0d0918] hover:bg-[#0d0918] hover:text-white'
            : 'border-white/50 text-white hover:bg-white hover:text-[#0d0918]'"
        ><i class="fa-solid fa-arrow-left text-[10px]"></i> Participate</RouterLink>
      </div>
    </header>

    <!-- HERO -->
    <section class="relative pt-36 pb-14 px-6 text-center" style="background: linear-gradient(160deg, #1a0a3e 0%, #0d0918 100%)">
      <div class="absolute inset-0 pointer-events-none" aria-hidden="true">
        <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] rounded-full opacity-15" style="background: radial-gradient(circle, #7632c8 0%, transparent 70%)" />
      </div>
      <div class="relative z-10 max-w-2xl mx-auto">
        <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl mb-6" style="background: rgba(118,50,200,0.15); border: 1.5px solid rgba(118,50,200,0.3)">
          <i class="fa-solid fa-microphone text-2xl" style="color: #7632c8"></i>
        </div>
        <p class="text-sm font-bold tracking-[0.22em] uppercase mb-4 gradient-text-cool">✦ ETHChiangmai 2026</p>
        <h1 class="font-display text-4xl md:text-5xl text-white mb-4">Submit a Talk</h1>
        <p class="text-base text-white/50 leading-relaxed">Share your research, project, or ideas with a room full of passionate Ethereum builders.</p>
      </div>
    </section>

    <!-- FORM -->
    <section class="py-16 px-6">
      <div class="max-w-2xl mx-auto">

        <!-- Success -->
        <div v-if="status === 'done'" class="rounded-2xl bg-white border border-[#0d0918]/8 shadow-sm p-10 text-center">
          <div class="inline-flex items-center justify-center w-14 h-14 rounded-full mb-5" style="background: rgba(118,50,200,0.12)">
            <i class="fa-solid fa-check text-xl" style="color: #7632c8"></i>
          </div>
          <h2 class="font-display text-2xl text-[#0d0918] mb-3">Thanks, we got your application!</h2>
          <p class="text-sm text-[#0d0918]/60 leading-relaxed mb-6">Our team will review it and get back to you via email or Telegram.</p>
          <RouterLink to="/participate" class="inline-flex items-center gap-2 text-sm font-semibold text-[#7632c8] hover:underline">
            <i class="fa-solid fa-arrow-left text-xs"></i> Back to Participate
          </RouterLink>
        </div>

        <!-- Form -->
        <form v-else @submit.prevent="submit" class="rounded-2xl bg-white border border-[#0d0918]/8 shadow-sm overflow-hidden">
          <div class="p-8 md:p-10 space-y-8">

            <!-- About you -->
            <div class="space-y-6">
              <p class="text-sm font-bold text-[#0d0918]">About you</p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div>
                  <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">Full Name <span class="text-[#7632c8]">*</span></label>
                  <input v-model="form.name" type="text" required placeholder="Vitalik Buterin"
                    class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition" />
                </div>
                <div>
                  <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">Title &amp; Organization <span class="text-[#7632c8]">*</span></label>
                  <input v-model="form.titleOrg" type="text" required placeholder="Co-Founder, Ethereum Foundation"
                    class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div>
                  <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">Email <span class="text-[#7632c8]">*</span></label>
                  <input v-model="form.email" type="email" required placeholder="you@example.com"
                    class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition" />
                </div>
                <div>
                  <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">Telegram <span class="text-[#7632c8]">*</span></label>
                  <input v-model="form.telegram" type="text" required placeholder="@yourhandle"
                    class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition" />
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">Your Background <span class="text-[#7632c8]">*</span></label>
                <textarea v-model="form.bio" required rows="4" placeholder="A short bio: what you work on, your experience, what you're known for."
                  class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition resize-y"></textarea>
              </div>

              <div>
                <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">X / LinkedIn Link</label>
                <input v-model="form.social" type="url" placeholder="https://x.com/yourhandle"
                  class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition" />
              </div>
            </div>

            <!-- Your talk -->
            <div class="space-y-6 pt-8 border-t border-[#0d0918]/6">
              <p class="text-sm font-bold text-[#0d0918]">Your talk</p>

              <div>
                <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">Talk Title <span class="text-[#7632c8]">*</span></label>
                <input v-model="form.talkTitle" type="text" required placeholder="What's your talk called?"
                  class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition" />
              </div>

              <div>
                <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-2">What would you like to talk about? <span class="text-[#7632c8]">*</span></label>
                <textarea v-model="form.abstract" required rows="5" placeholder="A short abstract: the topic, key takeaways, who it's for."
                  class="w-full rounded-xl border border-[#0d0918]/12 bg-[#faf0e8]/50 px-4 py-3 text-sm text-[#0d0918] placeholder-[#0d0918]/30 focus:outline-none focus:ring-2 focus:ring-[#7632c8]/25 focus:border-[#7632c8] transition resize-y"></textarea>
              </div>

              <div>
                <label class="block text-xs font-bold tracking-widest uppercase text-[#0d0918]/45 mb-3">Preferred Format <span class="text-[#7632c8]">*</span></label>
                <div class="flex flex-wrap gap-3">
                  <label v-for="opt in FORMAT_OPTIONS" :key="opt"
                    class="inline-flex items-center gap-2 rounded-full border px-4 py-2 text-sm cursor-pointer transition"
                    :class="form.format.includes(opt) ? 'border-[#7632c8] bg-[#7632c8]/8 text-[#0d0918]' : 'border-[#0d0918]/12 text-[#0d0918]/70 hover:border-[#7632c8]/50'">
                    <input type="checkbox" :value="opt" v-model="form.format" class="accent-[#7632c8]" />
                    {{ opt }}
                  </label>
                </div>
                <p v-if="formatError" class="mt-2 text-xs text-[#c8366b]">Please pick at least one format.</p>
              </div>
            </div>

            <p v-if="status === 'error'" class="text-sm text-[#c8366b]">
              Something went wrong. Please try again, or <a :href="GOOGLE_FORM_VIEW" target="_blank" rel="noopener noreferrer" class="underline">fill in the form on Google Forms</a>.
            </p>

          </div>

          <!-- Footer -->
          <div class="border-t border-[#0d0918]/6 px-8 md:px-10 py-6 flex items-center justify-between gap-4 bg-[#faf0e8]/40">
            <p class="text-xs text-[#0d0918]/35">Fields marked <span class="text-[#7632c8]">*</span> are required.</p>
            <button
              type="submit"
              :disabled="status === 'sending'"
              class="inline-flex items-center gap-2 rounded-full text-sm font-semibold px-7 py-3 text-white transition hover:opacity-90 active:scale-95 disabled:opacity-60"
              style="background: linear-gradient(135deg, #7632c8 0%, #c8366b 100%); box-shadow: 0 4px 16px rgba(118,50,200,0.3)"
            >
              <i class="fa-solid" :class="status === 'sending' ? 'fa-spinner fa-spin' : 'fa-paper-plane'"></i>
              {{ status === 'sending' ? 'Submitting…' : 'Submit Application' }}
            </button>
          </div>
        </form>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="gradient-dark text-[#faf0e8] border-t border-[#faf0e8]/6 mt-4">
      <div class="max-w-7xl mx-auto px-6 py-10 flex flex-col md:flex-row items-center justify-between gap-6">
        <img :src="LogoLight" alt="ETHChiangMai" class="h-7 w-auto object-contain opacity-80" />
        <p class="text-xs text-[#faf0e8]/30">© 2026 ETHChiangMai. All rights reserved.</p>
        <div class="flex items-center gap-5 text-sm text-[#faf0e8]/55">
          <a href="https://t.me/ethchiangmai" target="_blank" rel="noopener noreferrer" class="hover:text-[#faf0e8] transition-colors">Telegram</a>
          <a href="mailto:info@ethchiangmai.com" class="hover:text-[#faf0e8] transition-colors">Email</a>
        </div>
      </div>
    </footer>

  </div>
</template>

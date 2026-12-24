<script lang="ts" setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { RouterLink } from 'vue-router'
import LogoLight from '@/assets/logo-long.svg'
import ImgLantern from '@/assets/小元素/无白边/灯笼元素3.webp'
import Floor1 from '@/assets/venue/floor-1f.webp'
import Floor2 from '@/assets/venue/floor-2f.webp'
import Floor3 from '@/assets/venue/floor-3f.webp'

let prevTitle = ''

type Spot = { name: string; note: string; color: string }
type Building = { name: string; spots: Spot[] }
type Floor = { id: string; label: string; title: string; img: string; alt: string; buildings: Building[] }

const YELLOW = '#F5C04A'
const CORAL = '#FF8C7A'
const SKY = '#8FD3FF'
const MINT = '#6FD3B0'
const CREAM = '#FFF4E8'
const PINK = '#FFD6CC'

const floors: Floor[] = [
  {
    id: 'floor-1',
    label: '1F',
    title: 'Ground floor',
    img: Floor1,
    alt: 'Ground floor map of the Library, Co-working and Longevity buildings, with the hack lounge, check-in, sponsor booths and Longevity workshops marked',
    buildings: [
      {
        name: 'Co-working',
        spots: [
          { name: 'Check-in', note: 'Just inside the main entrance. Start here.', color: CORAL },
          { name: 'Sponsor booths', note: 'Front corner by the entrance', color: SKY },
          { name: 'Co-working & event space', note: 'With a TV in the event space', color: CREAM },
          { name: 'Kitchen', note: 'No entry', color: PINK },
        ],
      },
      {
        name: 'Library',
        spots: [
          { name: 'Hack lounge', note: 'Sofas & cushions to hack and chat, with a TV', color: YELLOW },
          { name: 'Podcast room', note: '', color: CREAM },
        ],
      },
      {
        name: 'Longevity',
        spots: [
          { name: 'Longevity workshops', note: 'Tables in each bay and a screen on the right-hand wall', color: MINT },
          { name: 'Interview corner', note: 'Lower left of the workshop space', color: CREAM },
        ],
      },
    ],
  },
  {
    id: 'floor-2',
    label: '2F',
    title: 'Second floor',
    img: Floor2,
    alt: 'Second floor map of the Library and Co-working buildings',
    buildings: [
      {
        name: 'Library',
        spots: [
          { name: 'Pop-up exhibition', note: '', color: CREAM },
          { name: 'Workshop & board games', note: '', color: CREAM },
          { name: 'Office', note: '', color: CREAM },
        ],
      },
      {
        name: 'Co-working',
        spots: [
          { name: 'Small meeting rooms', note: 'Two rooms', color: CREAM },
          { name: 'Phone booth', note: '', color: CREAM },
          { name: 'Office & storage', note: 'No entry', color: PINK },
        ],
      },
    ],
  },
  {
    id: 'floor-3',
    label: '3F',
    title: 'Third floor',
    img: Floor3,
    alt: 'Third floor map of the Library and Co-working buildings',
    buildings: [
      {
        name: 'Library',
        spots: [{ name: 'Exhibition', note: 'Tables & chairs in the right-hand room', color: CREAM }],
      },
      {
        name: 'Co-working',
        spots: [
          { name: 'Co-working', note: '', color: CREAM },
          { name: 'Meeting room', note: '', color: CREAM },
        ],
      },
    ],
  },
]

const active = ref('floor-1')
let observer: IntersectionObserver | null = null

function go(id: string) {
  const el = document.getElementById(id)
  if (!el) return
  const y = el.getBoundingClientRect().top + window.scrollY - 80
  window.scrollTo({ top: y, behavior: 'smooth' })
}

onMounted(() => {
  prevTitle = document.title
  document.title = 'Hackathon Venue Guide | ETHChiangmai 2026'
  observer = new IntersectionObserver(
    (entries) => {
      const first = entries.filter((e) => e.isIntersecting).sort((a, b) => a.boundingClientRect.top - b.boundingClientRect.top)[0]
      if (first) active.value = first.target.id
    },
    { rootMargin: '-100px 0px -55% 0px' },
  )
  floors.forEach((f) => {
    const el = document.getElementById(f.id)
    if (el) observer?.observe(el)
  })
})
onUnmounted(() => {
  document.title = prevTitle
  observer?.disconnect()
})
</script>

<template>
  <div class="min-h-screen bg-[#1A1238] text-[#FFF4E8]">
    <!-- NAV -->
    <header class="absolute top-0 left-0 right-0 z-50">
      <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <RouterLink to="/">
          <img :src="LogoLight" alt="ETHChiangmai" class="h-8 w-auto object-contain" />
        </RouterLink>
        <RouterLink
          to="/"
          class="inline-flex items-center gap-2 text-xs font-medium px-3 py-1.5 rounded-full border border-white/70 text-white hover:bg-white hover:text-[#0d0918] transition-colors"
        >
          <i class="fa-solid fa-arrow-left text-[10px]"></i> Back to Home
        </RouterLink>
      </div>
    </header>

    <!-- HERO -->
    <section class="relative overflow-hidden pt-24 pb-10 md:pt-28 md:pb-12 px-6">
      <img :src="ImgLantern" alt="" aria-hidden="true" class="lantern absolute top-16 right-[8%] w-16 md:w-24 opacity-90 pointer-events-none select-none" />
      <img :src="ImgLantern" alt="" aria-hidden="true" class="lantern lantern-2 absolute top-40 right-[24%] w-10 md:w-14 opacity-70 pointer-events-none select-none" />
      <div class="relative max-w-5xl mx-auto">
        <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 text-[#F5C04A]">✦ Hackathon Venue Guide</p>
        <h1 class="font-display text-4xl md:text-6xl leading-[1.05]">Find your way around 4Seas</h1>
        <p class="mt-4 max-w-2xl text-base text-[#FFF4E8]/70 leading-relaxed">
          ETHChiangmai &amp; Longevity Hackathon 2026 runs across three buildings: Library, Co-working and Longevity.
          Here is what you'll find on each floor.
        </p>
        <div class="mt-7 grid sm:grid-cols-3 gap-3 max-w-4xl">
          <div class="rounded-2xl bg-[#F5C04A] text-[#1A1238] px-4 py-3">
            <p class="text-[10px] tracking-[0.2em] uppercase font-bold opacity-70">Check-in · Dec 26</p>
            <p class="mt-1 font-semibold">08:00 – 12:00</p>
            <p class="text-xs mt-0.5">Co-working 1F, just inside the main entrance</p>
          </div>
          <div class="rounded-2xl bg-white/8 border border-white/12 px-4 py-3">
            <p class="text-[10px] tracking-[0.2em] uppercase text-[#FFF4E8]/50 font-bold">Venue</p>
            <p class="mt-1 font-semibold">4Seas Coworking, Nimman</p>
            <a href="https://maps.google.com/?q=4Seas+Nimman+Chiang+Mai" target="_blank" rel="noopener noreferrer" class="text-xs text-[#F5C04A] hover:underline">View on map →</a>
          </div>
          <div class="rounded-2xl bg-white/8 border border-white/12 px-4 py-3">
            <p class="text-[10px] tracking-[0.2em] uppercase text-[#FFF4E8]/50 font-bold">Questions?</p>
            <p class="mt-1 font-semibold">@ETHChiangmaiHackathon</p>
            <a href="https://t.me/ETHChiangmaiHackathon" target="_blank" rel="noopener noreferrer" class="text-xs text-[#F5C04A] hover:underline">Telegram →</a>
          </div>
        </div>
      </div>
    </section>

    <!-- FLOOR TABS -->
    <nav class="sticky top-0 z-40 bg-[#1A1238]/90 backdrop-blur border-b border-white/10" aria-label="Floors">
      <div class="max-w-5xl mx-auto px-6 flex items-center gap-2 py-3">
        <button
          v-for="f in floors"
          :key="f.id"
          type="button"
          class="shrink-0 px-5 py-2 rounded-full text-sm font-bold transition-colors cursor-pointer"
          :class="active === f.id ? 'bg-[#F5C04A] text-[#1A1238]' : 'text-[#FFF4E8]/70 hover:text-white hover:bg-white/10'"
          :aria-current="active === f.id ? 'true' : undefined"
          @click="go(f.id)"
        >
          {{ f.label }}
        </button>
        <a
          href="/venue-guide.pdf"
          download
          class="ml-auto inline-flex items-center gap-2 text-xs font-semibold px-3 py-2 rounded-full border border-white/30 hover:bg-white hover:text-[#1A1238] transition-colors"
        >
          <i class="fa-solid fa-file-arrow-down"></i> <span class="hidden sm:inline">Download</span> PDF
        </a>
      </div>
    </nav>

    <!-- FLOORS -->
    <main class="max-w-5xl mx-auto px-6 pb-20">
      <section v-for="f in floors" :id="f.id" :key="f.id" class="pt-12 md:pt-16">
        <div class="flex items-end gap-4 mb-6">
          <p class="font-display font-bold text-6xl md:text-7xl leading-none text-[#F5C04A]">{{ f.label }}</p>
          <h2 class="font-display text-2xl md:text-3xl pb-1">{{ f.title }}</h2>
        </div>
        <div class="grid md:grid-cols-[minmax(0,1.35fr)_minmax(0,1fr)] gap-6 items-start">
          <a
            :href="f.img"
            target="_blank"
            rel="noopener noreferrer"
            class="group relative block rounded-3xl bg-[#140D2E] border border-white/10 p-3 md:p-4 overflow-hidden"
          >
            <img :src="f.img" :alt="f.alt" class="w-full h-auto max-h-[80vh] object-contain mx-auto" loading="lazy" />
            <span class="absolute bottom-4 right-4 inline-flex items-center gap-1.5 rounded-full bg-[#1A1238]/85 px-3 py-1.5 text-xs font-semibold text-[#FFF4E8] group-hover:bg-[#F5C04A] group-hover:text-[#1A1238] transition-colors">
              <i class="fa-solid fa-magnifying-glass-plus"></i> Open full size
            </span>
          </a>
          <div class="flex flex-col gap-4">
            <div v-for="b in f.buildings" :key="b.name" class="rounded-3xl bg-[#2A1D57] border border-[#4E3C8C] p-5">
              <p class="text-xs font-extrabold tracking-[0.16em] uppercase text-[#F5C04A] mb-3">{{ b.name }}</p>
              <ul class="flex flex-col gap-3">
                <li v-for="s in b.spots" :key="s.name" class="flex gap-3">
                  <span class="mt-1 h-4 w-4 shrink-0 rounded-[5px] border border-[#7A64C4]" :style="{ background: s.color }" aria-hidden="true"></span>
                  <span>
                    <span class="block font-semibold">{{ s.name }}</span>
                    <span v-if="s.note" class="block text-sm text-[#D6C9F0]">{{ s.note }}</span>
                  </span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- MAP KEY -->
      <section class="mt-14 rounded-3xl bg-[#2A1D57] border border-[#4E3C8C] p-6">
        <p class="text-xs font-extrabold tracking-[0.16em] uppercase text-[#B9A2F0] mb-4">Map key</p>
        <ul class="flex flex-wrap gap-x-6 gap-y-3 text-sm text-[#D6C9F0]">
          <li class="flex items-center gap-2"><span class="h-4 w-4 rounded-[5px] border border-[#7A64C4] bg-[#FFF8F1]"></span>Open floor</li>
          <li class="flex items-center gap-2"><span class="h-4 w-4 rounded-[5px] border border-[#7A64C4] bg-[#C4B6E4]"></span>Tables &amp; chairs</li>
          <li class="flex items-center gap-2"><span class="h-4 w-4 rounded-[5px] border border-[#7A64C4] bg-[#FFD6CC]"></span>No entry</li>
          <li class="flex items-center gap-2"><span class="h-4 w-4 rounded-[5px] border border-[#7A64C4] bg-[#CDDCF5]"></span>WC</li>
          <li class="flex items-center gap-2"><span class="h-4 w-4 rounded-[5px] border border-[#7A64C4] bg-[#8FD3FF]"></span>Sponsor booths</li>
        </ul>
      </section>
    </main>
  </div>
</template>

<style scoped>
@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-14px);
  }
}
.lantern {
  animation: float 6s ease-in-out infinite;
}
.lantern-2 {
  animation-duration: 7.5s;
  animation-delay: 1s;
}
@media (prefers-reduced-motion: reduce) {
  .lantern {
    animation: none;
  }
}
</style>

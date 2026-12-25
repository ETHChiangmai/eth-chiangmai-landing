<script lang="ts" setup>
import TweetWall from '@/components/TweetWall.vue'
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { RouterLink } from 'vue-router'
import LogoDark from '@/assets/logo-figma.png'
import LogoLight from '@/assets/logo-long.svg'
import BgFull from '@/assets/bg-full.webp'
import ImgLantern from '@/assets/小元素/无白边/灯笼元素3.webp'
import ImgLotus1 from '@/assets/小元素/无白边/荷花元素1.png'
import ImgLotus2 from '@/assets/小元素/无白边/荷花元素2.png'
import StickerCensorship from '@/assets/sticker-censorship.png'
import StickerNode from '@/assets/sticker-node.png'
import StickerTalent from '@/assets/sticker-talent.png'
import StickerSynergy from '@/assets/sticker-synergy.png'
import ImgPermanentOutpost from '@/assets/permanent-outpost.png'
import ImgUnmatchedCostQuality from '@/assets/unmatched-cost-quality.png'
import ImgDeepLocalRoots from '@/assets/deep-local-roots.jpg'

import LogoEcfNetwork from '@/assets/partners/ecf-network.png'
import LogoHangzhou from '@/assets/partners/eth-hangzhou.png'
import LogoEthNS from '@/assets/partners/eth-ns.svg'
import LogoEthKL from '@/assets/partners/ethkl.png'
import LogoEthHubHK from '@/assets/partners/ethhub-hk.png'
import LogoEthTokyo from '@/assets/partners/ethtokyo.png'
import LogoEthTao from '@/assets/partners/ethtao.png'
import LogoEthPH from '@/assets/partners/ethph.png'
import LogoEthSingapore from '@/assets/partners/eth-singapore.png'
import LogoEthShenzhen from '@/assets/partners/eth-shenzhen.png'
import LogoZucity from '@/assets/partners/zucity.png'
import LogoZucityJapan from '@/assets/partners/zucity-japan.png'
import LogoZuitz from '@/assets/partners/zuitzerland.png'
import LogoGCC from '@/assets/partners/gcc.png'
import Logo4Seas from '@/assets/partners/4seas.png'
import LogoZuzalu from '@/assets/partners/zuzalu-emblem.png'
import LogoPeer from '@/assets/partners/peer.png'
import LogoSNZ from '@/assets/partners/snz.svg'
import LogoNear from '@/assets/partners/near.png'
import LogoKleros from '@/assets/partners/kleros.svg'
import LogoLogos from '@/assets/partners/logos.png'
import LogoDevfolio from '@/assets/partners/devfolio.png'
import LogoTangem from '@/assets/partners/tangem.png'
import LogoChiangMaiOriginal from '@/assets/partners/chiang-mai-original.png'
import LogoZenStrength from '@/assets/partners/zen-strength.png'
import LogoPreserve from '@/assets/partners/preserve.png'
import LogoPudgyPenguins from '@/assets/partners/pudgy-penguins.webp'
import LogoNico from '@/assets/partners/nico.webp'
import LogoOpenBuild from '@/assets/partners/openbuild.png'
import LogoTheMu from '@/assets/partners/the-mu.png'
import LogoSpiderPool from '@/assets/partners/spider-pool.png'
import LogoSocialLayer from '@/assets/partners/social-layer.png'
import LogoSnowmoon from '@/assets/partners/snowmoon.webp'
import LogoUncommons from '@/assets/partners/uncommons.png'
import LogoCoset from '@/assets/partners/coset.png'
import LogoKokio from '@/assets/partners/kokio.png'
import LogoFlyfi from '@/assets/partners/flyfi.svg'
import LogoZisk from '@/assets/partners/zisk.svg'
import LogoN8n from '@/assets/partners/n8n.svg'
import LogoSuby from '@/assets/partners/suby.png'
import LogoSpiderAI from '@/assets/partners/spiderai.png'
import IconX from '@/assets/social/social-twitter.svg'
import IconTelegram from '@/assets/social/social-telegram.svg'
import IconLinkedIn from '@/assets/social/social-linkedin.svg'
import ImgTeamZik from '@/assets/team-zik.png'
import ImgTeamTakShire from '@/assets/team-tak-shire.png'
import ImgTeamSherrie from '@/assets/team-sherrie.png'
import ImgTeamEmily from '@/assets/team-emily.png'
import ImgTeamTin from '@/assets/team-tin.png'
import ImgTeamSeher from '@/assets/team-yara.png'
import ImgTeamKhachirawut from '@/assets/team-khachirawut.png'
import ImgTeamGigi from '@/assets/team-gigi.png'
import ImgSpeakerAndrej from '@/assets/speakers/speaker-andrej-sanctuary.png'
import ImgSpeakerSachin from '@/assets/speakers/speaker-sachin.png'
import ImgSpeakerClement from '@/assets/speakers/speaker-clement.png'
import ImgSpeakerMichel from '@/assets/speakers/speaker-michel-bauwens.png'
import ImgSpeakerKoss from '@/assets/speakers/speaker-koss.jpg'
import ImgSpeakerJasonRyer from '@/assets/speakers/speaker-jason-ryer.png'
import ImgSpeakerRayNg from '@/assets/speakers/speaker-ray-ng.jpg'
import ImgSpeakerNathan from '@/assets/speakers/speaker-nathan.jpg'
import ImgSpeakerMhok from '@/assets/speakers/speaker-mhok.jpg'
import ImgSpeakerFey from '@/assets/speakers/speaker-fey.jpg'
import ImgSpeakerWillo from '@/assets/speakers/speaker-willo.jpg'
import ImgSpeakerMarvin from '@/assets/speakers/speaker-marvin.jpg'
import ImgSpeakerNat from '@/assets/speakers/speaker-nat.jpg'
import ImgSpeakerTin from '@/assets/speakers/speaker-tin.jpg'
import ImgSpeakerDev from '@/assets/speakers/speaker-dev.jpg'
import ImgSpeakerAunya from '@/assets/speakers/speaker-aunya.jpg'
import ImgSpeakerCha from '@/assets/speakers/speaker-cha.jpg'
import ImgSpeakerDebby from '@/assets/speakers/speaker-debby.jpg'
import ImgSpeakerJohn from '@/assets/speakers/speaker-john.jpg'
import ImgSpeakerAkand from '@/assets/speakers/speaker-akand-sitra.jpg'
import ImgSpeakerPradya from '@/assets/speakers/speaker-pradya.jpg'
import ImgSpeakerAyush from '@/assets/speakers/speaker-ayush.jpg'
import ImgSpeakerLeoLara from '@/assets/speakers/speaker-leo-lara.jpg'
import ImgSpeakerErwanG from '@/assets/speakers/speaker-erwan-g.jpg'
import ImgSpeakerChunjingYu from '@/assets/speakers/speaker-chunjing-yu.jpg'
import ImgLookbackVitalik from '@/assets/lookback-2025/01-vitalik.jpg'
import ImgLookbackVitalikCowork from '@/assets/lookback-2025/02-vitalik-cowork.jpg'
import ImgLookbackCommunity from '@/assets/lookback-2025/03-community-session.jpg'
import ImgLookbackSummitPanel from '@/assets/lookback-2025/04-summit-panel.jpg'
import ImgLookbackGroupBackdrop from '@/assets/lookback-2025/05-group-backdrop.jpg'
import ImgLookbackPermissionlessly from '@/assets/lookback-2025/06-permissionlessly-panel.jpg'
import ImgLookbackEcosystemPanel from '@/assets/lookback-2025/07-ecosystem-panel.jpg'
import ImgLookbackVitalikKeynote from '@/assets/lookback-2025/08-vitalik-keynote.jpg'
import ImgLookbackVitalikGroup from '@/assets/lookback-2025/09-vitalik-group.jpg'
import ImgLookbackStageRemote from '@/assets/lookback-2025/10-stage-vitalik-remote.jpg'
import ImgLookbackOpening from '@/assets/lookback-2025/11-opening-remarks.jpg'
import ImgLookbackEthphPanel from '@/assets/lookback-2025/12-ethph-panel.jpg'
import ImgLookbackHackathonWinners1 from '@/assets/lookback-2025/13-hackathon-winners-1.jpg'
import ImgLookbackHackathonWinners2 from '@/assets/lookback-2025/14-hackathon-winners-2.jpg'
import ImgLookbackHackathonWinners3 from '@/assets/lookback-2025/15-hackathon-winners-3.jpg'
import ImgLookbackHackathonWinners4 from '@/assets/lookback-2025/16-hackathon-winners-4.jpg'

const navScrolled = ref(false)
const menuOpen = ref(false)
const email = ref('')
const subscribeHoneypot = ref('')
const subscribed = ref(false)
const subscribePending = ref(false)
const subscribeError = ref('')
const carouselIndex = ref(0)
const carouselAnimating = ref(true)
const timelineRef = ref<HTMLElement | null>(null)
const lanternY = ref(0)
let carouselTimer: ReturnType<typeof setInterval> | null = null
let carouselLocked = false

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Schedule', href: '#schedule' },
  { label: 'CROPS', href: '#crops' },
  { label: 'Chiang Mai', href: '#chiangmai' },
  { label: 'Partners', href: '#partners' },
  { label: 'Travel', href: '/travel' },
  { label: 'Media', href: '/media' },
]

const lookbackSlides = [
  {
    url: ImgLookbackVitalik,
    alt: 'Vitalik Buterin at TogETHer Tuesdays with the Ethereum Cypherpunk',
    caption: 'TogETHer Tuesdays with the Ethereum Cypherpunk',
  },
  {
    url: ImgLookbackVitalikCowork,
    alt: 'Vitalik speaking with the community at co-work',
    caption: 'Community Session with Vitalik',
  },
  {
    url: ImgLookbackCommunity,
    alt: 'Builders gathered for a community session',
    caption: 'Builders in Session — Coliving Days',
  },
  {
    url: ImgLookbackSummitPanel,
    alt: 'Summit panel with Leo Lara and Zhou Qi',
    caption: 'ETHChiangmai Summit Panel',
  },
  {
    url: ImgLookbackGroupBackdrop,
    alt: 'Community group photo with Vitalik at the summit backdrop',
    caption: 'ETHChiangmai Summit 2025',
  },
  {
    url: ImgLookbackPermissionlessly,
    alt: 'Permissionlessly panel on stage',
    caption: 'Permissionlessly — Summit Stage',
  },
  {
    url: ImgLookbackEcosystemPanel,
    alt: 'Ecosystem panel with David Ben Kay, QZ, and Sanzhi',
    caption: 'Ecosystem Voices — Summit Panel',
  },
  {
    url: ImgLookbackVitalikKeynote,
    alt: 'Vitalik speaking in Make Ethereum Cypherpunk Again shirt',
    caption: 'Make Ethereum Cypherpunk Again',
  },
  {
    url: ImgLookbackVitalikGroup,
    alt: 'Vitalik and friends posing at ETHChiangmai',
    caption: 'With Friends — ETHChiangmai 2025',
  },
  {
    url: ImgLookbackStageRemote,
    alt: 'Main stage with Vitalik joining remotely',
    caption: 'Main Stage — Welcome to ETHChiangmai',
  },
  {
    url: ImgLookbackOpening,
    alt: 'Opening remarks at ETHChiangmai',
    caption: 'Opening Remarks',
  },
  {
    url: ImgLookbackEthphPanel,
    alt: 'ETH Philippine founding contributor on summit panel',
    caption: 'Regional Builders — Summit Panel',
  },
  {
    url: ImgLookbackHackathonWinners1,
    alt: 'ETHChiangmai hackathon winners posing with shaka signs',
    caption: 'Hackathon Winners',
  },
  {
    url: ImgLookbackHackathonWinners2,
    alt: 'ETHChiangmai hackathon winners group photo',
    caption: 'Hackathon Winners',
  },
  {
    url: ImgLookbackHackathonWinners3,
    alt: 'Hackathon winners with Localism and Future Light prize boards',
    caption: 'Hackathon Winners',
  },
  {
    url: ImgLookbackHackathonWinners4,
    alt: 'Hackathon 2nd prize winners on stage',
    caption: 'Hackathon Winners',
  },
]

const SLIDE_COUNT = lookbackSlides.length
const lookbackLoop = computed(() => [...lookbackSlides, ...lookbackSlides, ...lookbackSlides])
carouselIndex.value = SLIDE_COUNT

const timeline = [
  { period: 'Nov 1, 2026', event: 'Application Start', detail: '', multiDay: false, dotColor: '#DCA524' },
  { period: 'Nov 11, 2026', event: 'Opening / Coliving', detail: 'Unconference & Coliving begins', multiDay: false, dotColor: '#C8366B', link: { href: 'https://4seas.xyz/coliving', label: 'Coliving details' } },
  { period: 'Nov 14 – 15, 2026', event: 'Nomad Market Ⅰ', detail: '4Seas Nimman', multiDay: true, dotColor: '#7632C8', gradient: 'linear-gradient(180deg,#7632C8,#C8366B)', link: { href: '/nomad-market', label: 'Nomad Market' } },
  { period: 'Dec 16, 2026', event: 'Nomad Market Ⅱ', detail: '4Seas Nimman', multiDay: false, dotColor: '#C8366B', link: { href: '/nomad-market', label: 'Nomad Market' } },
  { period: 'Dec 26 – 27, 2026', event: 'Hackathon', detail: '12,000 USDT prize pool', multiDay: true, dotColor: '#F0A030', gradient: 'linear-gradient(180deg,#F0A030,#C8366B)', link: { href: 'https://chiangmai.devfolio.co/overview', label: 'Hackathon on Devfolio' } },
  { period: 'Dec 27, 2026', event: 'CROPS Summit', detail: 'Chiang Mai, Thailand', multiDay: false, dotColor: '#DCA524' },
]

const speakers = [
  { name: 'Vitalik Buterin', role: 'Ethereum Co-Founder', tag: '', img: new URL('@/assets/speakers/speaker-vitalik.png', import.meta.url).href },
  { name: 'Michel Bauwens', role: 'Founder, P2P Foundation', tag: '', img: ImgSpeakerMichel, imgPosition: 'center 25%' },
  { name: '0xSachin', role: 'Co-founder of Peer', tag: '', img: ImgSpeakerSachin },
  { name: 'Andrej', role: 'Organizational Designer at Sanctuary', tag: '', img: ImgSpeakerAndrej },
  { name: 'Clément Lesaege', role: 'Co-Founder and CTO, Kleros', tag: '', img: ImgSpeakerClement },
  { name: 'Koss', role: 'ETHSwarm', tag: '', img: ImgSpeakerKoss },
  { name: 'Pradya Komanee', role: 'depa', tag: '', img: ImgSpeakerPradya },
  { name: 'Jason Ryer', role: 'Zen Strength', tag: '', img: ImgSpeakerJasonRyer },
  { name: 'Ray Ng', role: 'Alt Tab Capital', tag: '', img: ImgSpeakerRayNg },
  { name: 'Nathan', role: 'Psychotherapist', tag: '', img: ImgSpeakerNathan },
  { name: 'Nat', role: 'Pudgy Penguins APAC', tag: '', img: ImgSpeakerNat },
  { name: 'Tin', role: 'ETHPH', tag: '', img: ImgSpeakerTin },
  { name: 'Mhok', role: 'Team1 Chiangmai', tag: '', img: ImgSpeakerMhok },
  { name: 'Fey', role: 'AI Goddesses', tag: '', img: ImgSpeakerFey },
  { name: 'Willo', role: 'AI Goddesses', tag: '', img: ImgSpeakerWillo },
  { name: 'Dev', role: 'DigiCNX', tag: '', img: ImgSpeakerDev },
  { name: 'Aunya', role: 'Attika', tag: '', img: ImgSpeakerAunya },
  { name: 'Marvin', role: 'Yellow', tag: '', img: ImgSpeakerMarvin },
  { name: 'Cha', role: 'Chiang Mai Original', tag: '', img: ImgSpeakerCha },
  { name: 'Debby', role: 'Xenoria City', tag: '', img: ImgSpeakerDebby },
  { name: 'John', role: 'Alt Coliving', tag: '', img: ImgSpeakerJohn },
  { name: 'Akand Sitra', role: 'Hypernative', tag: '', img: ImgSpeakerAkand },
  { name: 'Ayush Bhadauria', role: 'ZisK', tag: '', img: ImgSpeakerAyush },
  { name: 'Leo Lara', role: 'Organizer, Invisible Garden / EthPadThai', tag: '', img: ImgSpeakerLeoLara },
  { name: 'Erwan G', role: 'Suby', tag: '', img: ImgSpeakerErwanG },
  { name: 'Chunjing Yu (十三维)', role: 'Ponscient / XiamenQkeer Health Technology', tag: '', img: ImgSpeakerChunjingYu },
  { name: 'TBA', role: 'Speaker', tag: 'Soon', img: '' },
]

const crops = [
  { abbr: 'CR', title: 'Censorship\nResistance', desc: 'Building systems that no authority can shut down. Code as the final frontier of free expression.', sticker: StickerCensorship, accentColor: '#C8366B' },
  { abbr: 'O', title: 'Opensource\nand Free', desc: 'Open-source and free at the core. Every protocol, every tool — transparent, accessible, and forever forkable.', sticker: StickerNode, accentColor: '#7632C8' },
  { abbr: 'P', title: 'Privacy', desc: 'Your data, your business. Build systems that protect identity, communications, and on-chain activity from surveillance.', sticker: StickerTalent, accentColor: '#DCA524' },
  { abbr: 'S', title: 'Security', desc: 'Harden the stack. Users should transact, store, and build without compromise — security as a default, not an afterthought.', sticker: StickerSynergy, accentColor: '#C2A8E0' },
]

const whyItems = [
  {
    url: ImgPermanentOutpost,
    alt: 'Zuzalu Library Chiang Mai',
    title: 'A Permanent Outpost',
    descHtml: `Chiang Mai is not just a backdrop — it's the world's most established <a href="https://www.4seas.xyz" target="_blank" rel="noopener noreferrer" class="text-[#4a1a7e] font-semibold hover:underline underline-offset-2">long-term Ethereum outpost</a>. The community never fully left.`,
  },
  {
    url: ImgUnmatchedCostQuality,
    alt: '4SEAS coworking space',
    title: 'Unmatched Cost & Quality',
    desc: 'World-class infrastructure at a fraction of the cost. Fast fiber, great food, affordable coliving, and a city that knows how to host.',
  },
  {
    url: ImgDeepLocalRoots,
    alt: 'Wat Phra That Doi Suthep, Chiang Mai',
    title: 'Deep Local Roots',
    desc: "Four years of relationships with local venues, vendors, and neighbors. ETHChiangMai gives back to the city that gives us so much.",
  },
]

const majorPartners: Array<{ name: string; logo: string; url?: string; scale?: number; bg?: string }> = [
  { name: '4Seas', logo: Logo4Seas, url: 'https://4seas.xyz' },
  { name: 'Zuzalu', logo: LogoZuzalu, scale: 0.8 },
  { name: 'GCC', logo: LogoGCC, url: 'https://gccofficial.org', scale: 0.75 },
  { name: 'ETH TAO', logo: LogoEthTao },
]

const paymentPartner = { name: 'Peer', logo: LogoPeer, url: 'https://peer.xyz' }

const supportingPartners: Array<{ name: string; logo: string; url?: string; scale?: number; bg?: string }> = [
  { name: 'Kleros', logo: LogoKleros, url: 'https://kleros.io' },
  { name: 'Suby', logo: LogoSuby },
  { name: 'SpiderAI', logo: LogoSpiderAI },
]

const communityPartners: Array<{ name: string; logo: string; scale?: number }> = [
  { name: 'Zucity', logo: LogoZucity },
  { name: 'ECF Network', logo: LogoEcfNetwork },
  { name: 'Logos', logo: LogoLogos },
  { name: 'Devfolio', logo: LogoDevfolio },
  { name: 'Zuitzerland', logo: LogoZuitz },
  { name: 'SNZ', logo: LogoSNZ, scale: 0.65 },
  { name: 'NEAR', logo: LogoNear },
  { name: 'Tangem', logo: LogoTangem, scale: 0.6 },
  { name: 'ZuCity Japan', logo: LogoZucityJapan },
  { name: 'ETH Hangzhou', logo: LogoHangzhou },
  { name: 'ETH PH', logo: LogoEthPH, scale: 0.8 },
  { name: 'ETH NS', logo: LogoEthNS },
  { name: 'ETHKL', logo: LogoEthKL },
  { name: 'ETH Hub HK', logo: LogoEthHubHK },
  { name: 'ETH Tokyo', logo: LogoEthTokyo },
  { name: 'ETH Singapore', logo: LogoEthSingapore },
  { name: 'ETH Shenzhen', logo: LogoEthShenzhen },
  { name: 'Chiang Mai Original', logo: LogoChiangMaiOriginal, scale: 0.85 },
  { name: 'Zen Strength', logo: LogoZenStrength, scale: 0.8 },
  { name: 'Preserve Integrative Mental Health', logo: LogoPreserve },
  { name: 'Pudgy Penguins', logo: LogoPudgyPenguins },
  { name: 'Nico', logo: LogoNico, scale: 0.9 },
  { name: 'OpenBuild', logo: LogoOpenBuild },
  { name: 'The Mu', logo: LogoTheMu },
  { name: 'Spider Pool', logo: LogoSpiderPool },
  { name: 'Social Layer', logo: LogoSocialLayer },
  { name: 'SNOWMOON', logo: LogoSnowmoon },
  { name: 'Uncommons', logo: LogoUncommons },
  { name: 'Coset', logo: LogoCoset },
  { name: 'Kokio', logo: LogoKokio },
  { name: 'Flyfi', logo: LogoFlyfi },
  { name: 'ZisK', logo: LogoZisk },
  { name: 'n8n', logo: LogoN8n },
]

const team: Array<{
  name: string
  role: string
  img: string
  imgPosition?: string
  x: string
  telegram: string
  linkedin: string
}> = [
  {
    name: 'Sherrie',
    role: 'Core Contributor of ETHChiangmai, Business Development and Operations Lead',
    img: ImgTeamSherrie,
    x: '',
    telegram: '',
    linkedin: '',
  },
  {
    name: 'Zik',
    role: 'Core Contributor of 4Seas, Main organizer of ETHChiangmai',
    img: ImgTeamZik,
    x: 'https://x.com/muziknozik',
    telegram: 'https://t.me/muziknozik',
    linkedin: '',
  },
  {
    name: 'Tak Shire',
    role: 'Storyteller, producer, marketing lead in crypto',
    img: ImgTeamTakShire,
    x: 'https://x.com/tak_shire',
    telegram: 'https://t.me/takshire',
    linkedin: '',
  },
  {
    name: 'Emily',
    role: 'Core Contributor of ETHChiangmai',
    img: ImgTeamEmily,
    x: 'https://x.com/qijin_eth',
    telegram: 'https://t.me/qijinz',
    linkedin: '',
  },
  {
    name: 'Tin',
    role: 'BD Lead and Website',
    img: ImgTeamTin,
    x: 'https://x.com/0xdankiii',
    telegram: 'https://t.me/SuperDanki',
    linkedin: '',
  },
  {
    name: 'Seher',
    role: 'Marketing',
    img: ImgTeamSeher,
    x: '',
    telegram: '',
    linkedin: 'https://www.linkedin.com/in/seher-deng-b959a442a/',
  },
  {
    name: 'Atom',
    role: 'Contributor of ETHChiangmai',
    img: ImgTeamKhachirawut,
    x: '',
    telegram: '',
    linkedin: '',
  },
  {
    name: 'Gigi',
    role: 'Contributor of ETHChiangmai',
    img: ImgTeamGigi,
    imgPosition: 'center 18%',
    x: '',
    telegram: '',
    linkedin: '',
  },
]

function onScroll() {
  navScrolled.value = window.scrollY > 80
  if (!timelineRef.value) return
  const rect = timelineRef.value.getBoundingClientRect()
  const viewH = window.innerHeight || 1
  // Float lanterns upward as the section scrolls through the viewport
  const progress = (viewH - rect.top) / (viewH + rect.height)
  lanternY.value = Math.max(-180, Math.min(120, (0.5 - progress) * 280))
}

async function jumpCarousel(to: number) {
  carouselAnimating.value = false
  carouselIndex.value = to
  await nextTick()
  requestAnimationFrame(() => {
    carouselAnimating.value = true
    carouselLocked = false
  })
}

function prevSlide() {
  if (carouselLocked || !carouselAnimating.value) return
  carouselIndex.value -= 1
  if (carouselIndex.value < SLIDE_COUNT) {
    carouselLocked = true
    setTimeout(() => jumpCarousel(carouselIndex.value + SLIDE_COUNT), 500)
  }
}

function nextSlide() {
  if (carouselLocked || !carouselAnimating.value) return
  carouselIndex.value += 1
  if (carouselIndex.value >= SLIDE_COUNT * 2) {
    carouselLocked = true
    setTimeout(() => jumpCarousel(carouselIndex.value - SLIDE_COUNT), 500)
  }
}

function activeCaption(i: number) {
  return lookbackSlides[i % SLIDE_COUNT]?.caption ?? ''
}
function closeMenu() {
  menuOpen.value = false
}
const TEAM_INBOX = 'info@ethchiangmai.com'

async function postToSubscribeApi(value: string) {
  const endpoint = import.meta.env.VITE_SUBSCRIBE_URL || '/api/subscribe'
  const res = await fetch(endpoint, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/json',
    },
    body: JSON.stringify({ email: value }),
  })
  const contentType = res.headers.get('content-type') || ''
  if (!contentType.includes('application/json')) {
    throw new Error(`Subscribe failed (${res.status})`)
  }
  const data = (await res.json().catch(() => ({}))) as {
    ok?: boolean
    success?: boolean | string
  }
  const accepted = data.ok === true || data.success === true || data.success === 'true'
  if (!res.ok || !accepted) {
    throw new Error(`Subscribe failed (${res.status})`)
  }
}

async function notifyTeamInbox(value: string) {
  const res = await fetch(`https://formsubmit.co/ajax/${TEAM_INBOX}`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/json',
    },
    body: JSON.stringify({
      _subject: `ETHChiangmai new subscriber: ${value}`,
      _template: 'box',
      email: value,
      new_subscriber: value,
      message: `New subscriber: ${value}`,
    }),
  })
  const data = (await res.json().catch(() => ({}))) as { success?: boolean | string }
  const accepted = data.success === true || data.success === 'true'
  if (!res.ok || !accepted) {
    throw new Error('Team notify failed')
  }
}

function shouldNotifyTeamInbox() {
  const host = window.location.hostname
  return host !== 'localhost' && host !== '127.0.0.1'
}

async function onSubscribe(e: Event) {
  e.preventDefault()
  const value = email.value.trim()
  if (!value || subscribePending.value) return

  // Honeypot: bots that fill hidden fields get a fake success.
  if (subscribeHoneypot.value) {
    subscribed.value = true
    return
  }

  subscribePending.value = true
  subscribeError.value = ''
  try {
    const tasks = [postToSubscribeApi(value)]
    if (shouldNotifyTeamInbox()) tasks.push(notifyTeamInbox(value))
    await Promise.all(tasks)
    subscribed.value = true
  } catch {
    subscribeError.value = 'Something went wrong. Please try again in a moment.'
  } finally {
    subscribePending.value = false
  }
}

function startCarousel() {
  stopCarousel()
  carouselTimer = setInterval(() => nextSlide(), 4500)
}
function stopCarousel() {
  if (carouselTimer) {
    clearInterval(carouselTimer)
    carouselTimer = null
  }
}

onMounted(() => {
  const params = new URLSearchParams(window.location.search)
  if (params.get('subscribed') === '1') {
    subscribed.value = true
  }
  window.addEventListener('scroll', onScroll, { passive: true })
  onScroll()
  startCarousel()
})
onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
  stopCarousel()
})
</script>

<template>
  <div class="text-[#0d0918] overflow-x-hidden bg-[#faf0e8]">

    <!-- NAV -->
    <header
      class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
      :class="navScrolled ? 'bg-[#faf0e8]/95 backdrop-blur-md shadow-sm' : 'bg-transparent'"
    >
      <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#about">
          <img
            :src="navScrolled ? LogoDark : LogoLight"
            alt="ETHChiangmai"
            class="h-8 w-auto object-contain transition-opacity duration-300"
          />
        </a>
        <nav class="hidden md:flex items-center gap-8">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="text-sm font-medium transition-colors"
            :class="navScrolled ? 'text-[#0d0918]/60 hover:text-[#0d0918]' : 'text-white/75 hover:text-white'"
          >{{ link.label }}</a>
        </nav>
        <div class="hidden md:flex items-center gap-3 shrink-0">
          <RouterLink
            to="/2025"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center text-xs font-medium px-3 py-1.5 rounded-full border transition-colors"
            :class="navScrolled
              ? 'border-[#0d0918]/25 text-[#0d0918] hover:bg-[#0d0918] hover:text-white'
              : 'border-white/50 text-white hover:bg-white hover:text-[#0d0918]'"
          >
            2025 Edition
          </RouterLink>
          <RouterLink
            to="/participate"
            class="inline-flex items-center text-sm font-semibold px-4 py-1.5 rounded-full text-white gradient-primary hover:opacity-90"
          >Participate →</RouterLink>
        </div>
        <button class="md:hidden flex flex-col gap-1.5 p-1" aria-label="Toggle menu" @click="menuOpen = !menuOpen">
          <span
            class="w-6 h-0.5 block transition-all"
            :class="[
              navScrolled ? 'bg-[#0d0918]' : 'bg-white',
              menuOpen ? 'rotate-45 translate-y-2' : '',
            ]"
          />
          <span
            class="w-6 h-0.5 block transition-all"
            :class="[
              navScrolled ? 'bg-[#0d0918]' : 'bg-white',
              menuOpen ? 'opacity-0' : '',
            ]"
          />
          <span
            class="w-5 h-0.5 block transition-all"
            :class="[
              navScrolled ? 'bg-[#0d0918]' : 'bg-white',
              menuOpen ? '-rotate-45 -translate-y-2' : '',
            ]"
          />
        </button>
      </div>
      <div v-if="menuOpen" class="md:hidden bg-[#faf0e8]/98 backdrop-blur-md border-t border-[#0d0918]/8 px-6 py-6 flex flex-col gap-5">
        <a v-for="link in navLinks" :key="link.href" :href="link.href"
          class="text-base font-medium text-[#0d0918]/70 hover:text-[#0d0918]" @click="closeMenu">{{ link.label }}</a>
        <div class="mt-2 flex gap-3">
          <RouterLink to="/2025" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center text-[#0d0918] text-sm font-semibold px-5 py-3 rounded-full border border-[#0d0918]/20" @click="closeMenu">2025 Edition</RouterLink>
          <RouterLink to="/participate" class="flex-1 inline-flex items-center justify-center text-white text-sm font-semibold px-5 py-3 rounded-full gradient-primary" @click="closeMenu">Participate →</RouterLink>
        </div>
      </div>
    </header>

    <!-- HERO -->
    <section id="about" class="relative min-h-screen flex items-center justify-center overflow-hidden bg-[#0d0918]">
      <img
        :src="BgFull"
        alt=""
        aria-hidden="true"
        fetchpriority="high"
        decoding="async"
        class="absolute inset-0 w-full h-full object-cover object-[center_15%] pointer-events-none select-none"
      />
      <div class="absolute inset-0 bg-gradient-to-t from-[#FAF0E8] via-[#FAF0E8]/25 to-transparent pointer-events-none" />
      <img :src="ImgLantern" alt="" aria-hidden="true" loading="lazy" decoding="async"
        class="absolute top-20 right-[7%] w-28 md:w-40 pointer-events-none select-none lantern-multiply"
        style="animation: float 7s ease-in-out infinite" />
      <img :src="ImgLantern" alt="" aria-hidden="true" loading="lazy" decoding="async"
        class="absolute top-44 right-[23%] w-20 md:w-28 pointer-events-none select-none lantern-multiply"
        style="opacity: 0.65; animation: float-slow 9s ease-in-out infinite 2s" />
      <div class="relative z-10 max-w-7xl mx-auto px-6 pt-28 pb-32 w-full flex justify-center">
        <div class="max-w-3xl text-center flex flex-col items-center">
          <p class="text-xl font-bold tracking-[0.22em] uppercase mb-4 gradient-text">✦ ETHChiangMai 2026</p>
          <h1 class="font-hero text-[2.5rem] md:text-[3rem] lg:text-[3.35rem] leading-[1.1] mb-6 uppercase" style="color: #3d2e28">
            The Non-Negotiables<br />of Ethereum
          </h1>
          <p class="text-base md:text-lg text-[#0d0918]/65 mb-4 leading-relaxed max-w-lg">
            A multi-month gathering in Chiang Mai for builders who hold Ethereum's core values — censorship resistance, opensource and free, privacy, and security — as non-negotiable.
          </p>
          <p class="text-xs mb-8 inline-flex items-center gap-1.5 uppercase tracking-widest" style="color: #c8650a"><i class="fa-solid fa-location-dot"></i> 4Seas Nimman, Chiang Mai</p>
          <div class="flex flex-wrap justify-center gap-2.5">
            <a href="https://4seas.xyz/coliving" target="_blank" rel="noopener noreferrer" class="hero-btn hero-btn-coliving"><i class="fa-solid fa-house text-[10px]"></i> Co-living</a>
            <RouterLink to="/nomad-market" class="hero-btn hero-btn-market"><i class="fa-solid fa-store text-[10px]"></i> Nomad Market</RouterLink>
            <a href="https://chiangmai.devfolio.co/overview" target="_blank" rel="noopener noreferrer" class="hero-btn hero-btn-hackathon"><i class="fa-solid fa-code text-[10px]"></i> Hackathon</a>
            <RouterLink to="/hackathon/venue" class="hero-btn hero-btn-venue"><i class="fa-solid fa-map-location-dot text-[10px]"></i> Venue Map</RouterLink>
            <RouterLink to="/participate" class="hero-btn hero-btn-participate">Participate →</RouterLink>
          </div>
        </div>
      </div>
    </section>

    <!-- LOOK BACK -->
    <section class="py-16 overflow-hidden" style="background: #F5EBE0">
      <div class="max-w-7xl mx-auto px-6 mb-10">
        <p class="text-xs font-bold tracking-[0.22em] uppercase mb-2 gradient-text-cool inline-block">A Look Back</p>
        <h2 class="font-display text-3xl md:text-4xl text-[#0d0918]">ETHChiangmai 2025</h2>
      </div>
      <div
        class="relative overflow-hidden"
        @mouseenter="stopCarousel"
        @mouseleave="startCarousel"
      >
        <div
          class="flex gap-4 ease-out"
          :class="carouselAnimating ? 'transition-transform duration-500' : ''"
          :style="{ transform: `translateX(calc(12vw - ${carouselIndex} * (76vw + 16px)))` }"
        >
          <div
            v-for="(slide, i) in lookbackLoop"
            :key="i"
            class="flex-shrink-0 relative rounded-2xl overflow-hidden"
            style="width: 76vw"
          >
            <img :src="slide.url" :alt="slide.alt" class="w-full h-56 md:h-[480px] object-cover" />
            <div
              class="absolute inset-0 transition-opacity duration-500"
              :style="{ background: '#0D0918', opacity: i === carouselIndex ? 0 : 0.45 }"
            />
            <p
              v-if="i === carouselIndex"
              class="absolute bottom-4 left-4 right-4 text-white text-sm font-medium"
            >{{ activeCaption(i) }}</p>
          </div>
        </div>
        <button class="carousel-btn left-[calc(12vw-22px)]" aria-label="Previous" @click="prevSlide">←</button>
        <button class="carousel-btn right-[calc(12vw-22px)]" aria-label="Next" @click="nextSlide">→</button>
      </div>
    </section>

    <!-- 2026 TWEETS -->
    <TweetWall />

    <!-- TIMELINE -->
    <section
      id="schedule"
      ref="timelineRef"
      class="relative overflow-hidden py-16 md:py-20"
      style="background: linear-gradient(180deg, #DCCEEF 0%, #E8D4E4 28%, #F5E8EE 55%, #FAF6F8 78%, #FFFFFF 100%)"
    >
      <img
        :src="ImgLantern"
        alt=""
        aria-hidden="true"
        class="absolute top-8 right-[5%] w-20 md:w-28 pointer-events-none hidden md:block opacity-55 lantern-multiply will-change-transform"
        :style="{ transform: `translate3d(0, ${lanternY * 1.15}px, 0)`, transition: 'transform 0.08s linear' }"
      />
      <img
        :src="ImgLantern"
        alt=""
        aria-hidden="true"
        class="absolute top-[28%] left-[3%] w-14 md:w-20 pointer-events-none hidden md:block opacity-40 lantern-multiply will-change-transform"
        :style="{ transform: `translate3d(0, ${lanternY * 0.7}px, 0)`, transition: 'transform 0.08s linear' }"
      />
      <img
        :src="ImgLantern"
        alt=""
        aria-hidden="true"
        class="absolute bottom-20 right-[18%] w-16 md:w-24 pointer-events-none hidden md:block opacity-45 lantern-multiply will-change-transform"
        :style="{ transform: `translate3d(0, ${lanternY * 0.95}px, 0)`, transition: 'transform 0.08s linear' }"
      />
      <img
        :src="ImgLantern"
        alt=""
        aria-hidden="true"
        class="absolute bottom-10 left-[6%] w-12 md:w-16 pointer-events-none hidden md:block opacity-35 lantern-multiply will-change-transform"
        :style="{ transform: `translate3d(0, ${lanternY * 1.35}px, 0)`, transition: 'transform 0.08s linear' }"
      />
      <div class="max-w-4xl mx-auto px-6 relative z-10">
        <div class="text-center mb-10 md:mb-12">
          <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 gradient-text-cool inline-block">✦ Save the Date</p>
          <h2 class="font-display text-4xl md:text-5xl text-[#0d0918]">2026 ETHChiangMai<br />Timeline</h2>
        </div>
        <div class="relative">
          <div class="absolute left-4 md:left-1/2 top-0 bottom-0 w-0.5 md:-translate-x-px hidden md:block"
            style="background: linear-gradient(180deg,#C2A8E088,#C8366B55,#FAF0E8AA)" />
          <div class="absolute left-4 top-0 bottom-0 w-0.5 md:hidden" style="background: linear-gradient(180deg,#C2A8E088,#C8366B44)" />
          <div class="space-y-3">
            <div v-for="(item, i) in timeline" :key="i"
              class="relative flex items-start"
              :class="[i % 2 === 0 ? 'md:flex-row' : 'md:flex-row-reverse', i > 0 ? 'md:!mt-[-2.75rem]' : '']">
              <div class="md:w-[calc(50%-1.5rem)] pl-12 md:pl-0" :class="i % 2 === 0 ? 'md:pr-10' : 'md:pl-10'">
                <div
                  class="rounded-2xl px-5 py-4 border timeline-card"
                  :style="{ '--timeline-accent': item.dotColor }"
                >
                  <p class="text-xs font-bold tracking-widest uppercase mb-1" :style="{ color: item.dotColor }">{{ item.period }}</p>
                  <h3 class="text-lg md:text-xl text-[#0d0918] mb-1 font-display">{{ item.event }}</h3>
                  <p v-if="item.detail" class="text-sm leading-relaxed text-[#0d0918]/50">{{ item.detail }}</p>
                  <span v-if="item.multiDay" class="inline-block mt-1.5 text-[9px] font-bold tracking-widest uppercase px-2 py-0.5 rounded-full"
                    :style="{ background: `${item.dotColor}18`, color: item.dotColor, border: `1px solid ${item.dotColor}30` }">multi-day</span>
                  <div v-if="item.link" class="mt-2">
                    <RouterLink v-if="item.link.href.startsWith('/')" :to="item.link.href"
                      class="timeline-link" :style="{ color: item.dotColor }">{{ item.link.label }} →</RouterLink>
                    <a v-else :href="item.link.href" target="_blank" rel="noopener noreferrer"
                      class="timeline-link" :style="{ color: item.dotColor }">{{ item.link.label }} ↗</a>
                  </div>
                </div>
              </div>
              <div class="hidden md:flex absolute left-1/2 -translate-x-1/2 z-10 items-center justify-center" :style="{ top: item.multiDay ? '1rem' : '1.5rem' }">
                <div v-if="item.multiDay" class="rounded-full border-2 border-white" :style="{ width: '14px', height: '52px', background: item.gradient, boxShadow: `0 0 10px ${item.dotColor}44` }" />
                <div v-else class="rounded-full border-2 border-white" :style="{ width: '14px', height: '14px', background: item.dotColor, boxShadow: `0 0 10px ${item.dotColor}66` }" />
              </div>
              <div class="md:hidden absolute left-4 -translate-x-1/2 z-10" :style="{ top: item.multiDay ? '0.75rem' : '1.25rem' }">
                <div v-if="item.multiDay" class="rounded-full border-2 border-white" :style="{ width: '12px', height: '36px', background: item.gradient }" />
                <div v-else class="rounded-full border-2 border-white" :style="{ width: '12px', height: '12px', background: item.dotColor }" />
              </div>
              <div class="hidden md:block md:w-[calc(50%-1.5rem)]" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SPEAKERS -->
    <section class="py-24 relative overflow-hidden bg-white">
      <img :src="ImgLotus1" alt="" aria-hidden="true" class="absolute -left-10 bottom-0 w-48 md:w-72 pointer-events-none opacity-15 lantern-multiply" />
      <img :src="ImgLotus2" alt="" aria-hidden="true" class="absolute -right-8 top-8 w-40 md:w-56 pointer-events-none opacity-12 lantern-multiply" />
      <div class="max-w-6xl mx-auto px-6 relative z-10">
        <div class="text-center mb-14">
          <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 text-[#0d0918]/45">✦ ETHChiangMai 2026</p>
          <h2 class="font-display text-4xl md:text-5xl text-[#0d0918]">Featured Speakers</h2>
          <p class="mt-4 text-sm text-[#0d0918]/60 max-w-md mx-auto">More announcements coming as we get closer to November.</p>
        </div>
        <div class="grid grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-3 lg:gap-4">
          <div v-for="(person, i) in speakers" :key="i" class="person-card">
            <div class="aspect-square relative" :class="!person.img || person.name === 'TBA' ? 'bg-[#0d0918]/5' : ''">
              <div v-if="!person.img || person.name === 'TBA'" class="w-full h-full flex items-center justify-center"><span class="text-4xl opacity-10">◇</span></div>
              <img v-else :src="person.img" :alt="person.name" class="w-full h-full object-cover" :style="person.imgPosition ? { objectPosition: person.imgPosition } : undefined" />
              <span v-if="person.tag" class="absolute top-2 right-2 text-[8px] font-bold tracking-widest uppercase px-2 py-0.5 rounded-full text-white" style="background: #C8366B">{{ person.tag }}</span>
            </div>
            <div class="p-2.5 sm:p-3">
              <p class="font-semibold text-[11px] sm:text-xs text-[#0d0918] font-display leading-tight">{{ person.name }}</p>
              <p class="text-[10px] sm:text-[11px] mt-0.5 text-[#0d0918]/50 leading-tight">{{ person.role }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CROPS -->
    <section id="crops" class="py-24 relative overflow-hidden gradient-dark">
      <img :src="ImgLotus1" alt="" aria-hidden="true" class="absolute left-4 bottom-4 w-40 md:w-56 pointer-events-none opacity-18" style="mix-blend-mode: screen" />
      <img :src="ImgLotus2" alt="" aria-hidden="true" class="absolute right-6 top-10 w-32 md:w-44 pointer-events-none opacity-12" style="mix-blend-mode: screen" />
      <div class="max-w-6xl mx-auto px-6 relative z-10">
        <div class="text-center mb-16">
          <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 crops-eyebrow inline-block">✦ Our Pillars</p>
          <h2 class="font-display text-4xl md:text-5xl text-[#faf0e8]">What Does CROPS<br />Stand For?</h2>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
          <div v-for="c in crops" :key="c.abbr"
            class="rounded-2xl p-7 relative overflow-hidden border group transition-all hover:scale-[1.02] crops-card">
            <div class="absolute -top-6 -left-6 w-24 h-24 rounded-full opacity-20 blur-2xl" :style="{ background: c.accentColor }" />
            <div class="flex items-start justify-between gap-3">
              <div class="flex-1 min-w-0">
                <div class="text-5xl mb-5 font-semibold font-display crops-abbr" :style="{ '--accent': c.accentColor }">{{ c.abbr }}</div>
                <h3 class="text-lg text-[#faf0e8] mb-3 whitespace-pre-line leading-tight font-display">{{ c.title }}</h3>
                <p class="text-sm leading-relaxed text-[#faf0e8]/50">{{ c.desc }}</p>
              </div>
              <div class="flex-shrink-0 w-20 h-20 rounded-xl flex items-center justify-center mt-1">
                <img :src="c.sticker" :alt="c.title" class="w-full h-full object-contain drop-shadow-lg" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- WHY Chiang Mai -->
    <section id="chiangmai" class="py-24 relative overflow-hidden bg-[#faf0e8]">
      <div class="max-w-7xl mx-auto px-6 relative z-10">
        <div class="text-center mb-16">
          <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 gradient-text inline-block">✦ The Venue</p>
          <h2 class="font-display text-4xl md:text-5xl text-[#0d0918]">Why Chiang Mai?</h2>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 md:gap-10">
          <div v-for="item in whyItems" :key="item.title" class="group">
            <div class="rounded-2xl overflow-hidden mb-6 aspect-[4/3] bg-[#c2a8e0]/20">
              <img :src="item.url" :alt="item.alt" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
            </div>
            <h3 class="text-xl text-[#0d0918] mb-3 font-display">{{ item.title }}</h3>
            <p class="text-sm leading-relaxed text-[#0d0918]/40" v-html="item.descHtml ?? item.desc"></p>
          </div>
        </div>
      </div>
      <div class="flex justify-center mt-16 relative z-10">
        <img :src="ImgLotus1" alt="" aria-hidden="true" class="w-40 md:w-52 lantern-multiply opacity-60" />
      </div>
    </section>

    <!-- PARTNERS -->
    <section id="partners" class="py-24 bg-white">
      <div class="max-w-5xl mx-auto px-6">
        <div class="text-center mb-16">
          <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 gradient-text-cool inline-block">✦ Supported By</p>
          <h2 class="font-display text-4xl md:text-5xl text-[#0d0918]">Major Sponsors</h2>
        </div>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <a v-for="p in majorPartners" :key="p.name"
            :href="p.url"
            target="_blank"
            rel="noopener noreferrer"
            class="aspect-[4/3] rounded-2xl flex items-center justify-center cursor-pointer transition-all hover:scale-105 border p-5 partner-tile-major"
            :style="p.bg ? { background: p.bg } : undefined"
            :title="p.name">
            <img
              v-if="p.logo"
              :src="p.logo"
              :alt="p.name"
              class="w-full h-full object-contain"
              :style="p.scale ? { transform: `scale(${p.scale})` } : undefined"
            />
          </a>
        </div>

        <!-- Official Payment Sponsor (own row; tile matches Major Sponsors size) -->
        <div class="mt-16">
          <div class="text-center mb-6">
            <p class="text-[10px] md:text-xs font-bold tracking-[0.22em] uppercase mb-3 gradient-text-cool inline-block">✦ Nomad Market Co-Host</p>
            <h2 class="font-display text-2xl md:text-3xl text-[#0d0918]">Official Payment Sponsor</h2>
          </div>
          <div class="flex justify-center">
            <a
              :href="paymentPartner.url"
              target="_blank"
              rel="noopener noreferrer"
              class="w-[calc((100%-1rem)/2)] md:w-[calc((100%-3rem)/4)] aspect-[4/3] overflow-hidden rounded-2xl flex items-center justify-center transition-all hover:scale-105 border p-5 partner-tile-major cursor-pointer"
              :title="paymentPartner.name">
              <img :src="paymentPartner.logo" :alt="paymentPartner.name" class="w-full h-full object-contain" />
            </a>
          </div>
        </div>

        <!-- Supporting Sponsors (own row; tiles match Major Sponsors size) -->
        <div class="mt-16 mb-12">
          <div class="text-center mb-6">
            <p class="text-[10px] md:text-xs font-bold tracking-[0.22em] uppercase mb-3 gradient-text-cool inline-block">✦ Backed By</p>
            <h2 class="font-display text-2xl md:text-3xl text-[#0d0918]">Supporting Sponsors</h2>
          </div>
          <div class="flex flex-wrap justify-center gap-4">
            <component :is="p.url ? 'a' : 'div'" v-for="p in supportingPartners" :key="p.name"
              :href="p.url"
              :target="p.url ? '_blank' : undefined"
              :rel="p.url ? 'noopener noreferrer' : undefined"
              class="w-[calc((100%-1rem)/2)] md:w-[calc((100%-3rem)/4)] aspect-[4/3] overflow-hidden rounded-2xl flex items-center justify-center transition-all hover:scale-105 border p-5 partner-tile-major"
              :class="p.url ? 'cursor-pointer' : ''"
              :style="p.bg ? { background: p.bg } : undefined"
              :title="p.name">
              <img
                :src="p.logo"
                :alt="p.name"
                class="w-full h-full object-contain"
                :style="p.scale ? { transform: `scale(${p.scale})` } : undefined"
              />
            </component>
          </div>
        </div>

        <!-- Community Partners -->
        <div class="text-center mb-10 mt-16">
          <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 gradient-text-cool inline-block">✦ Together With</p>
          <h2 class="font-display text-3xl md:text-4xl text-[#0d0918]">Community Partners</h2>
        </div>
        <div class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-5 gap-4 mb-16">
          <div v-for="p in communityPartners" :key="p.name"
            class="aspect-square rounded-2xl flex items-center justify-center cursor-pointer transition-all hover:scale-105 border p-3 partner-tile"
            :title="p.name">
            <img
              v-if="p.logo"
              :src="p.logo"
              :alt="p.name"
              class="w-full h-full object-contain"
              :style="p.scale ? { transform: `scale(${p.scale})` } : undefined"
            />
          </div>
        </div>

        <div class="text-center">
          <p class="text-sm mb-6 max-w-sm mx-auto leading-relaxed text-[#0d0918]/38">Want to support ETHChiangMai 2026? Reach out and become part of the ecosystem.</p>
          <div class="flex flex-wrap justify-center gap-4">
            <a href="https://t.me/ethchiangmai" target="_blank"
              class="inline-flex items-center gap-2 text-white text-sm font-semibold px-8 py-4 rounded-full hover:opacity-90 gradient-primary"
              style="box-shadow: 0 4px 24px #C8366B44">Become a Partner →</a>
            <a href="mailto:info@ethchiangmai.com"
              class="inline-flex items-center gap-2 text-sm font-semibold px-8 py-4 rounded-full border-2 border-[#0d0918]/20 text-[#0d0918] hover:border-[#0d0918]/40 transition-colors">Email Us</a>
          </div>
        </div>
      </div>
    </section>

    <!-- TEAM -->
    <section
      class="py-24 relative overflow-hidden"
      style="background: linear-gradient(145deg, #C2A8E0 0%, #D8E6F2 55%, #FAF0E8 100%)"
    >
      <img :src="ImgLotus1" alt="" aria-hidden="true" class="absolute -left-8 bottom-0 w-40 md:w-56 pointer-events-none opacity-20 lantern-multiply" />
      <img :src="ImgLotus2" alt="" aria-hidden="true" class="absolute -right-6 top-6 w-32 md:w-48 pointer-events-none opacity-15 lantern-multiply" />
      <div class="max-w-6xl mx-auto px-6 relative z-10">
        <div class="text-center mb-16">
          <p class="text-xs font-bold tracking-[0.22em] uppercase mb-3 gradient-text-cool inline-block">✦ The People</p>
          <h2 class="font-display text-4xl md:text-5xl text-[#0d0918]">Meet the Team</h2>
        </div>
        <div class="flex flex-wrap justify-center gap-5 max-w-4xl mx-auto">
          <div v-for="(person, i) in team" :key="i" class="person-card w-[calc(50%-0.625rem)] md:w-[calc(25%-0.9375rem)]">
            <div class="aspect-square relative" :class="!person.img || person.name === 'TBA' ? 'bg-[#0d0918]/5' : ''">
              <div v-if="!person.img || person.name === 'TBA'" class="w-full h-full flex items-center justify-center"><span class="text-4xl opacity-10">◇</span></div>
              <img v-else :src="person.img" :alt="person.name" class="w-full h-full object-cover" :style="person.imgPosition ? { objectPosition: person.imgPosition } : undefined" />
            </div>
            <div class="p-4">
              <p class="font-semibold text-sm text-[#0d0918] font-display">{{ person.name }}</p>
              <p class="text-xs mt-0.5 text-[#0d0918]/50">{{ person.role }}</p>
              <div class="flex items-center gap-2.5 mt-3">
                <a
                  v-if="person.x"
                  :href="person.x"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="team-social"
                  :aria-label="`${person.name} on X`"
                >
                  <img :src="IconX" alt="" class="w-3.5 h-3.5" />
                </a>
                <span v-else class="team-social team-social--muted" aria-hidden="true">
                  <img :src="IconX" alt="" class="w-3.5 h-3.5" />
                </span>
                <a
                  v-if="person.telegram"
                  :href="person.telegram"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="team-social"
                  :aria-label="`${person.name} on Telegram`"
                >
                  <img :src="IconTelegram" alt="" class="w-3.5 h-3.5" />
                </a>
                <span v-else class="team-social team-social--muted" aria-hidden="true">
                  <img :src="IconTelegram" alt="" class="w-3.5 h-3.5" />
                </span>
                <a
                  v-if="person.linkedin"
                  :href="person.linkedin"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="team-social"
                  :aria-label="`${person.name} on LinkedIn`"
                >
                  <img :src="IconLinkedIn" alt="" class="w-3.5 h-3.5" />
                </a>
                <span v-else class="team-social team-social--muted" aria-hidden="true">
                  <img :src="IconLinkedIn" alt="" class="w-3.5 h-3.5" />
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- NEWSLETTER -->
    <section id="newsletter" class="py-20 relative overflow-hidden bg-[#faf0e8]">
      <img
        :src="BgFull"
        alt=""
        aria-hidden="true"
        loading="lazy"
        decoding="async"
        class="absolute inset-0 w-full h-full object-cover object-[center_55%] pointer-events-none select-none"
      />
      <div class="absolute inset-0 bg-[#faf0e8]/55 pointer-events-none" />
      <img :src="ImgLantern" alt="" aria-hidden="true" loading="lazy" decoding="async"
        class="absolute right-6 top-1/2 -translate-y-1/2 w-40 md:w-56 pointer-events-none hidden md:block opacity-55 lantern-multiply"
        style="animation: float-slow 8s ease-in-out infinite" />
      <img :src="ImgLotus1" alt="" aria-hidden="true" loading="lazy" decoding="async"
        class="absolute left-6 top-1/2 -translate-y-1/2 w-32 md:w-44 pointer-events-none hidden md:block opacity-30 lantern-multiply" />
      <div class="max-w-xl mx-auto px-6 text-center relative z-10">
        <p class="text-xs font-bold tracking-[0.22em] uppercase mb-4 gradient-text-cool inline-block">✦ Stay in the Loop</p>
        <h2 class="font-display text-3xl md:text-4xl text-[#0d0918] mb-4">Get Updates on<br />ETHChiangMai 2026</h2>
        <p class="text-sm mb-8 leading-relaxed text-[#0d0918]/60">Be the first to know when applications open, event dates are confirmed, and partner announcements drop.</p>
        <div v-if="subscribed" class="rounded-2xl p-6 border border-[#0d0918]/10 bg-white/60 backdrop-blur-sm">
          <p class="text-[#0d0918] font-semibold mb-1">You're on the list! ✦</p>
          <p class="text-sm text-[#0d0918]/55">We'll be in touch before applications open.</p>
        </div>
        <form v-else class="relative flex flex-col gap-3" @submit="onSubscribe">
          <div class="flex flex-col sm:flex-row gap-3">
            <label class="sr-only" for="subscribe-email">Email</label>
            <input
              id="subscribe-email"
              v-model="email"
              type="email"
              required
              autocomplete="email"
              placeholder="your@email.com"
              :disabled="subscribePending"
              class="flex-1 px-5 py-3.5 rounded-full text-sm outline-none border border-[#0d0918]/15 bg-white/70 backdrop-blur-sm text-[#0d0918] placeholder:text-[#0d0918]/40 focus:border-[#c8366b]/50 transition-colors disabled:opacity-60"
            />
            <input
              v-model="subscribeHoneypot"
              type="text"
              tabindex="-1"
              autocomplete="off"
              aria-hidden="true"
              class="absolute -left-[9999px] h-0 w-0 overflow-hidden"
            />
            <button
              type="submit"
              :disabled="subscribePending"
              class="px-7 py-3.5 rounded-full text-sm font-semibold text-white whitespace-nowrap hover:opacity-90 gradient-primary disabled:opacity-60 disabled:cursor-not-allowed"
              style="box-shadow: 0 4px 20px #C8366B55"
            >{{ subscribePending ? 'Subscribing…' : 'Subscribe →' }}</button>
          </div>
          <p v-if="subscribeError" class="text-sm text-[#c8366b]">{{ subscribeError }}</p>
        </form>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="gradient-dark text-[#faf0e8] border-t border-[#faf0e8]/6">
      <div class="max-w-7xl mx-auto px-6 pt-16 pb-10">
        <div class="flex flex-col md:flex-row items-start justify-between gap-12 mb-12">
          <div class="max-w-xs">
            <div class="flex items-center gap-2 mb-4">
              <img :src="LogoLight" alt="ETHChiangMai" class="h-8 w-auto object-contain" />
            </div>
            <p class="text-sm leading-relaxed text-[#faf0e8]/45">A gathering for Ethereum builders who hold the core values non-negotiable. November – December, Chiang Mai.</p>
          </div>
          <div class="grid grid-cols-2 gap-12 sm:gap-16">
            <div>
              <p class="text-xs font-bold tracking-widest uppercase mb-4 text-[#faf0e8]/35">Links</p>
              <ul class="space-y-2 text-sm text-[#faf0e8]/55">
                <li><a href="#about" class="hover:text-[#faf0e8] transition-colors">About</a></li>
                <li><a href="#partners" class="hover:text-[#faf0e8] transition-colors">Partners</a></li>
                <li><a href="https://www.4seas.xyz" target="_blank" rel="noopener noreferrer" class="hover:text-[#faf0e8] transition-colors">4Seas</a></li>
                <li><a href="https://github.com/ETHChiangmai/Media-kit" target="_blank" rel="noopener noreferrer" class="hover:text-[#faf0e8] transition-colors">Media Kit</a></li>
              </ul>
            </div>
            <div>
              <p class="text-xs font-bold tracking-widest uppercase mb-4 text-[#faf0e8]/35">Contact</p>
              <ul class="space-y-2 text-sm text-[#faf0e8]/55">
                <li><a href="https://t.me/ethchiangmai" target="_blank" class="hover:text-[#faf0e8] transition-colors">Telegram</a></li>
                <li><a href="mailto:info@ethchiangmai.com" class="hover:text-[#faf0e8] transition-colors">Email</a></li>
                <li><a href="https://twitter.com/ethchiangmai" target="_blank" class="hover:text-[#faf0e8] transition-colors">Twitter / X</a></li>
              </ul>
            </div>
          </div>
        </div>
        <p class="text-xs text-[#faf0e8]/30 border-t border-[#faf0e8]/8 pt-8">© 2026 ETHChiangMai. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.lantern-multiply {
  mix-blend-mode: multiply;
  opacity: 0.85;
}
.hero-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  height: 2.25rem;
  padding: 0 1rem;
  border-radius: 0.375rem;
  color: white;
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.025em;
  background-size: 200% 100%;
  background-position: 0% 50%;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18);
  transition:
    background-position 0.45s ease,
    transform 0.2s ease,
    box-shadow 0.2s ease;
}
.hero-btn:hover {
  background-position: 100% 50%;
  transform: translateY(-1px);
}
.hero-btn:active {
  transform: translateY(0);
}
.hero-btn-coliving {
  background-image: linear-gradient(110deg, #f0a030 0%, #d9731a 50%, #c8366b 100%);
}
.hero-btn-coliving:hover {
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18), 0 6px 16px -6px #d9731aaa;
}
.hero-btn-market {
  background-image: linear-gradient(110deg, #e0457b 0%, #c8366b 50%, #7632c8 100%);
}
.hero-btn-market:hover {
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18), 0 6px 16px -6px #c8366baa;
}
.hero-btn-hackathon {
  background-image: linear-gradient(110deg, #dca524 0%, #f0a030 50%, #d9731a 100%);
}
.hero-btn-hackathon:hover {
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18), 0 6px 16px -6px #f0a030aa;
}
.hero-btn-venue {
  background-image: linear-gradient(110deg, #3f8fd9 0%, #4a6fd0 50%, #7632c8 100%);
}
.hero-btn-venue:hover {
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18), 0 6px 16px -6px #4a6fd0aa;
}
.hero-btn-participate {
  background-image: linear-gradient(110deg, #9b5ce0 0%, #7632c8 50%, #c8366b 100%);
}
.hero-btn-participate:hover {
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18), 0 6px 16px -6px #7632c8aa;
}
.carousel-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 10;
  width: 2.75rem;
  height: 2.75rem;
  border-radius: 9999px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 600;
  transition: transform 0.2s;
  background: rgba(13, 9, 24, 0.55);
  backdrop-filter: blur(8px);
}
.carousel-btn:hover { transform: translateY(-50%) scale(1.1); }
.timeline-link {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.02em;
  text-decoration: underline;
  text-decoration-color: transparent;
  text-underline-offset: 3px;
  transition: text-decoration-color 0.2s ease, opacity 0.2s ease;
  opacity: 0.85;
}
.timeline-link:hover {
  opacity: 1;
  text-decoration-color: currentColor;
}
.timeline-card {
  background: rgba(255, 255, 255, 0.78);
  backdrop-filter: blur(10px);
  border-color: rgba(13, 9, 24, 0.08);
  box-shadow: 0 6px 22px rgba(13, 9, 24, 0.06);
  cursor: default;
  transition:
    transform 0.28s ease,
    background 0.28s ease,
    border-color 0.28s ease,
    box-shadow 0.28s ease;
}
.timeline-card:hover {
  transform: translateY(-3px);
  background: rgba(255, 255, 255, 0.96);
  border-color: color-mix(in srgb, var(--timeline-accent, #C8366B) 35%, rgba(13, 9, 24, 0.08));
  box-shadow:
    0 12px 28px rgba(13, 9, 24, 0.08),
    0 0 0 1px color-mix(in srgb, var(--timeline-accent, #C8366B) 18%, transparent);
}
.person-card {
  border-radius: 1rem;
  overflow: hidden;
  border: 1px solid rgba(13, 9, 24, 0.08);
  background: rgba(255, 255, 255, 0.6);
  transition: transform 0.2s;
}
.person-card:hover { transform: scale(1.02); }
.person-card--dark {
  border-color: rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.05);
}
.team-social {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1.75rem;
  height: 1.75rem;
  border-radius: 9999px;
  background: rgba(13, 9, 24, 0.08);
  transition: background 0.2s, transform 0.2s;
}
.team-social img {
  filter: brightness(0);
  opacity: 0.65;
}
.team-social:hover {
  background: rgba(13, 9, 24, 0.16);
  transform: scale(1.08);
}
.team-social:hover img {
  opacity: 1;
}
.team-social--muted {
  opacity: 0.35;
  pointer-events: none;
}
.crops-card {
  background: rgba(255, 255, 255, 0.04);
  border-color: rgba(255, 255, 255, 0.07);
}
.crops-eyebrow {
  background: linear-gradient(90deg, #c8366b, #f0a030);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.crops-abbr {
  background: linear-gradient(135deg, var(--accent), #faf0e8);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.partner-tile {
  background: rgba(255, 255, 255, 0.85);
  border-color: rgba(13, 9, 24, 0.08);
  backdrop-filter: blur(8px);
}
.partner-tile-major {
  background: rgba(255, 255, 255, 0.95);
  border-color: rgba(13, 9, 24, 0.12);
  backdrop-filter: blur(8px);
  box-shadow: 0 4px 20px rgba(13, 9, 24, 0.06);
}
</style>

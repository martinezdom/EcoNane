<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useSiteData } from '@/composables/useSiteData'
import type { Appointment, AppointmentStatus, CollaboratorPack } from '@/types'
import {
  Calendar,
  Clock,
  User,
  Phone,
  Camera,
  Heart,
  Sparkles,
  Lock,
  LogOut,
  Plus,
  CheckCircle2,
  CalendarCheck,
  TrendingUp,
  MessageCircle,
  AlertCircle,
  ChevronLeft,
  ChevronRight,
  ShieldCheck,
  Eye,
  EyeOff,
  Edit2,
  Trash2
} from '@lucide/vue'

const router = useRouter()
const {
  appointments,
  collaboratorPacks,
  isCollaboratorLoggedIn,
  loginCollaborator,
  logoutCollaborator,
  getAvailableSlots,
  createAppointment,
  updateAppointment,
  deleteAppointment,
  bookingSettings
} = useSiteData()

// Auth State
const email = ref('')
const enteredPin = ref('')
const showPassword = ref(false)
const pinError = ref('')
const isLoading = ref(false)
const failedAttempts = ref(0)
const lockoutUntil = ref<number | null>(null)

async function handleLogin() {
  pinError.value = ''

  if (lockoutUntil.value && Date.now() < lockoutUntil.value) {
    const remainingSecs = Math.ceil((lockoutUntil.value - Date.now()) / 1000)
    pinError.value = `Demasiados intentos fallidos. Por seguridad, espera ${remainingSecs} segundos.`
    return
  }

  if (!email.value.trim()) {
    pinError.value = 'Por favor, introduce tu correo electrónico.'
    return
  }
  if (!enteredPin.value) {
    pinError.value = 'Por favor, introduce la contraseña de acceso.'
    return
  }

  isLoading.value = true
  try {
    const success = await loginCollaborator(enteredPin.value, email.value)
    isLoading.value = false

    if (success) {
      failedAttempts.value = 0
      lockoutUntil.value = null
      enteredPin.value = ''
    } else {
      failedAttempts.value++
      if (failedAttempts.value >= 5) {
        lockoutUntil.value = Date.now() + 2 * 60 * 1000
        pinError.value = 'Has superado el límite de intentos permitidos. Espera 2 minutos.'
      } else {
        pinError.value = 'Credenciales no válidas. Comprueba tu correo y contraseña.'
      }
    }
  } catch (err) {
    isLoading.value = false
    pinError.value = 'Error al verificar las credenciales.'
  }
}

function handleLogout() {
  logoutCollaborator()
}

// Active Tab
const activeTab = ref<'calendar' | 'sessions' | 'settlement'>('calendar')

// Date helpers (timezone-safe, without UTC shift)
function parseLocalDate(dateStr: string): Date {
  const parts = (dateStr || '').split('-').map(Number)
  const y = parts[0] || 2026
  const m = parts[1] || 1
  const d = parts[2] || 1
  return new Date(y, m - 1, d, 12, 0, 0)
}

function formatToIsoDate(d: Date): string {
  const y = d.getFullYear()
  const m = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${y}-${m}-${day}`
}

function formatDateSpanish(dateStr?: string): string {
  if (!dateStr) return ''
  const parts = dateStr.split('-')
  if (parts.length === 3) {
    const [y, m, d] = parts
    return `${d}/${m}/${y}`
  }
  return dateStr
}

function formatDateLongSpanish(dateStr?: string): string {
  if (!dateStr) return ''
  const d = parseLocalDate(dateStr)
  const formatted = d.toLocaleDateString('es-ES', {
    weekday: 'long',
    day: 'numeric',
    month: 'long',
    year: 'numeric'
  })
  return formatted.charAt(0).toUpperCase() + formatted.slice(1)
}

function getTodayIsoString(): string {
  return formatToIsoDate(new Date())
}

// Calendar Date Selection
const todayStr = getTodayIsoString()
const selectedDate = ref(todayStr)

// Filter Photo Sessions and Calendar Blocks for Penélope Photograph
function isPhotoRelated(appt: Appointment): boolean {
  const title = (appt.serviceTitle || '').toLowerCase()
  const notes = (appt.notes || '').toLowerCase()
  const client = (appt.clientName || '').toLowerCase()

  // Los días personales exclusivos de la clínica no son sesiones de fotos de Penélope
  if (title.includes('clínica') || title.includes('clinica') || title.includes('mireia')) {
    return false
  }

  return (
    title.includes('foto') ||
    title.includes('alquiler') ||
    title.includes('modelo') ||
    title.includes('publicidad') ||
    title.includes('bloqueo') ||
    title.includes('personal') ||
    title.includes('cumpleaños') ||
    notes.includes('bloqueo') ||
    notes.includes('personal') ||
    title.includes('cloe') ||
    title.includes('chloe') ||
    client.includes('cloe') ||
    client.includes('chloe') ||
    title.includes('noticia') ||
    title.includes('niño o niña') ||
    title.includes('conocerte') ||
    title.includes('momentos') ||
    notes.includes('penélope') ||
    notes.includes('colaborador') ||
    notes.includes('alquiler') ||
    notes.includes('modelo')
  )
}

const photoAppointments = computed(() => {
  return appointments.value
    .filter(isPhotoRelated)
    .sort((a, b) => (a.date + a.time).localeCompare(b.date + b.time))
})

function isMireiaNeeded(appt: Appointment): boolean {
  const title = (appt.serviceTitle || '').toLowerCase()
  const notes = (appt.notes || '').toLowerCase()
  const client = (appt.clientName || '').toLowerCase()
  if (
    title.includes('bloqueo') ||
    title.includes('personal') ||
    title.includes('cumpleaños') ||
    title.includes('alquiler') ||
    notes.includes('alquiler') ||
    title.includes('cloe') ||
    client.includes('cloe') ||
    title.includes('chloe') ||
    client.includes('chloe') ||
    title.includes('modelo') ||
    notes.includes('modelo') ||
    title.includes('publicidad') ||
    notes.includes('publicidad') ||
    (title.includes('fotos pack') || title.includes('solo fotos'))
  ) {
    return false
  }
  return true
}

// Appointments on the selected calendar date
const dayAppointments = computed(() => {
  return appointments.value
    .filter((a) => a.date === selectedDate.value && a.status !== 'cancelled')
    .sort((a, b) => a.time.localeCompare(b.time))
})

// Available slots for selected date
const daySlots = computed(() => {
  return getAvailableSlots(selectedDate.value, 45)
})

// Check if selected date is a Friday
const isFriday = computed(() => {
  if (!selectedDate.value) return false
  const dateObj = parseLocalDate(selectedDate.value)
  return dateObj.getDay() === 5
})

// Quick Date Navigation (supports backward AND forward smoothly)
function shiftDate(days: number) {
  const dateObj = parseLocalDate(selectedDate.value)
  dateObj.setDate(dateObj.getDate() + days)
  selectedDate.value = formatToIsoDate(dateObj)
}

function jumpToNextFriday() {
  const d = new Date()
  d.setHours(12, 0, 0, 0)
  const day = d.getDay()
  const diff = (5 - day + 7) % 7 || 7
  d.setDate(d.getDate() + diff)
  selectedDate.value = formatToIsoDate(d)
}

// ---------------------------------------------------------------------
// NEW BOOKING MODAL FOR PENÉLOPE
// ---------------------------------------------------------------------
const showNewBookingModal = ref(false)
const bookingForm = ref({
  clientName: '',
  clientPhone: '',
  clientEmail: '',
  gestationWeek: '',
  selectedPackId: collaboratorPacks.value[0]?.id || 'collab-1',
  date: selectedDate.value,
  time: '',
  notes: ''
})
const bookingError = ref('')
const bookingSuccess = ref<{ code: string; clientName: string; packTitle: string; date: string; time: string } | null>(null)

function openBookingModal(presetTime?: string) {
  bookingError.value = ''
  bookingSuccess.value = null
  bookingForm.value = {
    clientName: '',
    clientPhone: '',
    clientEmail: '',
    gestationWeek: '',
    selectedPackId: collaboratorPacks.value[1]?.id || collaboratorPacks.value[0]?.id || 'collab-1',
    date: selectedDate.value,
    time: presetTime || '',
    notes: 'Reserva agendada directamente por Penélope Photograph'
  }
  showNewBookingModal.value = true
}

// Available slots for the booking modal date
const modalDateSlots = computed(() => {
  return getAvailableSlots(bookingForm.value.date, 45)
})

async function submitCollaboratorBooking() {
  bookingError.value = ''
  if (!bookingForm.value.clientName.trim()) {
    bookingError.value = 'Indica el nombre de la mamá.'
    return
  }
  if (!bookingForm.value.clientPhone.trim()) {
    bookingError.value = 'Indica un teléfono de contacto.'
    return
  }
  if (!bookingForm.value.date) {
    bookingError.value = 'Selecciona la fecha.'
    return
  }
  if (!bookingForm.value.time) {
    bookingError.value = 'Selecciona una hora disponible.'
    return
  }

  let serviceTitle = ''
  let servicePrice = ''
  let serviceDuration = 50
  let packTitleForSuccess = ''

  if (bookingForm.value.selectedPackId === 'solo-fotos-alquiler' || bookingForm.value.selectedPackId === 'alquiler-local') {
    serviceTitle = 'Alquiler Local'
    servicePrice = '30€'
    serviceDuration = 60
    packTitleForSuccess = 'Alquiler Local (30€)'
  } else if (bookingForm.value.selectedPackId === 'fotos-pack') {
    serviceTitle = 'Sesión Fotos Pack'
    servicePrice = 'Fotos'
    serviceDuration = 60
    packTitleForSuccess = 'Sesión Fotos Pack'
  } else if (bookingForm.value.selectedPackId === 'solo-fotos-modelos' || bookingForm.value.selectedPackId === 'fotos-modelos') {
    serviceTitle = 'Sesión Fotos Modelos (Publicidad)'
    servicePrice = '0€'
    serviceDuration = 60
    packTitleForSuccess = 'Sesión Fotos Modelos (Publicidad)'
  } else if (bookingForm.value.selectedPackId.startsWith('bloqueo-')) {
    serviceTitle = bookingForm.value.selectedPackId === 'bloqueo-fotografa'
      ? 'Día Personal - Fotógrafa (Penélope)'
      : 'Día Personal - Clínica (Mireia)'
    servicePrice = '0€'
    serviceDuration = 60
    packTitleForSuccess = serviceTitle
    if (!bookingForm.value.clientName.trim()) {
      bookingForm.value.clientName = 'Día Personal (Bloqueado)'
    }
    if (!bookingForm.value.clientPhone.trim()) {
      bookingForm.value.clientPhone = '644189856'
    }
  } else {
    const pack = collaboratorPacks.value.find((p) => p.id === bookingForm.value.selectedPackId)
    if (!pack) {
      bookingError.value = 'Selecciona un pack o tipo de sesión válido.'
      return
    }
    serviceTitle = `[Eco+Foto] ${pack.title}`
    servicePrice = pack.price
    serviceDuration = 50
    packTitleForSuccess = pack.title
  }

  try {
    const newAppt = await createAppointment({
      clientName: bookingForm.value.clientName.trim(),
      clientPhone: bookingForm.value.clientPhone.trim(),
      clientEmail: bookingForm.value.clientEmail.trim(),
      gestationWeek: bookingForm.value.gestationWeek ? `Semana ${bookingForm.value.gestationWeek}` : '',
      serviceTitle,
      serviceDuration,
      servicePrice,
      date: bookingForm.value.date,
      time: bookingForm.value.time,
      notes: `[Reserva Fotografía - Penélope Photograph] ${bookingForm.value.notes.trim()}`
    })

    bookingSuccess.value = {
      code: newAppt.bookingCode,
      clientName: newAppt.clientName,
      packTitle: packTitleForSuccess,
      date: newAppt.date,
      time: newAppt.time
    }
  } catch (err: any) {
    bookingError.value = err?.message || 'Error al guardar la reserva.'
  }
}

// ---------------------------------------------------------------------
// MODAL: EDITAR / CANCELAR CITA DESDE AGENDA
// ---------------------------------------------------------------------
const showEditModal = ref(false)
const editingApptId = ref('')
const isSavingEdit = ref(false)
const editForm = ref({
  clientName: '',
  clientPhone: '',
  clientEmail: '',
  gestationWeek: '',
  selectedPackId: '',
  serviceTitle: '',
  servicePrice: '',
  date: '',
  time: '',
  notes: '',
  status: 'confirmed' as AppointmentStatus
})

function openEditModal(appt: Appointment) {
  editingApptId.value = appt.id
  let packId = 'alquiler-local'
  const titleLower = (appt.serviceTitle || '').toLowerCase()
  if (titleLower.includes('alquiler')) packId = 'alquiler-local'
  else if (titleLower.includes('pack')) packId = 'fotos-pack'
  else if (titleLower.includes('modelo')) packId = 'fotos-modelos'
  else if (titleLower.includes('bloqueo') || titleLower.includes('personal') || titleLower.includes('cumpleaños')) {
    packId = (titleLower.includes('fotografa') || titleLower.includes('fotógrafa') || titleLower.includes('penelope') || titleLower.includes('penélope'))
      ? 'bloqueo-fotografa'
      : 'bloqueo-mireia'
  } else {
    const cp = collaboratorPacks.value.find(p => titleLower.includes(p.title.toLowerCase()) || titleLower.includes(p.id))
    if (cp) packId = cp.id
  }

  editForm.value = {
    clientName: appt.clientName || '',
    clientPhone: appt.clientPhone || '',
    clientEmail: appt.clientEmail || '',
    gestationWeek: (appt.gestationWeek || '').replace(/semana\s*/i, ''),
    selectedPackId: packId,
    serviceTitle: appt.serviceTitle || '',
    servicePrice: appt.servicePrice || '',
    date: appt.date || '',
    time: appt.time || '',
    notes: appt.notes || '',
    status: appt.status || 'confirmed'
  }
  showEditModal.value = true
}

async function handleSaveEdit() {
  if (!editForm.value.clientName.trim() || !editForm.value.clientPhone.trim()) {
    alert('Por favor indica al menos nombre y teléfono.')
    return
  }

  let serviceTitle = editForm.value.serviceTitle
  let servicePrice = editForm.value.servicePrice

  if (editForm.value.selectedPackId === 'solo-fotos-alquiler' || editForm.value.selectedPackId === 'alquiler-local') {
    serviceTitle = 'Alquiler Local'
    servicePrice = '30€'
  } else if (editForm.value.selectedPackId === 'fotos-pack') {
    serviceTitle = 'Sesión Fotos Pack'
    servicePrice = 'Fotos'
  } else if (editForm.value.selectedPackId === 'solo-fotos-modelos' || editForm.value.selectedPackId === 'fotos-modelos') {
    serviceTitle = 'Sesión Fotos Modelos (Publicidad)'
    servicePrice = '0€'
  } else if (editForm.value.selectedPackId.startsWith('bloqueo-')) {
    serviceTitle = editForm.value.selectedPackId === 'bloqueo-fotografa'
      ? 'Día Personal - Fotógrafa (Penélope)'
      : 'Día Personal - Clínica (Mireia)'
    servicePrice = '0€'
  } else {
    const pack = collaboratorPacks.value.find(p => p.id === editForm.value.selectedPackId)
    if (pack) {
      serviceTitle = `[Eco+Foto] ${pack.title}`
      servicePrice = pack.price
    }
  }

  isSavingEdit.value = true
  try {
    await updateAppointment(editingApptId.value, {
      clientName: editForm.value.clientName.trim(),
      clientPhone: editForm.value.clientPhone.trim(),
      clientEmail: editForm.value.clientEmail.trim(),
      gestationWeek: editForm.value.gestationWeek ? `Semana ${editForm.value.gestationWeek}` : '',
      serviceTitle,
      servicePrice,
      date: editForm.value.date,
      time: editForm.value.time,
      notes: editForm.value.notes.trim()
    })
    showEditModal.value = false
  } catch (err: any) {
    alert('Error al actualizar la cita: ' + (err?.message || err))
  } finally {
    isSavingEdit.value = false
  }
}

async function handleDeleteAppt(id: string) {
  if (confirm('¿Estás segura de que deseas eliminar esta cita?')) {
    try {
      await deleteAppointment(id)
      showEditModal.value = false
    } catch (err: any) {
      alert('Error al eliminar la cita: ' + (err?.message || err))
    }
  }
}

// ---------------------------------------------------------------------
// PENÉLOPE SETTLEMENT CALCULATIONS (Her 80% share + Studio Rentals)
// ---------------------------------------------------------------------
const settlementPeriod = ref<'month' | 'all'>('month')

const settlementAppointments = computed(() => {
  const currentMonth = new Date().toISOString().slice(0, 7)
  return photoAppointments.value.filter((appt) => {
    if (appt.status === 'cancelled') return false
    if (settlementPeriod.value === 'month') {
      return (appt.date || '').startsWith(currentMonth)
    }
    return true
  })
})

const settlementSummary = computed(() => {
  let totalGrossPhoto = 0
  let totalPenelopeEarned = 0
  let photoSessionsCount = 0
  let rentalsCount = 0

  settlementAppointments.value.forEach((appt) => {
    const title = (appt.serviceTitle || '').toLowerCase()
    const notes = (appt.notes || '').toLowerCase()

    // 1. Días personales / bloqueos: no generan ingresos ni gastos
    if (title.includes('bloqueo') || title.includes('personal') || title.includes('cumpleaños')) {
      return
    }

    // 2. Sesiones de modelos (publicidad) son 0€
    if (title.includes('modelo') || notes.includes('modelo') || title.includes('publicidad') || notes.includes('publicidad')) {
      return
    }

    // 3. Alquiler de local: la fotógrafa usa el estudio por 30€
    if (title.includes('alquiler') || notes.includes('alquiler')) {
      rentalsCount++
      return
    }

    // 4. Packs de colaboración Eco + Fotos
    photoSessionsCount++
    const matchingPack = collaboratorPacks.value.find(p =>
      appt.serviceTitle.toLowerCase().includes(p.ecoTitle.toLowerCase()) ||
      appt.serviceTitle.toLowerCase().includes(p.photoTitle.toLowerCase()) ||
      appt.serviceTitle.toLowerCase().includes(p.title.toLowerCase())
    )
    if (matchingPack) {
      totalGrossPhoto += matchingPack.photoPrice
      totalPenelopeEarned += matchingPack.penelopeShare
    } else {
      totalGrossPhoto += 58
      totalPenelopeEarned += 46.40
    }
  })

  const totalRentalsCost = rentalsCount * 30
  const netEarnings = Math.round((totalPenelopeEarned - totalRentalsCost) * 100) / 100

  return {
    totalSessions: photoSessionsCount,
    totalGrossPhoto: Math.round(totalGrossPhoto * 100) / 100,
    totalPenelopeEarned: Math.round(totalPenelopeEarned * 100) / 100,
    rentalsCount,
    totalRentalsCost,
    netEarnings
  }
})
</script>

<template>
  <div class="min-h-screen bg-brand-cream text-brand-brown-dark">
    <!-- TOP HEADER -->
    <header class="border-b border-brand-pink-light/30 bg-white/80 backdrop-blur-md sticky top-0 z-40">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6">
        <div class="flex items-center gap-3">
          <router-link to="/" class="flex items-center gap-2.5">
            <img src="/logo.webp" alt="EcoNane" class="h-10 w-10 rounded-full border border-brand-pink/30 object-cover" />
            <div>
              <span class="block font-serif text-base font-bold leading-none text-brand-brown-dark">ECONANE</span>
              <span class="text-[9px] font-semibold uppercase tracking-widest text-brand-pink">Agenda</span>
            </div>
          </router-link>
          <div class="hidden sm:flex items-center gap-1.5 rounded-full bg-brand-pink/15 px-3 py-1 text-xs font-bold text-brand-brown">
            <Camera class="h-3.5 w-3.5 text-brand-pink" />
            <span>Penélope Photograph</span>
          </div>
        </div>

        <div v-if="isCollaboratorLoggedIn" class="flex items-center gap-3">
          <button
            @click="openBookingModal()"
            type="button"
            class="btn-primary py-2 px-4 text-xs font-bold gap-1.5 shadow-sm inline-flex items-center"
          >
            <Plus class="h-4 w-4" />
            <span>Nueva Cita</span>
          </button>

          <button
            @click="handleLogout"
            type="button"
            class="text-brand-brown/70 hover:text-brand-brown inline-flex items-center gap-1 text-xs font-semibold p-2 rounded-lg hover:bg-brand-pink-light/20 transition-colors"
            title="Cerrar sesión"
          >
            <LogOut class="h-4 w-4" />
            <span class="hidden md:inline">Salir</span>
          </button>
        </div>
      </div>
    </header>

    <!-- IF NOT LOGGED IN: COLLABORATOR AUTH FORM -->
    <main v-if="!isCollaboratorLoggedIn" class="mx-auto flex min-h-[80vh] max-w-md items-center justify-center px-4 py-12">
      <div class="w-full max-w-md">
        <!-- Back link -->
        <div class="mb-6">
          <router-link
            to="/"
            class="inline-flex items-center gap-2 text-sm font-medium text-brand-brown transition-colors hover:text-brand-brown-dark"
          >
            <ChevronLeft class="h-4 w-4" />
            Volver a la web pública
          </router-link>
        </div>

        <!-- Login Card -->
        <div class="overflow-hidden rounded-3xl border border-brand-pink-light/50 bg-white p-8 shadow-xl shadow-brand-brown/5">
          <!-- Logo & Header -->
          <div class="mb-8 text-center">
            <div class="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-2xl bg-brand-pink/20 text-brand-brown shadow-inner">
              <Camera class="h-8 w-8 text-brand-brown" />
            </div>
            <h1 class="font-serif text-2xl font-bold text-brand-brown-dark">Portal Colaborador</h1>
            <p class="mt-1 text-sm text-brand-brown/80">Acceso a la agenda para Penélope Photograph</p>
          </div>

          <!-- Form -->
          <form @submit.prevent="handleLogin" class="space-y-5">
            <div>
              <label for="collab-email" class="block text-sm font-medium text-brand-brown-dark">
                Correo Electrónico
              </label>
              <div class="relative mt-1.5">
                <input
                  id="collab-email"
                  v-model="email"
                  type="email"
                  autocomplete="email"
                  placeholder="ejemplo@dominio.com"
                  autofocus
                  class="w-full rounded-2xl border border-brand-pink-light/60 bg-brand-cream/30 px-4 py-3 text-brand-brown-dark placeholder-brand-brown/40 transition-all focus:border-brand-pink focus:bg-white focus:outline-none focus:ring-4 focus:ring-brand-pink/20 text-sm"
                />
              </div>
            </div>

            <div>
              <label for="collab-pin" class="block text-sm font-medium text-brand-brown-dark">
                Contraseña de Acceso
              </label>
              <div class="relative mt-1.5">
                <input
                  id="collab-pin"
                  v-model="enteredPin"
                  :type="showPassword ? 'text' : 'password'"
                  autocomplete="current-password"
                  placeholder="Introduce tu contraseña..."
                  class="w-full rounded-2xl border border-brand-pink-light/60 bg-brand-cream/30 px-4 py-3 pr-12 text-brand-brown-dark placeholder-brand-brown/40 transition-all focus:border-brand-pink focus:bg-white focus:outline-none focus:ring-4 focus:ring-brand-pink/20 text-sm"
                />
                <button
                  type="button"
                  @click="showPassword = !showPassword"
                  class="absolute inset-y-0 right-0 flex items-center pr-4 text-brand-brown/60 transition-colors hover:text-brand-brown-dark cursor-pointer"
                  title="Mostrar u ocultar contraseña"
                >
                  <EyeOff v-if="showPassword" class="h-5 w-5" />
                  <Eye v-else class="h-5 w-5" />
                </button>
              </div>
            </div>

            <!-- Error Alert -->
            <div
              v-if="pinError"
              class="rounded-xl border border-rose-200 bg-rose-50 p-3 text-center text-sm font-medium text-rose-700 animate-in fade-in"
            >
              {{ pinError }}
            </div>

            <button
              type="submit"
              :disabled="isLoading"
              class="w-full cursor-pointer rounded-2xl bg-brand-brown py-3.5 text-center font-semibold text-white shadow-md transition-all hover:bg-brand-brown-dark active:scale-[0.99] disabled:opacity-50"
            >
              <span v-if="isLoading">Verificando...</span>
              <span v-else>Entrar a la Agenda</span>
            </button>
          </form>

          <div class="mt-8 border-t border-brand-pink-light/30 pt-6 text-center">
            <div class="flex items-center justify-center gap-2 text-xs text-brand-brown/70">
              <ShieldCheck class="h-4 w-4 text-emerald-600" />
              <span>Acceso seguro protegido por Supabase Auth</span>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- IF LOGGED IN: MAIN COLLABORATOR PORTAL -->
    <main v-else class="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
      <!-- NAVIGATION TABS -->
      <div class="mb-8 flex flex-wrap items-center justify-between gap-4 border-b border-brand-pink-light/30 pb-4">
        <div class="flex items-center gap-2">
          <button
            @click="activeTab = 'calendar'"
            type="button"
            :class="[
              'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer flex items-center gap-1.5',
              activeTab === 'calendar'
                ? 'bg-brand-brown text-brand-cream shadow-sm'
                : 'bg-white/80 text-brand-brown-dark hover:bg-brand-pink-light/30'
            ]"
          >
            <Calendar class="h-4 w-4" />
            <span>Agenda & Disponibilidad</span>
          </button>

          <button
            @click="activeTab = 'sessions'"
            type="button"
            :class="[
              'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer flex items-center gap-1.5 relative',
              activeTab === 'sessions'
                ? 'bg-brand-brown text-brand-cream shadow-sm'
                : 'bg-white/80 text-brand-brown-dark hover:bg-brand-pink-light/30'
            ]"
          >
            <Camera class="h-4 w-4" />
            <span>Mis Sesiones de Fotos</span>
            <span
              v-if="photoAppointments.length > 0"
              class="ml-1 inline-flex items-center justify-center rounded-full bg-brand-pink px-2 py-0.5 text-[10px] font-bold text-white"
            >
              {{ photoAppointments.length }}
            </span>
          </button>

          <button
            @click="activeTab = 'settlement'"
            type="button"
            :class="[
              'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer flex items-center gap-1.5',
              activeTab === 'settlement'
                ? 'bg-brand-brown text-brand-cream shadow-sm'
                : 'bg-white/80 text-brand-brown-dark hover:bg-brand-pink-light/30'
            ]"
          >
            <TrendingUp class="h-4 w-4" />
            <span>Mis Ganancias (80%)</span>
          </button>
        </div>

        <button
          @click="openBookingModal()"
          type="button"
          class="btn-primary py-2.5 px-5 text-xs font-bold gap-2 shadow-md hidden sm:inline-flex items-center"
        >
          <Plus class="h-4 w-4" />
          <span>Agendar Nueva Cita</span>
        </button>
      </div>

      <!-- TAB 1: AGENDA & CALENDAR VIEW -->
      <section v-if="activeTab === 'calendar'" class="space-y-6">
        <!-- Date Switcher Bar -->
        <div class="rounded-2xl border border-brand-pink-light/30 bg-white/80 p-4 shadow-sm flex flex-col md:flex-row items-center justify-between gap-4">
          <div class="flex items-center gap-3 w-full md:w-auto justify-between md:justify-start">
            <button
              @click="shiftDate(-1)"
              type="button"
              class="p-2 rounded-lg border border-brand-pink-light/40 hover:bg-brand-pink-light/20 text-brand-brown cursor-pointer transition-colors active:scale-95"
              title="Día anterior"
            >
              <ChevronLeft class="h-5 w-5" />
            </button>

            <div class="flex items-center gap-2">
              <input
                v-model="selectedDate"
                type="date"
                class="form-input py-1.5 px-3 text-sm font-bold text-brand-brown-dark cursor-pointer"
              />
              <span
                v-if="isFriday"
                class="inline-flex items-center gap-1 rounded-full bg-green-100 px-3 py-1 text-xs font-bold text-green-800 border border-green-200"
              >
                <Sparkles class="h-3.5 w-3.5 text-green-600" />
                Viernes de Sesión
              </span>
            </div>

            <button
              @click="shiftDate(1)"
              type="button"
              class="p-2 rounded-lg border border-brand-pink-light/40 hover:bg-brand-pink-light/20 text-brand-brown cursor-pointer transition-colors active:scale-95"
              title="Día siguiente"
            >
              <ChevronRight class="h-5 w-5" />
            </button>
          </div>

          <div class="text-xs sm:text-sm font-bold text-brand-brown/85">
            {{ formatDateLongSpanish(selectedDate) }}
          </div>

          <div class="flex items-center gap-2 w-full md:w-auto justify-end">
            <button
              @click="selectedDate = todayStr"
              type="button"
              class="px-3 py-1.5 rounded-lg border border-brand-pink-light/50 bg-brand-cream text-xs font-bold text-brand-brown hover:bg-white"
            >
              Hoy
            </button>
            <button
              @click="jumpToNextFriday"
              type="button"
              class="px-3 py-1.5 rounded-lg border border-brand-pink text-brand-pink bg-brand-pink/10 hover:bg-brand-pink/20 text-xs font-bold flex items-center gap-1"
            >
              <Camera class="h-3.5 w-3.5" />
              Próximo Viernes
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <!-- Left: Available Slots Column -->
          <div class="lg:col-span-1 rounded-3xl border border-brand-pink-light/30 bg-white p-6 shadow-sm">
            <div class="flex items-center justify-between mb-4 pb-3 border-b border-brand-pink-light/20">
              <h2 class="font-serif text-lg font-bold text-brand-brown-dark flex items-center gap-2">
                <Clock class="h-5 w-5 text-brand-pink" />
                <span>Huecos Libres</span>
              </h2>
              <span class="text-xs font-bold text-brand-brown/70 bg-brand-cream px-2 py-0.5 rounded-full">
                {{ daySlots.length }} libres
              </span>
            </div>

            <p class="text-xs text-brand-brown/75 mb-4">
              Haz clic en cualquier hora para agendar una sesión conjunta de ecografía y fotografía.
            </p>

            <div v-if="daySlots.length === 0" class="rounded-2xl bg-brand-cream/60 p-6 text-center text-xs text-brand-brown/70">
              No hay más huecos libres disponibles para este día o la clínica permanece cerrada.
            </div>

            <div v-else class="grid grid-cols-2 gap-2.5 max-h-[420px] overflow-y-auto pr-1">
              <button
                v-for="slot in daySlots"
                :key="slot"
                @click="openBookingModal(slot)"
                type="button"
                class="flex items-center justify-between p-2.5 rounded-xl border border-emerald-200 bg-emerald-50/60 hover:bg-emerald-100/80 transition-all text-emerald-900 text-xs font-bold cursor-pointer group"
              >
                <span>{{ slot }}</span>
                <Plus class="h-3.5 w-3.5 text-emerald-600 opacity-60 group-hover:opacity-100" />
              </button>
            </div>
          </div>

          <!-- Right: Day Schedule / Existing Bookings -->
          <div class="lg:col-span-2 rounded-3xl border border-brand-pink-light/30 bg-white p-6 shadow-sm">
            <div class="flex items-center justify-between mb-4 pb-3 border-b border-brand-pink-light/20">
              <h2 class="font-serif text-lg font-bold text-brand-brown-dark flex items-center gap-2">
                <CalendarCheck class="h-5 w-5 text-brand-brown" />
                <span>Citas del Día ({{ formatDateSpanish(selectedDate) }})</span>
              </h2>
              <span class="text-xs font-bold text-brand-brown/80">
                {{ dayAppointments.length }} reservas en clínica
              </span>
            </div>

            <div v-if="dayAppointments.length === 0" class="rounded-2xl bg-brand-cream/40 p-10 text-center text-sm text-brand-brown/70">
              No hay citas programadas para esta fecha en la clínica. Todo el día está libre.
            </div>

            <div v-else class="space-y-3">
              <div
                v-for="appt in dayAppointments"
                :key="appt.id"
                :class="[
                  'p-4 rounded-2xl border transition-all flex flex-col sm:flex-row sm:items-center justify-between gap-3',
                  appt.serviceTitle.toLowerCase().includes('foto') || appt.notes?.toLowerCase().includes('penélope')
                    ? 'border-brand-pink bg-brand-pink/10 shadow-xs'
                    : 'border-brand-pink-light/30 bg-brand-cream/30'
                ]"
              >
                <div class="flex items-start gap-3">
                  <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-white border border-brand-pink-light/40 font-mono font-bold text-brand-brown text-sm">
                    {{ appt.time }}
                  </div>
                  <div>
                    <div class="flex items-center gap-2 flex-wrap">
                      <span class="font-bold text-sm text-brand-brown-dark">{{ appt.clientName }}</span>
                      <span
                        v-if="!isMireiaNeeded(appt)"
                        class="inline-flex items-center gap-1 rounded-full bg-blue-100 text-blue-900 border border-blue-200 px-2 py-0.5 text-[10px] font-bold"
                      >
                        <Camera class="h-3 w-3 text-blue-600" />
                        Solo Fotógrafa
                      </span>
                      <span
                        v-else-if="appt.serviceTitle.toLowerCase().includes('foto') || appt.notes?.toLowerCase().includes('penélope')"
                        class="inline-flex items-center gap-1 rounded-full bg-emerald-100 text-emerald-900 border border-emerald-200 px-2 py-0.5 text-[10px] font-bold"
                      >
                        <Sparkles class="h-3 w-3 text-emerald-600" />
                        Eco + Foto (Cita Conjunta)
                      </span>
                    </div>

                    <p class="text-xs font-medium text-brand-brown/80 mt-0.5">
                      {{ appt.serviceTitle }} ({{ appt.servicePrice }})
                    </p>

                    <div v-if="appt.clientPhone" class="flex items-center gap-3 mt-1.5 text-xs text-brand-brown/75">
                      <span class="inline-flex items-center gap-1">
                        <Phone class="h-3 w-3 text-brand-pink" />
                        {{ appt.clientPhone }}
                      </span>
                      <a
                        :href="'https://wa.me/34' + appt.clientPhone.replace(/\D/g, '')"
                        target="_blank"
                        class="text-emerald-700 hover:text-emerald-800 font-bold inline-flex items-center gap-1"
                      >
                        <MessageCircle class="h-3 w-3" />
                        WhatsApp
                      </a>
                    </div>
                  </div>
                </div>

                <div class="text-right sm:self-center flex flex-col sm:items-end gap-1.5">
                  <span class="font-mono text-xs text-brand-brown/60">#{{ appt.bookingCode }}</span>
                  <button
                    @click="openEditModal(appt)"
                    type="button"
                    class="p-1.5 rounded-lg border border-brand-pink-light/40 hover:bg-white text-brand-brown text-xs font-bold inline-flex items-center gap-1 transition-colors cursor-pointer"
                    title="Editar cita o día personal"
                  >
                    <Edit2 class="h-3.5 w-3.5 text-brand-pink" />
                    <span>Editar</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- TAB 2: ALL PHOTO SESSIONS -->
      <section v-if="activeTab === 'sessions'" class="space-y-6">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="font-serif text-2xl font-bold text-brand-brown-dark">Próximas Sesiones de Fotos</h2>
            <p class="text-xs sm:text-sm text-brand-brown/75 mt-1">
              Listado completo de clientas que han contratado pack combinado con recuerdo fotográfico.
            </p>
          </div>
          <button
            @click="openBookingModal()"
            type="button"
            class="btn-primary py-2 px-4 text-xs font-bold gap-1.5 shadow-sm inline-flex items-center"
          >
            <Plus class="h-4 w-4" />
            <span>Nueva Cita</span>
          </button>
        </div>

        <div v-if="photoAppointments.length === 0" class="rounded-3xl border border-brand-pink-light/30 bg-white p-12 text-center">
          <Camera class="mx-auto h-12 w-12 text-brand-pink-light mb-3" />
          <h3 class="font-serif text-lg font-bold text-brand-brown-dark">Aún no hay sesiones de fotos programadas</h3>
          <p class="text-xs sm:text-sm text-brand-brown/70 mt-1 max-w-md mx-auto">
            Cuando las mamás reserven desde la web pública o tú misma agendas una cita desde el botón "+ Nueva Cita", aparecerán aquí.
          </p>
        </div>

        <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
          <div
            v-for="appt in photoAppointments"
            :key="appt.id"
            class="rounded-3xl border border-brand-pink-light/40 bg-white p-5 shadow-sm hover:shadow-md transition-shadow relative overflow-hidden flex flex-col justify-between"
          >
            <div class="absolute top-0 right-0 h-1.5 w-full bg-brand-pink"></div>

            <div>
              <div class="flex items-center justify-between mb-3">
                <span class="inline-flex items-center gap-1 rounded-full bg-brand-pink/15 px-2.5 py-1 text-[11px] font-bold text-brand-brown">
                  <Calendar class="h-3 w-3 text-brand-pink" />
                  {{ formatDateSpanish(appt.date) }} - {{ appt.time }}
                </span>
                <span class="font-mono text-xs text-brand-brown/60">#{{ appt.bookingCode }}</span>
              </div>

              <h4 class="font-bold text-base text-brand-brown-dark">{{ appt.clientName }}</h4>
              <p class="text-xs font-semibold text-brand-pink mt-1">{{ appt.serviceTitle }}</p>

              <div class="mt-2">
                <span
                  v-if="!isMireiaNeeded(appt)"
                  class="inline-flex items-center gap-1 rounded-full bg-blue-100 text-blue-900 border border-blue-200 px-2.5 py-0.5 text-[10px] font-bold"
                >
                  📸 Solo Fotógrafa
                </span>
                <span
                  v-else
                  class="inline-flex items-center gap-1 rounded-full bg-emerald-100 text-emerald-900 border border-emerald-200 px-2.5 py-0.5 text-[10px] font-bold"
                >
                  ✨ Eco + Fotos (Cita Conjunta)
                </span>
              </div>

              <div class="mt-4 pt-3 border-t border-brand-pink-light/20 space-y-1.5 text-xs text-brand-brown/80">
                <div v-if="appt.clientPhone" class="flex items-center justify-between">
                  <span class="flex items-center gap-1.5">
                    <Phone class="h-3.5 w-3.5 text-brand-pink" />
                    {{ appt.clientPhone }}
                  </span>
                  <a
                    :href="'https://wa.me/34' + appt.clientPhone.replace(/\D/g, '')"
                    target="_blank"
                    class="font-bold text-emerald-700 hover:underline inline-flex items-center gap-1"
                  >
                    <MessageCircle class="h-3 w-3" />
                    Chat
                  </a>
                </div>

                <div v-if="appt.gestationWeek" class="text-xs text-brand-brown/70">
                  Etapa: <strong class="text-brand-brown-dark">{{ appt.gestationWeek }}</strong>
                </div>

                <div v-if="appt.notes" class="text-[11px] text-brand-brown/60 bg-brand-cream/50 p-2 rounded-xl mt-2 italic">
                  {{ appt.notes }}
                </div>
              </div>
            </div>

            <div class="mt-4 pt-3 border-t border-brand-pink-light/20 flex items-center justify-between text-xs font-bold text-brand-brown">
              <span>Importe Pack: {{ appt.servicePrice }}</span>
              <div class="flex items-center gap-2">
                <span class="text-emerald-700">Tu 80% asegurado</span>
                <button
                  @click="openEditModal(appt)"
                  type="button"
                  class="p-1.5 rounded-lg border border-brand-pink-light/40 hover:bg-white text-brand-brown text-xs font-bold inline-flex items-center gap-1 transition-colors cursor-pointer"
                  title="Editar sesión"
                >
                  <Edit2 class="h-3.5 w-3.5 text-brand-pink" />
                  <span>Editar</span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- TAB 3: SETTLEMENT & EARNINGS TRACKER -->
      <section v-if="activeTab === 'settlement'" class="space-y-6">
        <div>
          <h2 class="font-serif text-2xl font-bold text-brand-brown-dark">Liquidación y Ganancias</h2>
          <p class="text-xs sm:text-sm text-brand-brown/75 mt-1">
            Transparencia total: consulta el 80% correspondiente a tu servicio fotográfico para cada sesión.
          </p>
        </div>

        <!-- Metric KPI Cards -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="rounded-3xl border border-brand-pink-light/30 bg-white p-5 shadow-sm">
            <span class="text-xs font-bold uppercase tracking-wider text-brand-brown/70">Sesiones Fotos</span>
            <div class="mt-2 text-2xl font-extrabold text-brand-brown-dark font-serif">
              {{ settlementSummary.totalSessions }}
            </div>
            <p class="mt-1 text-xs text-brand-brown/60">Packs Eco + Foto agendados</p>
          </div>

          <div class="rounded-3xl border border-brand-pink-light/30 bg-white p-5 shadow-sm">
            <span class="text-xs font-bold uppercase tracking-wider text-brand-brown/70">Alquileres Local (30€)</span>
            <div class="mt-2 text-2xl font-extrabold text-amber-900 font-serif">
              {{ settlementSummary.rentalsCount }} <span class="text-sm font-sans font-bold text-amber-700">({{ settlementSummary.totalRentalsCost }} €)</span>
            </div>
            <p class="mt-1 text-xs text-amber-700/80">Estudio usado por fotógrafa</p>
          </div>

          <div class="rounded-3xl border border-brand-pink-light/30 bg-white p-5 shadow-sm">
            <span class="text-xs font-bold uppercase tracking-wider text-brand-brown/70">Tu Parte Fotos (80%)</span>
            <div class="mt-2 text-2xl font-extrabold text-brand-brown-dark font-serif">
              {{ settlementSummary.totalPenelopeEarned.toFixed(2) }} €
            </div>
            <p class="mt-1 text-xs text-brand-brown/60">Bruto fotos antes de alquiler</p>
          </div>

          <div class="rounded-3xl border border-emerald-300 bg-emerald-50/70 p-5 shadow-sm">
            <span class="text-xs font-bold uppercase tracking-wider text-emerald-800">Neto a Transferir</span>
            <div class="mt-2 text-2xl font-extrabold text-emerald-900 font-serif">
              {{ settlementSummary.netEarnings.toFixed(2) }} €
            </div>
            <p class="mt-1 text-xs text-emerald-700 font-medium">Fotos 80% - alquileres</p>
          </div>
        </div>

        <!-- Breakdown Table -->
        <div class="rounded-3xl border border-brand-pink-light/30 bg-white p-6 shadow-sm">
          <h3 class="font-serif text-lg font-bold text-brand-brown-dark mb-4">Tarifas y Repartos Oficiales Acordados</h3>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead>
                <tr class="border-b border-brand-pink-light/30 text-brand-brown/70 uppercase text-[10px] tracking-wider">
                  <th class="py-3 px-3">Pack Combinado</th>
                  <th class="py-3 px-3 text-right">PVP Clienta</th>
                  <th class="py-3 px-3 text-right">Parte Eco</th>
                  <th class="py-3 px-3 text-right">Parte Foto</th>
                  <th class="py-3 px-3 text-right text-emerald-700 font-bold">Tu 80% (Penélope)</th>
                  <th class="py-3 px-3 text-right">EcoNane (Eco + 20%)</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-brand-pink-light/20">
                <tr v-for="pack in collaboratorPacks" :key="pack.id" class="hover:bg-brand-cream/30">
                  <td class="py-3.5 px-3">
                    <strong class="text-brand-brown-dark block">{{ pack.title }}</strong>
                    <span class="text-xs text-brand-brown/60">{{ pack.subtitle }}</span>
                  </td>
                  <td class="py-3.5 px-3 text-right font-bold text-brand-brown-dark">{{ pack.price }}</td>
                  <td class="py-3.5 px-3 text-right text-brand-brown/70">{{ pack.ecoPrice }} €</td>
                  <td class="py-3.5 px-3 text-right text-brand-brown/70">{{ pack.photoPrice }} €</td>
                  <td class="py-3.5 px-3 text-right text-emerald-700 font-extrabold bg-emerald-50/40">{{ pack.penelopeShare.toFixed(2) }} €</td>
                  <td class="py-3.5 px-3 text-right text-brand-brown/80">{{ pack.econaneShare.toFixed(2) }} €</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>
    </main>

    <!-- NEW BOOKING MODAL -->
    <div v-if="showNewBookingModal" class="modal-overlay">
      <div class="modal-card max-w-xl max-h-[90vh] overflow-y-auto">
        <div class="flex items-center justify-between pb-4 border-b border-brand-pink-light/30">
          <div class="flex items-center gap-2">
            <Camera class="h-5 w-5 text-brand-pink" />
            <h3 class="font-serif text-lg font-bold text-brand-brown-dark">Agendar Cita Eco + Foto</h3>
          </div>
          <button
            @click="showNewBookingModal = false"
            type="button"
            class="text-brand-brown/60 hover:text-brand-brown p-1"
          >
            ✕
          </button>
        </div>

        <!-- Success feedback screen -->
        <div v-if="bookingSuccess" class="py-6 text-center space-y-4">
          <div class="mx-auto flex h-14 w-14 items-center justify-center rounded-full bg-emerald-100 text-emerald-600">
            <CheckCircle2 class="h-8 w-8" />
          </div>
          <h4 class="font-serif text-xl font-bold text-brand-brown-dark">¡Cita agendada con éxito!</h4>
          <p class="text-xs sm:text-sm text-brand-brown/80 max-w-md mx-auto">
            La cita para <strong>{{ bookingSuccess.clientName }}</strong> ha quedado confirmada el <strong>{{ formatDateSpanish(bookingSuccess.date) }} a las {{ bookingSuccess.time }}</strong>.
          </p>
          <div class="inline-block bg-brand-cream border border-brand-pink-light/40 rounded-2xl p-4 font-mono text-sm font-bold text-brand-brown">
            Código: #{{ bookingSuccess.code }}
          </div>
          <div class="pt-4 flex justify-center gap-3">
            <button
              @click="showNewBookingModal = false"
              type="button"
              class="btn-primary py-2.5 px-6 text-xs font-bold"
            >
              Cerrar
            </button>
          </div>
        </div>

        <!-- Booking Form -->
        <form v-else @submit.prevent="submitCollaboratorBooking" class="mt-4 space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Tipo de Cita / Pack *</label>
            <select v-model="bookingForm.selectedPackId" class="form-select text-xs sm:text-sm font-semibold">
              <optgroup label="🛑 Bloqueo / Día Personal">
                <option value="bloqueo-mireia">🩺 Día Personal - Clínica (Mireia)</option>
                <option value="bloqueo-fotografa">📸 Día Personal - Fotógrafa (Penélope)</option>
              </optgroup>
              <optgroup label="✨ Packs Combinados (Eco + Fotos)">
                <option v-for="p in collaboratorPacks" :key="p.id" :value="p.id">
                  ✨ {{ p.title }} ({{ p.price }})
                </option>
              </optgroup>
              <optgroup label="📸 Fotografía / Alquiler">
                <option value="alquiler-local">
                  📸 Alquiler Local (30€)
                </option>
                <option value="fotos-pack">
                  📸 Sesión Fotos Pack
                </option>
                <option value="fotos-modelos">
                  📸 Sesión Fotos Modelos - Publicidad (0€)
                </option>
              </optgroup>
            </select>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Nombre Mamá *</label>
              <input v-model="bookingForm.clientName" type="text" placeholder="Ej: María Gómez" class="form-input text-xs" />
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Teléfono Móvil *</label>
              <input v-model="bookingForm.clientPhone" type="tel" placeholder="Ej: 644189856" class="form-input text-xs" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Semana Embarazo (opcional)</label>
              <input v-model="bookingForm.gestationWeek" type="text" placeholder="Ej: 24" class="form-input text-xs" />
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Email (opcional)</label>
              <input v-model="bookingForm.clientEmail" type="email" placeholder="cliente@correo.com" class="form-input text-xs" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Fecha de la Cita *</label>
              <input v-model="bookingForm.date" type="date" class="form-input text-xs font-bold" />
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Hora *</label>
              <select v-model="bookingForm.time" class="form-select text-xs font-bold">
                <option value="" disabled>Selecciona hora disponible</option>
                <option v-for="slot in modalDateSlots" :key="slot" :value="slot">
                  {{ slot }}
                </option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Notas de la sesión (opcional)</label>
            <input v-model="bookingForm.notes" type="text" placeholder="Vestuario, extras o detalles para la sesión" class="form-input text-xs" />
          </div>

          <p v-if="bookingError" class="text-xs text-red-600 font-bold flex items-center gap-1">
            <AlertCircle class="h-3.5 w-3.5" />
            {{ bookingError }}
          </p>

          <div class="pt-2 flex justify-end gap-3">
            <button
              @click="showNewBookingModal = false"
              type="button"
              class="btn-secondary py-2.5 px-4 text-xs font-bold"
            >
              Cancelar
            </button>
            <button type="submit" class="btn-primary py-2.5 px-6 text-xs font-bold shadow-md">
              Confirmar Reserva
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- EDIT BOOKING MODAL -->
    <div v-if="showEditModal" class="modal-overlay">
      <div class="modal-card max-w-xl max-h-[90vh] overflow-y-auto">
        <div class="flex items-center justify-between pb-4 border-b border-brand-pink-light/30">
          <div class="flex items-center gap-2">
            <Edit2 class="h-5 w-5 text-brand-pink" />
            <h3 class="font-serif text-lg font-bold text-brand-brown-dark">Editar Cita / Bloqueo</h3>
          </div>
          <button
            @click="showEditModal = false"
            type="button"
            class="text-brand-brown/60 hover:text-brand-brown p-1"
          >
            ✕
          </button>
        </div>

        <form @submit.prevent="handleSaveEdit" class="mt-4 space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Tipo de Cita / Pack *</label>
            <select v-model="editForm.selectedPackId" class="form-select text-xs sm:text-sm font-semibold">
              <optgroup label="🛑 Bloqueo / Día Personal">
                <option value="bloqueo-mireia">🩺 Día Personal - Clínica (Mireia)</option>
                <option value="bloqueo-fotografa">📸 Día Personal - Fotógrafa (Penélope)</option>
              </optgroup>
              <optgroup label="✨ Packs Combinados (Eco + Fotos)">
                <option v-for="p in collaboratorPacks" :key="p.id" :value="p.id">
                  ✨ {{ p.title }} ({{ p.price }})
                </option>
              </optgroup>
              <optgroup label="📸 Fotografía / Alquiler">
                <option value="alquiler-local">
                  📸 Alquiler Local (30€)
                </option>
                <option value="fotos-pack">
                  📸 Sesión Fotos Pack
                </option>
                <option value="fotos-modelos">
                  📸 Sesión Fotos Modelos - Publicidad (0€)
                </option>
              </optgroup>
            </select>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Nombre / Concepto *</label>
              <input v-model="editForm.clientName" type="text" required class="form-input text-xs" />
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Teléfono</label>
              <input v-model="editForm.clientPhone" type="tel" class="form-input text-xs" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Semana Embarazo (opcional)</label>
              <input v-model="editForm.gestationWeek" type="text" placeholder="Ej: 24" class="form-input text-xs" />
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Email (opcional)</label>
              <input v-model="editForm.clientEmail" type="email" class="form-input text-xs" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Fecha *</label>
              <input v-model="editForm.date" type="date" required class="form-input text-xs font-bold" />
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Hora *</label>
              <input v-model="editForm.time" type="time" required class="form-input text-xs font-bold" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-brand-brown-dark mb-1">Notas / Observaciones</label>
            <input v-model="editForm.notes" type="text" class="form-input text-xs" />
          </div>

          <div class="pt-4 border-t border-brand-pink-light/30 flex items-center justify-between">
            <button
              type="button"
              @click="handleDeleteAppt(editingApptId)"
              class="px-3 py-2 text-xs font-bold text-red-600 hover:bg-red-50 rounded-xl flex items-center gap-1.5 transition-colors cursor-pointer"
            >
              <Trash2 class="h-4 w-4" />
              <span>Eliminar Cita</span>
            </button>

            <div class="flex gap-2">
              <button
                type="button"
                @click="showEditModal = false"
                class="btn-secondary py-2 px-4 text-xs font-bold cursor-pointer"
              >
                Cancelar
              </button>
              <button
                type="submit"
                :disabled="isSavingEdit"
                class="btn-primary py-2 px-5 text-xs font-bold shadow-md cursor-pointer"
              >
                {{ isSavingEdit ? 'Guardando...' : 'Guardar Cambios' }}
              </button>
            </div>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

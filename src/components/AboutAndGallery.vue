<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import {
  Heart,
  X,
  ChevronLeft,
  ChevronRight,
  RotateCw,
  Eye,
  Sparkles
} from '@lucide/vue'
import { useI18n } from '@/composables/useI18n'

const { t } = useI18n()

// Colección completa de las 11 ecografías 5D reales optimizadas
const allGalleryImages: string[] = [
  '/gallery-1.webp',
  '/gallery-2.webp',
  '/gallery-3.webp',
  '/gallery-4.webp',
  '/gallery-5.webp',
  '/gallery-6.webp',
  '/gallery-7.webp',
  '/gallery-8.webp',
  '/gallery-9.webp',
  '/gallery-10.webp',
  '/gallery-11.webp'
]

// Primeras 6 para la cuadrícula principal
const previewImages = allGalleryImages.slice(0, 6)

// Estado del Modal de Galería Completa
const isFullGalleryOpen = ref(false)

function openFullGallery() {
  isFullGalleryOpen.value = true
}

function closeFullGallery() {
  isFullGalleryOpen.value = false
}

// Estado del Visor Lightbox (estilo panel de administración privado)
const selectedPhotoIndex = ref<number | null>(null)
const photoRotations = ref<Record<number, number>>({})

const currentPhoto = computed(() => {
  if (selectedPhotoIndex.value === null) return null
  return allGalleryImages[selectedPhotoIndex.value] || null
})

const currentRotation = computed(() => {
  if (selectedPhotoIndex.value === null) return 0
  return photoRotations.value[selectedPhotoIndex.value] || 0
})

const totalPhotos = computed(() => allGalleryImages.length)
const hasPrev = computed(() => selectedPhotoIndex.value !== null && selectedPhotoIndex.value > 0)
const hasNext = computed(
  () => selectedPhotoIndex.value !== null && selectedPhotoIndex.value < totalPhotos.value - 1
)

function openPhoto(index: number) {
  selectedPhotoIndex.value = index
}

function closePhoto() {
  selectedPhotoIndex.value = null
}

function prevPhoto() {
  if (hasPrev.value && selectedPhotoIndex.value !== null) {
    selectedPhotoIndex.value--
  }
}

function nextPhoto() {
  if (hasNext.value && selectedPhotoIndex.value !== null) {
    selectedPhotoIndex.value++
  }
}

function rotateCurrentPhoto() {
  if (selectedPhotoIndex.value === null) return
  const current = photoRotations.value[selectedPhotoIndex.value] || 0
  photoRotations.value[selectedPhotoIndex.value] = (current + 90) % 360
}

// Gestos táctiles para móviles (deslizar izquierda / derecha)
let touchStartX = 0
let touchEndX = 0
let touchStartY = 0
let touchEndY = 0

function handleTouchStart(e: TouchEvent) {
  const touch = e.touches[0]
  if (touch) {
    touchStartX = touch.clientX
    touchStartY = touch.clientY
  }
}

function handleTouchEnd(e: TouchEvent) {
  const touch = e.changedTouches[0]
  if (touch) {
    touchEndX = touch.clientX
    touchEndY = touch.clientY
    handleSwipe()
  }
}

function handleSwipe() {
  const deltaX = touchEndX - touchStartX
  const deltaY = touchEndY - touchStartY

  if (Math.abs(deltaX) > Math.abs(deltaY) && Math.abs(deltaX) > 40) {
    if (deltaX > 0) {
      prevPhoto()
    } else {
      nextPhoto()
    }
  }
}

// Navegación con teclado (Escape, Flechas, R para rotar)
function handleKeyDown(e: KeyboardEvent) {
  if (selectedPhotoIndex.value !== null) {
    if (e.key === 'Escape') {
      closePhoto()
    } else if (e.key === 'ArrowLeft') {
      prevPhoto()
    } else if (e.key === 'ArrowRight') {
      nextPhoto()
    } else if (e.key === 'r' || e.key === 'R') {
      rotateCurrentPhoto()
    }
  } else if (isFullGalleryOpen.value) {
    if (e.key === 'Escape') {
      closeFullGallery()
    }
  }
}

// Bloqueo de scroll en el body cuando un modal está abierto
watch([selectedPhotoIndex, isFullGalleryOpen], ([photoIdx, isGalleryOpen]) => {
  if (photoIdx !== null || isGalleryOpen) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
})

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
  document.body.style.overflow = ''
})
</script>

<template>
  <section id="sobre-nosotros" class="bg-brand-cream/30 py-20">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 gap-12 lg:grid-cols-12 lg:gap-16">
        <!-- Columna 1: Nuestra Esencia e Instalaciones -->
        <div class="card-container flex flex-col justify-between lg:col-span-6">
          <div>
            <div
              class="text-brand-pink mb-4 inline-flex items-center gap-1.5 text-xs font-semibold tracking-wider uppercase"
            >
              <Heart class="fill-brand-pink text-brand-pink h-3.5 w-3.5" />
              {{ t('about.tag', 'Nuestra Esencia') }}
            </div>
            <h2 class="text-brand-brown-dark mb-4 font-serif text-3xl font-bold sm:text-4xl">
              {{ t('about.title', 'Te acompañamos en el momento más bonito de tu vida') }}
            </h2>
            <p class="text-brand-brown/80 mb-4 text-sm leading-relaxed sm:text-base">
              {{
                t(
                  'about.p1',
                  'En EcoNane te ofrecemos una experiencia cercana, profesional y emocionante en un entorno pensado para tu comodidad y bienestar.'
                )
              }}
            </p>
            <p class="text-brand-brown/80 mb-6 text-sm leading-relaxed sm:text-base">
              {{
                t(
                  'about.p2',
                  'Con la mejor tecnología 5D y unas gafas de realidad virtual pioneras en la zona, cuidamos cada segundo para que guardes en el corazón el recuerdo más dulce de tu embarazo.'
                )
              }}
            </p>
            <a
              href="https://wa.me/34644189856?text=Hola,%20quiero%20conocer%20más%20sobre%20EcoNane%20y%20vuestras%20instalaciones."
              target="_blank"
              class="btn-pill-small mb-6 inline-flex"
            >
              Conócenos
            </a>
          </div>

          <div
            class="border-brand-pink-light/10 aspect-16/9 overflow-hidden rounded-2xl border shadow-inner"
          >
            <img
              src="/clinic-room.webp"
              alt="Instalaciones EcoNane"
              class="h-full w-full object-cover"
            />
          </div>
        </div>

        <!-- Columna 2: Galería de Momentos (Ecografías 5D Reales) -->
        <div id="galeria" class="card-container flex flex-col justify-between lg:col-span-6">
          <div>
            <div
              class="text-brand-pink mb-4 inline-flex items-center gap-1.5 text-xs font-semibold tracking-wider uppercase"
            >
              <Heart class="fill-brand-pink text-brand-pink h-3.5 w-3.5" />
              {{ t('gallery.tag', 'Galería de Momentos') }}
            </div>
            <h2 class="text-brand-brown-dark mb-4 font-serif text-3xl font-bold sm:text-4xl">
              {{ t('gallery.title', 'La emoción que se siente') }}
            </h2>
            <p class="text-brand-brown/80 mb-6 text-sm leading-relaxed sm:text-base">
              {{
                t(
                  'gallery.subtitle',
                  'Sonrisas, bostezos y miradas que enamoran desde el primer instante en nuestra sala de Villajoyosa.'
                )
              }}
            </p>

            <!-- Cuadrícula de 6 fotos principales con acceso al visor -->
            <div class="grid grid-cols-3 gap-3.5 sm:gap-4">
              <div
                v-for="(img, idx) in previewImages"
                :key="idx"
                @click="openPhoto(idx)"
                class="group relative bg-brand-beige aspect-[4/5] cursor-pointer overflow-hidden rounded-2xl border-2 border-white shadow-sm transition-all duration-300 hover:shadow-xl hover:-translate-y-1 hover:border-brand-pink-light/70 active:scale-95"
                title="Pulsar para ampliar ecografía"
              >
                <img
                  :src="img"
                  :alt="'Ecografía Real ' + (idx + 1)"
                  class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
                  loading="lazy"
                />

                <!-- Overlay al pasar el ratón -->
                <div
                  class="absolute inset-0 flex items-center justify-center bg-black/35 opacity-0 backdrop-blur-[2px] transition-opacity duration-300 group-hover:opacity-100"
                >
                  <div
                    class="flex h-9 w-9 items-center justify-center rounded-xl bg-white/95 text-brand-brown-dark shadow-md transition-transform group-hover:scale-110"
                  >
                    <Eye class="text-brand-pink h-4 w-4" />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Botón: Abrir modal con todas las fotos -->
          <button
            type="button"
            @click="openFullGallery"
            class="btn-outline mt-6 flex w-full cursor-pointer items-center justify-center gap-2.5 py-3.5 text-sm transition-all"
          >
            <span>{{ t('gallery.btnComplete', 'Ver Galería Completa') }}</span>
            <span
              class="bg-brand-pink/15 text-brand-pink rounded-full px-2 py-0.5 text-xs font-semibold"
            >
              {{ allGalleryImages.length }} fotos
            </span>
          </button>
        </div>
      </div>
    </div>

    <!-- MODAL: GALERÍA COMPLETA (Muestra todas las 11 ecografías) -->
    <Teleport to="body">
      <div
        v-if="isFullGalleryOpen"
        class="fixed inset-0 z-40 flex items-center justify-center bg-black/70 p-4 backdrop-blur-sm sm:p-6 overflow-y-auto animate-in fade-in"
        @click.self="closeFullGallery"
      >
        <div
          class="border-brand-pink-light/30 relative flex max-h-[92vh] w-full max-w-4xl flex-col overflow-hidden rounded-3xl border bg-white p-5 shadow-2xl sm:p-8"
        >
          <!-- Cabecera del modal -->
          <div
            class="border-brand-pink-light/20 flex shrink-0 items-start justify-between border-b pb-4"
          >
            <div>
              <div
                class="text-brand-pink mb-1 inline-flex items-center gap-1.5 text-xs font-semibold tracking-wider uppercase"
              >
                <Heart class="fill-brand-pink text-brand-pink h-3.5 w-3.5" />
                {{ t('gallery.tag', 'Galería de Momentos') }}
              </div>
              <h3 class="text-brand-brown-dark font-serif text-2xl font-bold sm:text-3xl">
                Galería Completa · Ecografías 5D
              </h3>
              <p class="text-brand-brown/80 mt-1 text-xs sm:text-sm">
                Pulsa en cualquier foto para abrirla en alta definición a pantalla completa.
              </p>
            </div>
            <button
              type="button"
              @click="closeFullGallery"
              class="hover:bg-brand-cream/80 text-brand-brown/60 hover:text-brand-brown-dark cursor-pointer rounded-2xl p-2 transition-colors"
              title="Cerrar galería"
            >
              <X class="h-6 w-6" />
            </button>
          </div>

          <!-- Cuadrícula con todas las fotos -->
          <div class="max-h-[calc(90vh-210px)] overflow-y-auto overflow-x-hidden py-4 px-2 sm:px-3">
            <div class="grid grid-cols-2 gap-3 sm:grid-cols-3 md:grid-cols-4 sm:gap-4">
              <div
                v-for="(photo, idx) in allGalleryImages"
                :key="idx"
                @click="openPhoto(idx)"
                class="group bg-brand-beige aspect-[4/5] relative cursor-pointer overflow-hidden rounded-2xl border-2 border-white shadow-sm transition-all duration-300 hover:shadow-xl hover:-translate-y-1 hover:border-brand-pink-light/70 active:scale-95"
              >
                <img
                  :src="photo"
                  :alt="'Ecografía Real ' + (idx + 1)"
                  class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
                  loading="lazy"
                />

                <div
                  class="absolute inset-0 flex items-center justify-center bg-black/40 opacity-0 backdrop-blur-[2px] transition-opacity duration-300 group-hover:opacity-100"
                >
                  <div
                    class="flex h-10 w-10 items-center justify-center rounded-xl bg-white/95 text-brand-brown-dark shadow-lg transition-transform group-hover:scale-110"
                  >
                    <Eye class="text-brand-pink h-5 w-5" />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Pie del modal con llamada a la acción -->
          <div
            class="border-brand-pink-light/20 flex shrink-0 flex-col items-center justify-between gap-3 border-t pt-4 sm:flex-row"
          >
            <span class="text-brand-brown/80 text-center text-xs font-medium sm:text-left">
              {{ allGalleryImages.length }} ecografías reales realizadas en nuestra clínica de Villajoyosa
            </span>
            <div class="flex w-full items-center gap-2.5 sm:w-auto">
              <a
                href="https://wa.me/34644189856?text=Hola,%20he%20visto%20las%20fotos%20de%20la%20galería%20y%20me%20gustaría%20información%20para%20reservar."
                target="_blank"
                class="btn-pill-small w-full justify-center text-center sm:w-auto"
              >
                Reservar Mi Cita
              </a>
              <button
                type="button"
                @click="closeFullGallery"
                class="btn-outline !py-2.5 !px-4 text-xs font-semibold"
              >
                Cerrar
              </button>
            </div>
          </div>
        </div>
      </div>
    </Teleport>

    <!-- VISOR LIGHTBOX (Estilo Panel de Administración Privado con gestos móviles y rotación) -->
    <Teleport to="body">
      <div
        v-if="selectedPhotoIndex !== null && currentPhoto"
        @click="closePhoto"
        class="animate-in fade-in fixed inset-0 z-50 flex select-none flex-col items-center justify-between bg-black/95 backdrop-blur-lg"
      >
        <!-- Barra Superior -->
        <div
          class="relative z-50 flex w-full items-center justify-between bg-gradient-to-b from-black/80 via-black/40 to-transparent px-3 py-3 sm:px-8 sm:py-4"
          @click.stop
        >
          <div class="flex items-center gap-2 sm:gap-3">
            <span
              class="rounded-full bg-white/15 px-3 py-1 font-mono text-xs font-semibold text-white backdrop-blur-md"
            >
              {{ (selectedPhotoIndex ?? 0) + 1 }} / {{ totalPhotos }}
            </span>
            <span class="hidden text-xs text-white/50 md:inline">
              (Desliza con el dedo o usa flechas ← →)
            </span>
          </div>

          <div class="flex items-center gap-2 sm:gap-3">
            <!-- Botón Girar -->
            <button
              type="button"
              @click="rotateCurrentPhoto"
              class="flex cursor-pointer items-center gap-1.5 rounded-xl bg-white/15 px-3 py-2 text-xs font-semibold text-white shadow-md backdrop-blur-md transition-all hover:bg-white/25 active:scale-95"
              title="Girar foto 90° (R)"
            >
              <RotateCw class="h-4 w-4" />
              <span class="hidden sm:inline">Girar</span>
            </button>

            <!-- Botón Cerrar -->
            <button
              type="button"
              @click="closePhoto"
              class="flex h-9 w-9 cursor-pointer items-center justify-center rounded-xl bg-white/15 text-white transition-all hover:scale-105 hover:bg-white/30 active:scale-95"
              title="Cerrar (Esc)"
            >
              <X class="h-5 w-5" />
            </button>
          </div>
        </div>

        <!-- Área Central con Gestos Táctiles -->
        <div
          class="touch-pan-y relative flex h-full w-full items-center justify-center overflow-hidden p-2 sm:p-8"
          @touchstart="handleTouchStart"
          @touchend="handleTouchEnd"
          @click="closePhoto"
        >
          <!-- Flecha Izquierda -->
          <button
            type="button"
            @click.stop="prevPhoto"
            :disabled="!hasPrev"
            :class="[
              'fixed top-1/2 left-2 sm:left-6 z-50 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full shadow-2xl backdrop-blur-md transition-all sm:h-14 sm:w-14',
              hasPrev
                ? 'hover:text-brand-brown-dark cursor-pointer bg-white/15 text-white hover:bg-white active:scale-95'
                : 'pointer-events-none bg-white/5 opacity-20 text-white/30'
            ]"
            title="Foto anterior"
          >
            <ChevronLeft class="h-6 w-6 sm:h-8 sm:w-8" />
          </button>

          <!-- Imagen con rotación suave -->
          <div class="relative flex max-h-full max-w-full items-center justify-center" @click.stop>
            <img
              :key="selectedPhotoIndex"
              :src="currentPhoto"
              alt="Ecografía 5D EcoNane"
              :style="{
                transform: `rotate(${currentRotation}deg)`,
                transition: 'transform 0.3s cubic-bezier(0.4, 0, 0.2, 1)'
              }"
              class="max-h-[70vh] sm:max-h-[75vh] max-w-[92vw] sm:max-w-[80vw] rounded-xl object-contain shadow-2xl sm:rounded-2xl"
            />
          </div>

          <!-- Flecha Derecha -->
          <button
            type="button"
            @click.stop="nextPhoto"
            :disabled="!hasNext"
            :class="[
              'fixed top-1/2 right-2 sm:right-6 z-50 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full shadow-2xl backdrop-blur-md transition-all sm:h-14 sm:w-14',
              hasNext
                ? 'hover:text-brand-brown-dark cursor-pointer bg-white/15 text-white hover:bg-white active:scale-95'
                : 'pointer-events-none bg-white/5 opacity-20 text-white/30'
            ]"
            title="Foto siguiente"
          >
            <ChevronRight class="h-6 w-6 sm:h-8 sm:w-8" />
          </button>
        </div>

        <!-- Tira de Miniaturas y Atajos Inferiores -->
        <div
          class="relative z-50 flex w-full max-w-2xl flex-col items-center gap-2 px-4 pt-1 pb-4"
          @click.stop
        >
          <!-- Carrusel horizontal de miniaturas -->
          <div class="scrollbar-none flex max-w-full items-center gap-2 overflow-x-auto px-2 py-1">
            <button
              v-for="(photo, idx) in allGalleryImages"
              :key="idx"
              type="button"
              @click.stop="openPhoto(idx)"
              :class="[
                'aspect-[4/5] h-12 w-10 shrink-0 cursor-pointer overflow-hidden rounded-lg border-2 transition-all',
                selectedPhotoIndex === idx
                  ? 'border-brand-pink ring-brand-pink/50 scale-110 shadow-md ring-2'
                  : 'border-white/25 opacity-50 hover:scale-105 hover:opacity-100'
              ]"
              :title="'Ir a ecografía ' + (idx + 1)"
            >
              <img :src="photo" class="h-full w-full object-cover" />
            </button>
          </div>

          <p class="text-[11px] font-medium tracking-wide text-white/60">
            <span class="sm:hidden">👉 Desliza con el dedo para pasar de foto</span>
            <span class="hidden sm:inline"
              >Usa las flechas ← → para navegar · R para girar · Esc para salir</span
            >
          </p>
        </div>
      </div>
    </Teleport>
  </section>
</template>

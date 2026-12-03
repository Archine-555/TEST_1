<template>
  <div class="app-shell">
    <!-- Top Navigation Bar -->
    <header class="navbar">
      <div class="navbar-inner">
        <a href="#" class="brand-logo" @click.prevent="resetView">Oper</a>

        <div class="search-box">
          <svg
            class="search-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <circle cx="11" cy="11" r="7" />
            <line x1="21" y1="21" x2="16.65" y2="16.65" />
          </svg>
          <input
            v-model.trim="searchQuery"
            type="text"
            class="search-input"
            placeholder="Cari item..."
            aria-label="Cari item"
          />
          <button
            v-if="searchQuery"
            type="button"
            class="search-clear"
            @click="searchQuery = ''"
            aria-label="Hapus pencarian"
          >
            &times;
          </button>
        </div>

        <nav class="nav-actions" aria-label="Menu pengguna">
          <button
            type="button"
            class="icon-btn"
            :class="{ 'is-active': activeNav === 'wishlist' }"
            title="Wishlist"
            aria-label="Wishlist"
            @click="handleNavClick('wishlist', 'Wishlist dibuka')"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
            </svg>
          </button>

          <button
            type="button"
            class="icon-btn"
            :class="{ 'is-active': activeNav === 'cart' }"
            title="Keranjang"
            aria-label="Keranjang"
            @click="handleNavClick('cart', 'Tas belanja kosong')"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z" />
              <line x1="3" y1="6" x2="21" y2="6" />
              <path d="M16 10a4 4 0 0 1-8 0" />
            </svg>
          </button>

          <button
            type="button"
            class="icon-btn"
            :class="{ 'is-active': activeNav === 'chat' }"
            title="Pesan"
            aria-label="Pesan"
            @click="handleNavClick('chat', 'Belum ada pesan baru')"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z" />
              <line x1="8" y1="9" x2="16" y2="9" />
              <line x1="8" y1="13" x2="13" y2="13" />
            </svg>
          </button>

          <button
            type="button"
            class="icon-btn has-badge"
            :class="{ 'is-active': activeNav === 'notif' }"
            title="Notifikasi"
            aria-label="Notifikasi"
            @click="handleNotificationClick"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9" />
              <path d="M13.73 21a2 2 0 0 1-3.46 0" />
            </svg>
            <span v-if="hasUnreadNotif" class="notif-dot" aria-hidden="true"></span>
          </button>

          <button
            type="button"
            class="icon-btn"
            :class="{ 'is-active': activeNav === 'profile' }"
            title="Profil"
            aria-label="Profil"
            @click="handleNavClick('profile', 'Masuk sebagai Tamu')"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" />
              <circle cx="12" cy="7" r="4" />
            </svg>
          </button>
        </nav>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <div class="page-meta">
        <span class="badge-counter">05 / 18</span>
        <span class="badge-note">Muncul dari Detail Catalog, hanya jika catalog offer-able</span>
      </div>

      <h1 class="page-title">Pop-up Offer</h1>

      <section class="catalog-board" aria-label="Daftar Katalog">
        <div v-if="filteredCatalog.length > 0" class="catalog-grid">
          <article
            v-for="item in filteredCatalog"
            :key="item.id"
            class="catalog-card"
            :class="{ 'is-offerable': item.offerAble }"
            @click="handleCardClick(item)"
          >
            <div class="card-thumb">
              <span class="card-tag" :class="item.offerAble ? 'tag-offer' : 'tag-fixed'">
                {{ item.offerAble ? 'Offer-able' : 'Harga Pas' }}
              </span>
              <span class="thumb-label">{{ item.category }}</span>
            </div>

            <div class="card-body">
              <div class="card-head">
                <h2 class="card-title">{{ item.name }}</h2>
              </div>
              <p class="card-price-label">Harga awal {{ formatRupiah(item.startingPrice) }}</p>

              <div v-if="item.offerAble" class="card-meta">
                <span class="card-bid">
                  Bid tertinggi: <strong>{{ formatRupiah(item.highestBid) }}</strong>
                </span>
                <span class="card-timer">{{ formatDuration(item.remainingSeconds) }}</span>
              </div>
              <div v-else class="card-meta">
                <span class="card-bid text-muted">Tidak menerima penawaran</span>
              </div>

              <button
                type="button"
                class="card-action-btn"
                :class="{ 'btn-disabled': !item.offerAble }"
                @click.stop="handleCardClick(item)"
              >
                {{ item.offerAble ? 'Ajukan Offer' : 'Offer Tidak Tersedia' }}
              </button>
            </div>
          </article>
        </div>

        <div v-else class="empty-state">
          Tidak ada item yang cocok dengan pencarian "<strong>{{ searchQuery }}</strong>".
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-inner">
        <span class="footer-left">&copy; Oper</span>
        <a href="#detail" class="footer-link" @click.prevent="showToast('Halaman Detail Catalog')">Detail</a>
        <a href="#contact" class="footer-link" @click.prevent="showToast('Hubungi kami di support@oper.id')">Contact us</a>
      </div>
    </footer>

    <!-- Toast Notification -->
    <transition name="toast-fade">
      <div v-if="toastMessage" class="toast" role="status" aria-live="polite">
        {{ toastMessage }}
      </div>
    </transition>

    <!-- Pop-up Offer Modal -->
    <transition name="modal-fade">
      <div
        v-if="isModalOpen && selectedItem"
        class="modal-backdrop"
        role="dialog"
        aria-modal="true"
        aria-labelledby="offer-modal-title"
        @click.self="closeModal"
      >
        <div class="offer-modal">
          <!-- Modal Header -->
          <div class="modal-header">
            <h2 id="offer-modal-title" class="modal-title">Offer</h2>
            <button
              type="button"
              class="modal-close"
              aria-label="Tutup pop-up offer"
              @click="closeModal"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <line x1="18" y1="6" x2="6" y2="18" />
                <line x1="6" y1="6" x2="18" y2="18" />
              </svg>
            </button>
          </div>

          <!-- Product Summary -->
          <div class="product-row">
            <div class="product-thumb" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="3" width="18" height="18" rx="3" />
                <circle cx="8.5" cy="8.5" r="1.5" />
                <polyline points="21 15 16 10 5 21" />
              </svg>
            </div>
            <div class="product-info">
              <div class="product-name">{{ selectedItem.name }}</div>
              <div class="product-initial-price">
                Harga awal {{ formatRupiah(selectedItem.startingPrice) }}
              </div>
            </div>
          </div>

          <!-- Bidding Info -->
          <div class="bid-status">
            <p class="bid-line">
              Bid tertinggi: <strong>{{ formatRupiah(selectedItem.highestBid) }}</strong>
            </p>
            <p class="bid-line">
              Bidding berakhir:
              <strong class="countdown-text">{{ formatDuration(selectedItem.remainingSeconds) }}</strong>
            </p>
          </div>

          <!-- Offer Form -->
          <form class="offer-form" @submit.prevent="submitOffer">
            <div class="input-wrapper" :class="{ 'has-error': errorMessage }">
              <input
                v-model="offerInputDisplay"
                type="text"
                inputmode="numeric"
                class="offer-input"
                placeholder="Rp ..."
                aria-label="Nominal offer dalam Rupiah"
                @input="onOfferInput"
                @blur="formatInputOnBlur"
              />
              <div class="stepper-controls">
                <button
                  type="button"
                  class="stepper-btn"
                  title="Kurangi penawaran"
                  aria-label="Kurangi nominal offer"
                  @click="decrementOffer"
                >
                  &minus;
                </button>
                <button
                  type="button"
                  class="stepper-btn"
                  title="Tambah penawaran"
                  aria-label="Tambah nominal offer"
                  @click="incrementOffer"
                >
                  +
                </button>
              </div>
            </div>

            <p v-if="errorMessage" class="error-text" role="alert">
              {{ errorMessage }}
            </p>

            <div class="modal-actions">
              <button
                type="submit"
                class="btn-primary"
                :disabled="selectedItem.remainingSeconds <= 0"
              >
                Kirim Offer
              </button>
              <button
                type="button"
                class="btn-secondary"
                @click="closeModal"
              >
                Batal
              </button>
            </div>
          </form>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

const BID_STEP = 50000;

const searchQuery = ref('');
const activeNav = ref('');
const hasUnreadNotif = ref(true);
const toastMessage = ref('');
let toastTimerId = null;

const catalogItems = ref([
  {
    id: 1,
    name: 'Nama barang',
    category: 'Elektronik',
    startingPrice: 1500000,
    highestBid: 1750000,
    remainingSeconds: 2 * 3600 + 14 * 60 + 30, // 02:14:30
    offerAble: true
  },
  {
    id: 2,
    name: 'Kamera Analog Vintage',
    category: 'Koleksi',
    startingPrice: 2200000,
    highestBid: 2450000,
    remainingSeconds: 1 * 3600 + 42 * 60 + 15,
    offerAble: true
  },
  {
    id: 3,
    name: 'Headphone Studio Wireless',
    category: 'Audio',
    startingPrice: 950000,
    highestBid: 950000,
    remainingSeconds: 0,
    offerAble: false
  }
]);

const isModalOpen = ref(true);
const selectedItemId = ref(1);
const offerValue = ref(null);
const offerInputDisplay = ref('');
const errorMessage = ref('');

const selectedItem = computed(() =>
  catalogItems.value.find((item) => item.id === selectedItemId.value) || null
);

const filteredCatalog = computed(() => {
  const q = searchQuery.value.toLowerCase();
  if (!q) return catalogItems.value;
  return catalogItems.value.filter(
    (item) =>
      item.name.toLowerCase().includes(q) ||
      item.category.toLowerCase().includes(q)
  );
});

function formatRupiah(amount) {
  if (typeof amount !== 'number' || Number.isNaN(amount)) return 'Rp ...';
  return 'Rp ' + amount.toLocaleString('id-ID');
}

function formatDuration(totalSeconds) {
  const safe = Math.max(0, Math.floor(totalSeconds));
  const hours = String(Math.floor(safe / 3600)).padStart(2, '0');
  const minutes = String(Math.floor((safe % 3600) / 60)).padStart(2, '0');
  const seconds = String(safe % 60).padStart(2, '0');
  return `${hours}:${minutes}:${seconds}`;
}

function showToast(message) {
  toastMessage.value = message;
  if (toastTimerId) clearTimeout(toastTimerId);
  toastTimerId = setTimeout(() => {
    toastMessage.value = '';
  }, 2800);
}

function openModal(item) {
  if (!item.offerAble) {
    showToast('Catalog ini tidak mendukung fitur Offer');
    return;
  }
  selectedItemId.value = item.id;
  offerValue.value = null;
  offerInputDisplay.value = '';
  errorMessage.value = '';
  isModalOpen.value = true;
}

function closeModal() {
  isModalOpen.value = false;
  errorMessage.value = '';
}

function handleCardClick(item) {
  openModal(item);
}

function resetView() {
  searchQuery.value = '';
  activeNav.value = '';
  openModal(catalogItems.value[0]);
}

function onOfferInput(event) {
  const digitsOnly = event.target.value.replace(/\D/g, '');
  errorMessage.value = '';
  if (!digitsOnly) {
    offerValue.value = null;
    offerInputDisplay.value = '';
    return;
  }
  const numeric = Number(digitsOnly);
  offerValue.value = numeric;
  offerInputDisplay.value = formatRupiah(numeric);
}

function formatInputOnBlur() {
  if (offerValue.value !== null && offerValue.value > 0) {
    offerInputDisplay.value = formatRupiah(offerValue.value);
  } else {
    offerInputDisplay.value = '';
  }
}

function incrementOffer() {
  if (!selectedItem.value) return;
  errorMessage.value = '';
  const base =
    offerValue.value !== null && offerValue.value > 0
      ? offerValue.value
      : selectedItem.value.highestBid;
  const next = base + BID_STEP;
  offerValue.value = next;
  offerInputDisplay.value = formatRupiah(next);
}

function decrementOffer() {
  if (!selectedItem.value) return;
  errorMessage.value = '';
  const base =
    offerValue.value !== null && offerValue.value > 0
      ? offerValue.value
      : selectedItem.value.highestBid + BID_STEP;
  const next = Math.max(0, base - BID_STEP);
  if (next === 0) {
    offerValue.value = null;
    offerInputDisplay.value = '';
  } else {
    offerValue.value = next;
    offerInputDisplay.value = formatRupiah(next);
  }
}

function submitOffer() {
  if (!selectedItem.value) return;

  if (selectedItem.value.remainingSeconds <= 0) {
    errorMessage.value = 'Waktu bidding untuk barang ini sudah berakhir.';
    return;
  }

  if (!offerValue.value || offerValue.value <= 0) {
    errorMessage.value = 'Masukkan nominal penawaran terlebih dahulu.';
    return;
  }

  if (offerValue.value <= selectedItem.value.highestBid) {
    errorMessage.value = `Offer harus lebih tinggi dari ${formatRupiah(
      selectedItem.value.highestBid
    )}.`;
    return;
  }

  selectedItem.value.highestBid = offerValue.value;
  const submittedText = formatRupiah(offerValue.value);
  closeModal();
  showToast(`Offer ${submittedText} berhasil dikirim!`);
}

function handleNavClick(key, message) {
  activeNav.value = activeNav.value === key ? '' : key;
  showToast(message);
}

function handleNotificationClick() {
  hasUnreadNotif.value = false;
  handleNavClick('notif', 'Semua notifikasi telah dibaca');
}

function handleKeydown(event) {
  if (event.key === 'Escape' && isModalOpen.value) {
    closeModal();
  }
}

let countdownTimerId = null;

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
  countdownTimerId = setInterval(() => {
    catalogItems.value.forEach((item) => {
      if (item.offerAble && item.remainingSeconds > 0) {
        item.remainingSeconds -= 1;
      }
    });
  }, 1000);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
  if (countdownTimerId) clearInterval(countdownTimerId);
  if (toastTimerId) clearTimeout(toastTimerId);
});
</script>

<style>
:root {
  --bg-page: #ffffff;
  --bg-surface: #ffffff;
  --bg-subtle: #f8fafb;
  --brand-teal: #3f7883;
  --brand-teal-hover: #32636d;
  --brand-badge-bg: #d3e1e4;
  --brand-badge-text: #2a535b;
  --note-bg: #f6f0e4;
  --note-border: #bfa37e;
  --note-text: #5a4731;
  --text-primary: #111827;
  --text-secondary: #6b7280;
  --border-color: #d1d5db;
  --border-light: #e5e7eb;
  --backdrop-color: rgba(116, 127, 134, 0.56);
  --danger: #dc2626;
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-serif: 'Playfair Display', Georgia, 'Times New Roman', serif;
}

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html,
body {
  height: 100%;
  font-family: var(--font-sans);
  color: var(--text-primary);
  background-color: var(--bg-page);
  -webkit-font-smoothing: antialiased;
}

.app-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* ==================== NAVBAR ==================== */
.navbar {
  border-bottom: 1px solid var(--border-light);
  background-color: var(--bg-surface);
  position: sticky;
  top: 0;
  z-index: 10;
}

.navbar-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 12px 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.brand-logo {
  font-family: var(--font-serif);
  font-size: 26px;
  font-weight: 800;
  color: var(--brand-teal);
  text-decoration: none;
  letter-spacing: -0.02em;
  flex-shrink: 0;
}

.search-box {
  flex: 1;
  max-width: 720px;
  position: relative;
  display: flex;
  align-items: center;
}

.search-icon {
  position: absolute;
  left: 16px;
  width: 17px;
  height: 17px;
  color: #4b5563;
  pointer-events: none;
}

.search-input {
  width: 100%;
  height: 40px;
  padding: 0 38px 0 42px;
  border: 1px solid var(--border-color);
  border-radius: 9999px;
  font-family: inherit;
  font-size: 14px;
  color: var(--text-primary);
  background-color: #ffffff;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.search-input::placeholder {
  color: var(--text-secondary);
}

.search-input:focus {
  border-color: var(--brand-teal);
  box-shadow: 0 0 0 3px rgba(63, 120, 131, 0.12);
}

.search-clear {
  position: absolute;
  right: 12px;
  background: none;
  border: none;
  font-size: 18px;
  color: var(--text-secondary);
  cursor: pointer;
  line-height: 1;
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}

.icon-btn {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  border: none;
  background-color: #e9eef0;
  color: #1f2937;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  position: relative;
  transition: background-color 0.2s, transform 0.15s;
}

.icon-btn svg {
  width: 18px;
  height: 18px;
}

.icon-btn:hover {
  background-color: #dbe4e7;
}

.icon-btn:active {
  transform: scale(0.95);
}

.icon-btn.is-active {
  background-color: var(--brand-badge-bg);
  color: var(--brand-badge-text);
}

.notif-dot {
  position: absolute;
  top: 7px;
  right: 8px;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background-color: #ef4444;
  border: 1.5px solid #e9eef0;
}

/* ==================== MAIN CONTENT ==================== */
.main-content {
  flex: 1;
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 20px 32px 36px;
  display: flex;
  flex-direction: column;
}

.page-meta {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 12px;
}

.badge-counter {
  display: inline-flex;
  align-items: center;
  padding: 4px 11px;
  border-radius: 9999px;
  background-color: var(--brand-badge-bg);
  color: var(--brand-badge-text);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.02em;
}

.badge-note {
  display: inline-flex;
  align-items: center;
  padding: 4px 12px;
  border-radius: 6px;
  background-color: var(--note-bg);
  border: 1px dashed var(--note-border);
  color: var(--note-text);
  font-size: 11px;
  font-weight: 600;
}

.page-title {
  font-family: var(--font-serif);
  font-size: 32px;
  font-weight: 800;
  color: #102430;
  letter-spacing: -0.01em;
  margin-bottom: 20px;
}

.catalog-board {
  flex: 1;
  min-height: 480px;
  border: 1px solid var(--border-color);
  border-radius: 14px;
  padding: 18px;
  background-color: #ffffff;
}

.catalog-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
}

.catalog-card {
  border: 1px solid var(--border-color);
  border-radius: 10px;
  background-color: #ffffff;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
  cursor: pointer;
}

.catalog-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(16, 36, 48, 0.08);
  border-color: #9ca3af;
}

.card-thumb {
  height: 120px;
  background: linear-gradient(135deg, #f3f6f7 0%, #e7eef0 100%);
  border-bottom: 1px solid var(--border-light);
  padding: 12px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.card-tag {
  align-self: flex-start;
  font-size: 11px;
  font-weight: 600;
  padding: 3px 9px;
  border-radius: 9999px;
}

.tag-offer {
  background-color: var(--brand-badge-bg);
  color: var(--brand-badge-text);
}

.tag-fixed {
  background-color: #e5e7eb;
  color: #4b5563;
}

.thumb-label {
  font-size: 12px;
  font-weight: 600;
  color: #6b7280;
}

.card-body {
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.card-title {
  font-size: 15px;
  font-weight: 700;
  color: var(--text-primary);
}

.card-price-label {
  font-size: 13px;
  color: var(--text-secondary);
}

.card-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-top: 4px;
  font-size: 12.5px;
}

.card-timer {
  font-weight: 600;
  color: var(--brand-teal);
  font-variant-numeric: tabular-nums;
}

.text-muted {
  color: var(--text-secondary);
}

.card-action-btn {
  margin-top: 8px;
  height: 34px;
  border-radius: 9999px;
  border: none;
  background-color: var(--brand-teal);
  color: #ffffff;
  font-family: inherit;
  font-size: 12.5px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.card-action-btn:hover:not(.btn-disabled) {
  background-color: var(--brand-teal-hover);
}

.card-action-btn.btn-disabled {
  background-color: #e5e7eb;
  color: #6b7280;
  cursor: not-allowed;
}

.empty-state {
  text-align: center;
  padding: 64px 16px;
  color: var(--text-secondary);
  font-size: 14px;
}

/* ==================== FOOTER ==================== */
.footer {
  border-top: 1px solid var(--border-light);
  background-color: var(--bg-surface);
}

.footer-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 16px 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 12.5px;
  color: #4b5563;
}

.footer-link {
  color: #4b5563;
  text-decoration: none;
  transition: color 0.15s;
}

.footer-link:hover {
  color: var(--brand-teal);
}

/* ==================== POP-UP OFFER MODAL ==================== */
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 50;
  background-color: var(--backdrop-color);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.offer-modal {
  width: 100%;
  max-width: 416px;
  background-color: #ffffff;
  border-radius: 18px;
  padding: 24px 24px 22px;
  box-shadow: 0 22px 48px rgba(15, 23, 42, 0.22);
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 18px;
}

.modal-title {
  font-size: 18px;
  font-weight: 700;
  color: var(--text-primary);
}

.modal-close {
  width: 28px;
  height: 28px;
  border: none;
  background: transparent;
  color: #1f2937;
  cursor: pointer;
  border-radius: 6px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.15s;
}

.modal-close svg {
  width: 18px;
  height: 18px;
}

.modal-close:hover {
  background-color: #f3f4f6;
}

.product-row {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 18px;
}

.product-thumb {
  width: 68px;
  height: 68px;
  flex-shrink: 0;
  border: 1px solid var(--border-color);
  border-radius: 10px;
  background-color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #cbd5e1;
}

.product-thumb svg {
  width: 28px;
  height: 28px;
}

.product-info {
  min-width: 0;
}

.product-name {
  font-size: 15px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.product-initial-price {
  font-size: 13px;
  color: var(--text-secondary);
}

.bid-status {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 16px;
}

.bid-line {
  font-size: 14px;
  color: var(--text-primary);
}

.countdown-text {
  font-variant-numeric: tabular-nums;
}

.offer-form {
  display: flex;
  flex-direction: column;
}

.input-wrapper {
  display: flex;
  align-items: center;
  height: 46px;
  border: 1px solid var(--border-color);
  border-radius: 10px;
  padding: 0 10px 0 14px;
  background-color: #ffffff;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.input-wrapper:focus-within {
  border-color: var(--brand-teal);
  box-shadow: 0 0 0 3px rgba(63, 120, 131, 0.14);
}

.input-wrapper.has-error {
  border-color: var(--danger);
  box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.12);
}

.offer-input {
  flex: 1;
  min-width: 0;
  border: none;
  outline: none;
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
  background: transparent;
}

.offer-input::placeholder {
  color: #9ca3af;
}

.stepper-controls {
  display: flex;
  align-items: center;
  gap: 4px;
  margin-left: 8px;
}

.stepper-btn {
  width: 26px;
  height: 26px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: #6b7280;
  font-size: 16px;
  font-weight: 500;
  line-height: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background-color 0.15s, color 0.15s;
}

.stepper-btn:hover {
  background-color: #f3f4f6;
  color: var(--text-primary);
}

.error-text {
  margin-top: 8px;
  font-size: 12.5px;
  color: var(--danger);
}

.modal-actions {
  margin-top: 16px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.btn-primary,
.btn-secondary {
  width: 100%;
  height: 44px;
  border-radius: 9999px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.18s, border-color 0.18s, transform 0.12s;
}

.btn-primary {
  border: none;
  background-color: var(--brand-teal);
  color: #ffffff;
}

.btn-primary:hover:not(:disabled) {
  background-color: var(--brand-teal-hover);
}

.btn-primary:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.btn-secondary {
  border: 1px solid var(--border-color);
  background-color: #ffffff;
  color: var(--text-primary);
}

.btn-secondary:hover {
  background-color: #f9fafb;
  border-color: #9ca3af;
}

.btn-primary:active:not(:disabled),
.btn-secondary:active {
  transform: scale(0.99);
}

/* ==================== TOAST & TRANSITIONS ==================== */
.toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 60;
  background-color: #102430;
  color: #ffffff;
  padding: 10px 18px;
  border-radius: 9999px;
  font-size: 13px;
  font-weight: 500;
  box-shadow: 0 10px 24px rgba(15, 23, 42, 0.25);
}

.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.2s ease;
}

.modal-fade-enter-active .offer-modal,
.modal-fade-leave-active .offer-modal {
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}

.modal-fade-enter-from .offer-modal,
.modal-fade-leave-to .offer-modal {
  opacity: 0;
  transform: scale(0.96) translateY(6px);
}

.toast-fade-enter-active,
.toast-fade-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.toast-fade-enter-from,
.toast-fade-leave-to {
  opacity: 0;
  transform: translate(-50%, 10px);
}

/* ==================== RESPONSIVE ==================== */
@media (max-width: 900px) {
  .catalog-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .navbar-inner {
    padding: 12px 16px;
    flex-wrap: wrap;
    gap: 12px;
  }

  .search-box {
    order: 3;
    flex-basis: 100%;
  }

  .main-content {
    padding: 16px;
  }

  .catalog-grid {
    grid-template-columns: 1fr;
  }

  .footer-inner {
    padding: 14px 16px;
  }
}
</style>

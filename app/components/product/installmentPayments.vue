<script setup>
const props = defineProps({
  price: { type: [Number, String], default: 0 },
});

const numericPrice = computed(() => Number(props.price) || 0);

// قسط اول = ۲۵٪ مبلغ کل (قابل تنظیم)
const firstInstallment = computed(() =>
  Math.round(numericPrice.value / 4)
);

const installmentPlans = [
  {
    key: "torob",
    title: "ترب‌پی",
    subtitle: "پرداخت ۴ قسطه",
    logo: "/images/torobpaylogo.webp",
    available: true,
  },
  {
    key: "snapp",
    title: "اسنپ‌پی",
    subtitle: "پرداخت ۴ قسطه",
    logo: "/images/snapppay.webp",
    available: false,
  },
  {
    key: "digi",
    title: "دیجی‌پی",
    subtitle: "پرداخت ۴ قسطه",
    logo: "/images/digipay.webp",
    available: false,
  },
];

const formatPrice = (value) =>
  new Intl.NumberFormat("fa-IR").format(value) + " تومان";

/* ============================================================
   باز/بسته شدن لیست درگاه‌ها در موبایل
   ============================================================ */
const showPlans = ref(false);
const isMobile = ref(false);

const checkMobile = () => {
  if (typeof window === "undefined") return;
  isMobile.value = window.innerWidth < 1024;
};

onMounted(() => {
  checkMobile();
  window.addEventListener("resize", checkMobile);
});

onUnmounted(() => {
  window.removeEventListener("resize", checkMobile);
});

// وقتی از موبایل به دسکتاپ سوئیچ شد، حالت باز/بسته ریست شود
watch(isMobile, (mobile) => {
  if (!mobile) showPlans.value = false;
});

// آیا لیست درگاه‌ها نمایش داده شود؟
const plansVisible = computed(() => !isMobile.value || showPlans.value);
</script>

<template>
  <aside class="jb-installment-card">
    <div class="jb-installment-header">
      <span class="jb-installment-badge">پرداخت اقساطی</span>
      <h3 class="jb-installment-title">خرید ۴ قسطی</h3>
      <p class="jb-installment-desc">بدون نیاز به چک یا ضامن</p>
    </div>

    <!-- قسط اول -->
    <div class="jb-first-installment">
      <span class="jb-first-label">قسط اول</span>
      <span class="jb-first-value">{{ formatPrice(firstInstallment) }}</span>
    </div>

    <!-- دکمه باز/بسته (فقط موبایل) -->
    <button
      v-if="isMobile"
      type="button"
      class="jb-installment-toggle"
      :aria-expanded="showPlans"
      @click="showPlans = !showPlans"
    >
      <span>{{ showPlans ? "بستن سرویس ها" : "سرویس های اقساطی" }}</span>
      <svg
        class="jb-toggle-icon"
        :class="{ 'is-open': showPlans }"
        width="18"
        height="18"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2.4"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path d="M6 9l6 6 6-6" />
      </svg>
    </button>

    <!-- لیست درگاه‌ها -->
    <ul v-show="plansVisible" class="jb-installment-list">
      <li
        v-for="plan in installmentPlans"
        :key="plan.key"
        class="jb-installment-item"
        :class="{ 'is-disabled': !plan.available }"
      >
        <div class="jb-installment-logo">
          <img :src="plan.logo" :alt="plan.title" loading="lazy" />
        </div>

        <div class="jb-installment-info">
          <span class="jb-installment-name">{{ plan.title }}</span>
          <span class="jb-installment-sub">{{ plan.subtitle }}</span>
        </div>

        <span v-if="!plan.available" class="jb-coming-soon">به زودی</span>
      </li>
    </ul>

    <!-- متن پایانی (فقط وقتی لیست باز است) -->
    <p v-show="plansVisible" class="jb-installment-note">
      * با پرداخت قسط اول محصول برای شما ارسال خواهد شد.
    </p>
  </aside>
</template>

<style scoped>
.jb-installment-card {
  position: sticky;
  top: 90px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 20px;
  border-radius: 24px;
  background: linear-gradient(160deg, #fff 0%, var(--jb-pink-50, #fff5fa) 100%);
  border: 2px solid var(--jb-pink-200, #f8d7e5);
  box-shadow: 0 12px 30px rgba(214, 51, 132, 0.1);
}

.jb-installment-header {
  display: flex;
  flex-direction: column;
  gap: 4px;
  text-align: center;
}

.jb-installment-badge {
  align-self: center;
  padding: 4px 12px;
  font-size: 0.7rem;
  font-weight: 800;
  color: #fff;
  background: linear-gradient(135deg, var(--jb-pink-500, #ec4899), var(--jb-fuchsia, #d946ef));
  border-radius: 999px;
}

.jb-installment-title {
  margin: 6px 0 0;
  font-size: 1.05rem;
  font-weight: 900;
  color: var(--jb-fuchsia, #d946ef);
}

.jb-installment-desc {
  margin: 0;
  font-size: 0.75rem;
  color: #7a6875;
}

.jb-first-installment {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  padding: 14px;
  border-radius: 18px;
  background: rgba(236, 72, 153, 0.08);
  border: 1.5px dashed var(--jb-pink-300, #f4b3cd);
}

.jb-first-label {
  font-size: 0.72rem;
  font-weight: 700;
  color: #a05a80;
}

.jb-first-value {
  font-size: 1.05rem;
  font-weight: 900;
  color: var(--jb-fuchsia, #d946ef);
}

/* ===== دکمه باز/بسته (موبایل) ===== */
.jb-installment-toggle {
  display: none; /* در دسکتاپ مخفی */
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  padding: 10px 14px;
  font-size: 0.8rem;
  font-weight: 800;
  color: var(--jb-fuchsia, #d946ef);
  background: rgba(236, 72, 153, 0.08);
  border: 1.5px solid var(--jb-pink-300, #f4b3cd);
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.25s ease;
}

.jb-installment-toggle:hover {
  background: rgba(236, 72, 153, 0.14);
}

.jb-toggle-icon {
  transition: transform 0.25s ease;
}

.jb-toggle-icon.is-open {
  transform: rotate(180deg);
}

/* ===== لیست درگاه‌ها ===== */
.jb-installment-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.jb-installment-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 16px;
  background: #fff;
  border: 1.5px solid var(--jb-pink-200, #f8d7e5);
  transition: all 0.25s ease;
}

.jb-installment-item:hover:not(.is-disabled) {
  border-color: var(--jb-pink-400, #ec87b0);
  transform: translateY(-2px);
  box-shadow: 0 8px 18px rgba(214, 51, 132, 0.15);
}

.jb-installment-item.is-disabled {
  opacity: 0.55;
  filter: grayscale(0.6);
}

.jb-installment-logo {
  flex-shrink: 0;
  width: 42px;
  height: 42px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  background: #fdf2f8;
  overflow: hidden;
}

.jb-installment-logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.jb-installment-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2px;
  min-width: 0;
}

.jb-installment-name {
  font-size: 0.85rem;
  font-weight: 800;
  color: #3d2b36;
}

.jb-installment-sub {
  font-size: 0.7rem;
  color: #8a7684;
}

.jb-coming-soon {
  flex-shrink: 0;
  padding: 3px 8px;
  font-size: 0.65rem;
  font-weight: 800;
  color: #b06a8c;
  background: #fde8f1;
  border-radius: 999px;
  white-space: nowrap;
}

.jb-installment-note {
  margin: 0;
  font-size: 0.65rem;
  line-height: 1.6;
  color: #9a8694;
  text-align: center;
}

/* ===== ریسپانسیو ===== */
@media (max-width: 1023px) {
  .jb-installment-card {
    position: static;
  }
  .jb-installment-toggle {
    display: inline-flex;
  }
}
</style>
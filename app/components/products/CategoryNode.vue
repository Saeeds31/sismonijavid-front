<template>
  <div class="jb-cat-node">
    <label
      class="jb-cat-item"
      :class="{ 'is-checked': localSelectedCategories.includes(item.id) }"
    >
      <!-- دکمه باز/بسته فرزندان -->
      <button
        v-if="hasChildren"
        type="button"
        class="jb-cat-toggle"
        :class="{ 'is-open': isOpen }"
        @click.prevent.stop="toggleOpen"
      >
        <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5"
            d="M19 9l-7 7-7-7" />
        </svg>
      </button>

      <span class="jb-cat-item-title">{{ item.title }}</span>

      <span class="jb-cat-checkbox">
        <input type="checkbox" :value="item.id" v-model="localSelectedCategories" />
        <span class="jb-cat-checkmark">
          <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3.5"
              d="M5 13l4 4L19 7" />
          </svg>
        </span>
      </span>
    </label>
    <!-- فرزندان -->
    <transition name="jb-collapse">
      <div v-show="isOpen" class="jb-cat-children">
        <CategoryNode
          v-for="child in item.children"
          :key="child.id"
          :item="child"
          :selected="selected"
          :selected-path="selectedPath"
          :level="level + 1"
          @update:selected="$emit('update:selected', $event)"
        />
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed, watch } from "vue";

const props = defineProps({
  item: { type: Object, required: true },
  selected: { type: Array, default: () => [] },
  selectedPath: { type: Set, default: () => new Set() },
  level: { type: Number, default: 0 },
});

const emit = defineEmits(["update:selected"]);

const localSelectedCategories = computed({
  get: () => props.selected,
  set: (val) => emit("update:selected", val),
});

const hasChildren = computed(
  () => Array.isArray(props.item.children) && props.item.children.length > 0
);

// پیش‌فرض: اگر این گره در مسیر انتخاب‌شده باشد باز، وگرنه بسته
const isOpen = ref(props.selectedPath.has(props.item.id));

watch(
  () => props.selectedPath,
  (path) => {
    if (path.has(props.item.id)) isOpen.value = true;
  }
);

function toggleOpen() {
  isOpen.value = !isOpen.value;
}
</script>

<style scoped>
/* همه استایل‌های مربوط به گره دسته — اینجا چون scoped است، روی خود عناصر اعمال می‌شود */
.jb-cat-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
  user-select: none;
}

.jb-cat-item:hover {
  background: var(--jb-pink-50);
}

.jb-cat-item.is-checked {
  background: linear-gradient(135deg, #ffeaf2, #ffe0eb);
}

.jb-cat-item-title {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--jb-text-soft);
  transition: color 0.2s ease;
  flex: 1;
  min-width: 0;
}

.jb-cat-item.is-checked .jb-cat-item-title {
  color: var(--jb-fuchsia);
  font-weight: 800;
}

/* چک‌باکس سفارشی */
.jb-cat-checkbox {
  position: relative;
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}

.jb-cat-checkbox input {
  position: absolute;
  opacity: 0;
  inset: 0;
  cursor: pointer;
  z-index: 2;
}

.jb-cat-checkmark {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  border: 2px solid var(--jb-pink-300);
  background: #fff;
  color: transparent;
  transition: all 0.2s ease;
}

.jb-cat-checkbox input:checked+.jb-cat-checkmark {
  background: linear-gradient(135deg, var(--jb-pink-500), var(--jb-fuchsia));
  border-color: transparent;
  color: #fff;
  box-shadow: 0 4px 10px rgba(214, 51, 132, 0.35);
}

/* دکمه باز/بسته فرزندان — هم‌رنگ تم اولیه */
.jb-cat-toggle {
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  background: var(--jb-pink-100);
  color: var(--jb-pink-700);
  border: 1.5px solid var(--jb-pink-200);
  transition: all 0.25s ease;
  cursor: pointer;
  flex-shrink: 0;
  padding: 0;
}

.jb-cat-toggle.is-open {
  transform: rotate(180deg);
  background: linear-gradient(135deg, var(--jb-pink-500), var(--jb-fuchsia));
  color: #fff;
  border-color: transparent;
  box-shadow: 0 4px 12px rgba(214, 51, 132, 0.3);
}

/* فرزندان تودرتو */
.jb-cat-children {
  display: flex;
  flex-direction: column;
  padding-inline-start: 14px;
  margin-inline-start: 10px;
  border-inline-start: 2px dashed var(--jb-pink-200);
  overflow: hidden;
}

/* انیمیشن باز/بسته فرزندان */
.jb-collapse-enter-active,
.jb-collapse-leave-active {
  transition: all 0.3s ease;
  max-height: 1000px;
  overflow: hidden;
}

.jb-collapse-enter-from,
.jb-collapse-leave-to {
  opacity: 0;
  max-height: 0;
  padding-top: 0;
  padding-bottom: 0;
}
</style>
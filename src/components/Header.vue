<template>
  <header class="border-gray-200 bg-white p-5 sm:p-10">
    <div class="flex items-center justify-between">
      <div class="flex items-center gap-3 sm:gap-10">
        <img src="@/assets/images/Логотип.png" alt="логотип" class="w-30 lg:w-40" />
        <nav class="hidden md:flex items-center gap-3">
          <button
            class="px-4 py-2 rounded-full text-sm font-medium bg-[var(--gray-color)] hover:opacity-90"
          >
            Сервера
          </button>
          <div class="relative">
            <button
              class="px-4 py-2 rounded-full text-[var(--gray-black-text)] text-sm font-medium bg-[var(--unactive-color)] hover:opacity-90 flex items-center gap-2"
            >
              Счета
              <span
                class="absolute -top-1 -right-1 text-xs bg-blue-500 text-white rounded-full px-1"
                >1</span
              >
            </button>
          </div>
          <button
            class="px-4 py-2 rounded-full text-sm font-medium bg-blue-600 text-white hover:opacity-90"
          >
            Заказать
          </button>
        </nav>
      </div>

      <div class="relative flex items-center gap-2">
        <div
          class="flex items-center rounded-full bg-[var(--white-gray-color)]  cursor-pointer transition hover:opacity-90"
          @click="toggleMenu"
        >
        <div class="w-11 h-11 rounded-full overflow-hidden flex items-center bg-[var(--ava-color)] justify-center">
          <img
              src="@/assets/images/аватар.png"
              alt="avatar"
              class="w-6 h-8 object-cover"
          />
        </div>

        <div
            class="flex w-6 h-6 rounded-full  text-black sm:hidden items-center justify-center ml-2"
          >
            <svg
              :class="['w-4 h-4 transition-transform', { 'rotate-180': menuOpen }]"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </div>
        </div>

        <button
          @click="toggleMenu"
          class="hidden md:flex items-center gap-1 px-4 py-2 rounded-full text-sm font-medium bg-gray-100 hover:opacity-90"
        >
          Евгений Фадеев
          <svg
            :class="['w-4 h-4 transition-transform', { 'rotate-180': menuOpen }]"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>

        <button
        @click="toggleBurger"
        class="flex md:hidden items-center p-2 rounded-lg hover:bg-gray-100"
        >
        <svg
            v-if="!burgerOpen"
            xmlns="http://www.w3.org/2000/svg"
            class="h-6 w-6 text-gray-700"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
        >
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg
            v-else
            xmlns="http://www.w3.org/2000/svg"
            class="h-6 w-6 text-gray-700"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
        >
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M6 18L18 6M6 6l12 12" />
        </svg>
        </button>

        <div
          v-if="menuOpen"
          class="absolute right-0 top-12 bg-white border border-gray-200 shadow-lg rounded-xl w-40 z-50"
        >
          <ul class="flex flex-col text-sm">
            <li>
              <button class="w-full text-left px-4 py-2 hover:bg-gray-100 rounded-t-xl">
                Профиль
              </button>
            </li>
            <li>
              <button class="w-full text-left px-4 py-2 hover:bg-gray-100 rounded-b-xl">
                Выйти
              </button>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <transition name="slide-fade">
      <div
        v-if="burgerOpen"
        class="md:hidden mt-4 flex justify-center gap-3 bg-white rounded-xl p-4"
      >
        <button class="px-4 py-2 rounded-full text-sm font-medium bg-[var(--gray-color)] hover:opacity-90">
          Сервера
        </button>
        <button
          class="px-4 py-2 rounded-full text-sm text-[var(--gray-black-text)] font-medium bg-[var(--unactive-color)] hover:opacity-90 flex items-center gap-2 relative"
        >
          Счета
          <span
            class="absolute -top-1 -right-1 text-xs bg-blue-500 text-white rounded-full px-1"
            >1</span
          >
        </button>
        <button class="px-4 py-2 rounded-full text-sm font-medium bg-blue-600 text-white hover:opacity-90">
          Заказать
        </button>
        <hr />
      </div>
    </transition>
  </header>
</template>

<script setup>
import { ref } from "vue";

const menuOpen = ref(false);
const burgerOpen = ref(false);

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value;
};

const toggleBurger = () => {
  burgerOpen.value = !burgerOpen.value;
};
</script>

<style>
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.3s ease;
}
.slide-fade-enter-from,
.slide-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
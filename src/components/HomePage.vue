<template>
  <div class="px-5 sm:px-10">
    <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-3 mb-4">
      <div class="flex flex-row flex-wrap items-center gap-2 sm:gap-3">
        <div class="text-2xl sm:text-4xl font-base">Здравствуйте, Евгений!</div>
        <img src="../assets/images/рука.png" alt="рука" class="w-7 sm:w-10 md:w-12" />
      </div>

      <label
        class="hidden lg:flex items-center gap-2 cursor-pointer mt-2 md:mt-0 p-2 rounded-2xl bg-[var(--white-gray-color)] w-full sm:w-auto"
      >
        <input
          type="checkbox"
          class="w-4 h-4 bg-[var(--gray-color)] accent-[var(--blue-color)] rounded appearance-none checked:bg-[var(--blue-color)] checked:border-transparent border border-gray-300"
          v-model="onlyActive"
        />
        <p class="text-sm">Показать только активные</p>
      </label>
    </div>

    <div class="text-gray-500 mb-4 text-sm md:text-base">
      Давайте посмотрим ваши данные по серверам
    </div>

    <div class="flex flex-col  sm:mx-0 sm:flex-row flex-wrap gap-2 sm:gap-0">
      <button
      class="font-bold"
        v-for="filter in filters"
        :key="filter.key"
        @click="currentFilter = filter.key"
        :class="[
          'transition-all duration-150 flex items-center px-3 sm:px-4 md:px-6 py-2 md:py-3 gap-2 md:gap-3 border border--[var(--white-gray-color)]',
          'rounded-lg sm:rounded-t-xl',
          currentFilter === filter.key
            ? 'bg-[var(--white-gray-color)] text-black border-none'
            : 'bg-white border-[var(--white-gray-color)] text-gray-700',
          'hover:bg-[#0077FF] hover:text-white '
        ]"
      >
        <span class="text-sm sm:text-base md:text-lg font-bold">{{ filter.count }}</span>
        <span class="text-xs md:text-sm font-bold">{{ filter.label }}</span>
            <div class="flex">
              <img
                v-for="(icon, index) in filter.icons"
                :key="index"
                :src="icon"
                alt=""
                class="object-contain w-8 sm:w-7 sm:h-6 md:w-10 md:h-8"
              />
            </div>
      </button>
    </div>
  </div>

  <div class="flex flex-col-reverse lg:grid px-4 md:px-10 gap-6 bg-[var(--white-gray-color)] p-4 md:p-10 rounded-3xl lg:grid-cols-3">

    <div class="lg:col-span-2 flex flex-col gap-6">
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 flex-grow">
        <ServerCard
          v-for="(server, index) in filteredServers"
          :key="index"
          :server="server"
        />
      </div>

      <button
        class="max-w-116 px-4 md:px-6 py-4 md:py-6 rounded-xl border-2 border-dashed border-blue-300 bg-gradient-to-r from-[#e8f0ff] to-white flex flex-col items-center justify-center hover:shadow-md transition"
      >
        <div
          class="w-7 h-7 md:w-8 md:h-8 flex items-center justify-center rounded-full bg-[#3C8CFF] text-white text-lg md:text-xl mb-1"
        >
          +
        </div>
        <div class="text-xs md:text-sm text-black font-medium">
          Создать новый сервер
        </div>
      </button>
    </div>

    <div class="lg:col-span-1 flex flex-col gap-4">
      <label
        class="block lg:hidden flex items-center gap-2 cursor-pointer p-2 rounded-2xl bg-[var(--white-gray-color)] w-full"
      >
        <input
          type="checkbox"
          class="accent-[var(--blue-color)]"
          v-model="onlyActive"
        />
        <p class="text-sm">Показать только активные</p>
      </label>

      <div class="w-full h-auto md:h-80 rounded-3xl relative overflow-hidden bg-[#0077FF] shadow-md text-white p-5 flex flex-col justify-between">
        <div class="absolute top-0 right-0 w-28 sm:w-40 md:w-70 h-28 sm:h-40 md:h-60 bg-white opacity-10 rounded-full translate-x-1/3 -translate-y-1/3"></div>
        <div class="absolute bottom-0 right-[-20px] w-24 sm:w-32 md:w-50 h-20 sm:h-24 md:h-40 bg-white opacity-10 rounded-full"></div>

        <div>
          <div class="text-xs font-medium opacity-90 tracking-wide mb-2">
            ВСЕГО 3 УСЛУГИ НА СУММУ
          </div>
          <div class="text-xl sm:text-2xl md:text-4xl font-bold leading-snug">
            44&nbsp;600 <span class="text-xs sm:text-sm md:text-base font-normal">₽/мес</span>
          </div>
        </div>

        <div class="bg-white/10 p-3 rounded-xl backdrop-blur-sm mt-4">
          <div class="text-sm opacity-90 mb-2">Ожидает оплаты</div>
          <div class="flex items-center justify-between flex-wrap gap-2">
            <div class="text-base sm:text-lg font-semibold">21&nbsp;800 ₽</div>
            <button
              class="text-xs sm:text-sm font-semibold px-3 sm:px-4 py-1.5 sm:py-2 bg-white text-[#0077FF] hover:bg-gray-100 rounded-full transition"
            >
              Оплатить
            </button>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import ServerCard from './ServerCard.vue'

import serverSIcon from '@/assets/images/server-s.png'
import serverAIcon from '@/assets/images/server-a.png'


const onlyActive = ref(false)
const currentFilter = ref('all')

const servers = ref([
  {
    name: 'Dev_serv',
    type: 'Revit Server 2022',
    created: '14.03.2025',
    paidTill: '15.03.2026',
    plan: 'Pro-3',
    site: 'www.website.ru',
    location: 'Москва',
    price: 22800,
    status: 'Активен',
    icon: serverSIcon,
  },
  {
    name: 'Dev_serv2223...',
    type: 'Revit Accelerator 2022',
    created: '14.03.2025',
    paidTill: '15.03.2026',
    plan: 'Pro-3',
    site: 'www.website.ru',
    location: 'Москва',
    price: 21800,
    status: 'Ожидает оплаты',
    icon: serverAIcon,
  },
])

const filters = computed(() => [
  {
    key: 'all',
    label: 'Все сервера',
    count: servers.value.length,
    icons: [serverAIcon, serverSIcon],
  },
  {
    key: 'revit',
    label: 'Revit Server',
    count: servers.value.filter((s) =>
      s.type.includes('Revit Server')
    ).length,
    icons: [serverSIcon],
  },
  {
    key: 'accelerator',
    label: 'Revit Accelerator',
    count: servers.value.filter((s) =>
      s.type.includes('Accelerator')
    ).length,
    icons: [serverAIcon],
  },
])

const filteredServers = computed(() => {
  let list = [...servers.value]

  if (onlyActive.value) {
    list = list.filter((s) => s.status === 'Активен')
  }

  if (currentFilter.value === 'revit') {
    return list.filter((s) => s.type.includes('Revit Server'))
  }

  if (currentFilter.value === 'accelerator') {
    return list.filter((s) => s.type.includes('Accelerator'))
  }

  return list
})

const totalAmount = computed(() =>
  filteredServers.value.reduce((sum, s) => sum + s.price, 0)
)
</script>
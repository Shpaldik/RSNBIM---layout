<template>
  <div
  v-if="server"
  class="relative flex flex-col justify-between w-full bg-white rounded-4xl p-4 sm:p-6 shadow-md"
>
    <div class="flex flex-col sm:flex-row justify-between items-start gap-2 sm:gap-0">
      <div>
        <h3 class="text-2xl sm:text-3xl font-semibold">{{ server.name }}</h3>
        <p class="text-lg sm:text-xl font-medium">{{ server.type }}</p>
      </div>
      <span
        class="text-xs font-medium px-3 py-1 rounded-full"
        :class="{
          'bg-green-100 text-[var(--dark-green-color)]': server.status === 'Активен',
          'bg-red-100 text-red-600': server.status === 'Ожидает оплаты'
        }"
      >
        ● {{ server.status }}
      </span>
    </div>

    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mt-4">
      <div class="flex-1 grid grid-cols-2 gap-y-1 text-sm sm:text-base text-gray-800 w-full">
        <div class="text-gray-500">Создан:</div>
        <div>{{ server.created }}</div>

        <div class="text-gray-500">Оплачен до:</div>
        <div>{{ server.paidTill }}</div>

        <div class="text-gray-500">Тариф:</div>
        <div>{{ server.plan }}</div>

        <div class="text-gray-500">Локация:</div>
        <div>{{ server.location }}</div>

        <div class="col-span-2 mt-2 break-words">
          <a
            :href="`https://${server.site}`"
            target="_blank"
            class="text-sm sm:text-base text-blue-600 underline"
          >
            {{ server.site }}
          </a>
        </div>
      </div>

      <div class="flex flex-col items-center justify-center sm:items-end text-right w-full sm:flex-shrink-0 sm:w-fit">        
        <img
          v-if="server.icon"
          :src="server.icon"
          alt="icon"
          class="w-24 sm:w-30 object-contain mb-2 sm:mt-10"
        />
        <div class="text-xl sm:text-2xl font-bold text-black">
          {{ server.price.toLocaleString() }}
          <span class="text-sm font-normal text-gray-500">₽/мес</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  server: {
    type: Object,
    required: false, 
  },
})

const server = props.server

const statusClass = computed(() => {
  if (!server) return ''
  switch (server.status) {
    case 'Активен':
      return 'bg-green-100 text-green-700'
    case 'Ожидает оплаты':
      return 'bg-red-100 text-red-600'
    default:
      return 'bg-gray-100 text-gray-500'
  }
})
</script>
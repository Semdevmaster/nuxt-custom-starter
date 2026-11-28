<script setup lang="ts">
useSeoMeta({
  title: 'Nuxt UI — демо',
  description: 'Демонстрационные страницы компонентов Nuxt UI.',
})
</script>

<template>
  <main
    class="mx-auto flex min-h-screen w-full max-w-4xl flex-col justify-center gap-6 px-4 py-12 sm:px-6"
  >
    <div class="flex items-center justify-between gap-4">
      <h1 class="text-default text-3xl font-semibold">Nuxt UI</h1>
      <UColorModeButton aria-label="Переключить светлую и тёмную тему" />
    </div>
    <p class="text-muted max-w-prose">
      Подключён модуль <code class="font-mono">@nuxt/ui</code>: компоненты доступны без импортов,
      стили — через <code class="font-mono">app/assets/css/main.css</code>.
    </p>
    <div class="flex flex-wrap items-center gap-3">
      <UButton
        label="Пример кнопки UButton"
        trailing-icon="i-lucide-arrow-right"
        to="/button-demo"
        class="transition active:scale-[0.97]"
      />
      <UButton
        label="Документация"
        color="neutral"
        variant="outline"
        trailing-icon="i-lucide-book-open"
        to="https://ui.nuxt.com"
        target="_blank"
      />
    </div>
  </main>
</template>

<script setup lang="ts">
import type { ButtonProps } from '@nuxt/ui'

type Color = NonNullable<ButtonProps['color']>
type Variant = NonNullable<ButtonProps['variant']>
type Size = NonNullable<ButtonProps['size']>

useSeoMeta({
  title: 'UButton — пример из Nuxt UI',
  description:
    'Интерактивный пример компонента UButton из Nuxt UI: цвета, варианты, размеры, иконки, загрузка.',
})

const colorItems: { label: string; value: Color }[] = [
  { label: 'primary', value: 'primary' },
  { label: 'secondary', value: 'secondary' },
  { label: 'success', value: 'success' },
  { label: 'info', value: 'info' },
  { label: 'warning', value: 'warning' },
  { label: 'error', value: 'error' },
  { label: 'neutral', value: 'neutral' },
]

const variantItems: { label: string; value: Variant }[] = [
  { label: 'solid', value: 'solid' },
  { label: 'outline', value: 'outline' },
  { label: 'soft', value: 'soft' },
  { label: 'subtle', value: 'subtle' },
  { label: 'ghost', value: 'ghost' },
  { label: 'link', value: 'link' },
]

const sizeItems: { label: string; value: Size }[] = [
  { label: 'xs', value: 'xs' },
  { label: 'sm', value: 'sm' },
  { label: 'md', value: 'md' },
  { label: 'lg', value: 'lg' },
  { label: 'xl', value: 'xl' },
]

const colors: Color[] = ['primary', 'secondary', 'success', 'info', 'warning', 'error', 'neutral']
const variants: Variant[] = ['solid', 'outline', 'soft', 'subtle', 'ghost', 'link']
const sizes: Size[] = ['xs', 'sm', 'md', 'lg', 'xl']

const color = ref<Color>('primary')
const variant = ref<Variant>('solid')
const size = ref<Size>('md')
const icon = ref(true)
const square = ref(false)
const block = ref(false)
const disabled = ref(false)
const loading = ref(false)

const toast = useToast()

// Имитация запроса к серверу: `loading-auto` сам блокирует кнопку на время промиса.
async function save() {
  await new Promise((resolve) => setTimeout(resolve, 1500))

  toast.add({
    title: 'Изменения сохранены',
    description: 'Завершено за 1,5 с.',
    icon: 'i-lucide-circle-check',
  })
}

const snippet = computed(() => {
  const attrs = ['label="Кнопка"']
  if (color.value !== 'primary') attrs.push(`color="${color.value}"`)
  if (variant.value !== 'solid') attrs.push(`variant="${variant.value}"`)
  if (size.value !== 'md') attrs.push(`size="${size.value}"`)
  if (icon.value) attrs.push('icon="i-lucide-rocket"')
  if (square.value) attrs.push('square')
  if (block.value) attrs.push('block')
  if (disabled.value) attrs.push('disabled')
  if (loading.value) attrs.push('loading')
  return `<UButton\n  ${attrs.join('\n  ')}\n/>`
})
</script>

<template>
  <main class="mx-auto w-full max-w-4xl px-4 py-10 sm:px-6">
    <header class="flex flex-wrap items-center justify-between gap-4">
      <div>
        <h1 class="text-default text-2xl font-semibold">
          Компонент <code class="font-mono">UButton</code>
        </h1>
        <p class="text-muted mt-1 text-sm">
          Примеры Nuxt UI v4: песочница, цвета, варианты, размеры, иконки и состояния.
        </p>
      </div>
      <div class="flex items-center gap-2">
        <UButton
          label="На главную"
          color="neutral"
          variant="outline"
          trailing-icon="i-lucide-arrow-left"
          to="/"
        />
        <UColorModeButton aria-label="Переключить светлую и тёмную тему" />
      </div>
    </header>

    <UCard class="mt-8" title="Песочница" description="Меняйте пропсы и копируйте готовый код.">
      <div class="flex flex-wrap gap-3">
        <label class="text-muted flex min-w-36 flex-col gap-1 text-sm">
          <span>Цвет</span>
          <USelect v-model="color" :items="colorItems" />
        </label>
        <label class="text-muted flex min-w-36 flex-col gap-1 text-sm">
          <span>Вариант</span>
          <USelect v-model="variant" :items="variantItems" />
        </label>
        <label class="text-muted flex min-w-28 flex-col gap-1 text-sm">
          <span>Размер</span>
          <USelect v-model="size" :items="sizeItems" />
        </label>
      </div>

      <div class="mt-4 flex flex-wrap gap-x-6 gap-y-3">
        <USwitch v-model="icon" label="icon" />
        <USwitch v-model="square" label="square" />
        <USwitch v-model="block" label="block" />
        <USwitch v-model="disabled" label="disabled" />
        <USwitch v-model="loading" label="loading" />
      </div>

      <div class="border-default mt-6 rounded-lg border border-dashed p-6">
        <!-- `transition` + `active:scale` дают отклик на нажатие, кольцо фокуса берётся из темы Nuxt UI -->
        <UButton
          class="transition active:scale-[0.97]"
          :label="square ? '' : 'Кнопка'"
          :color="color"
          :variant="variant"
          :size="size"
          :icon="icon ? 'i-lucide-rocket' : undefined"
          :square="square"
          :block="block"
          :disabled="disabled"
          :loading="loading"
          :aria-label="square ? 'Кнопка' : undefined"
        />
      </div>

      <pre class="bg-elevated text-muted mt-4 overflow-x-auto rounded-lg p-4 font-mono text-sm">{{
        snippet
      }}</pre>

      <UButton
        class="mt-4"
        label="Сохранить"
        icon="i-lucide-cloud-upload"
        loading-auto
        @click="save"
      />
    </UCard>

    <section class="mt-8 grid gap-6 sm:grid-cols-2">
      <UCard title="Цвет" description="Пропс color.">
        <div class="flex flex-wrap items-center gap-3">
          <UButton v-for="item in colors" :key="item" :color="item" :label="item" />
        </div>
      </UCard>

      <UCard title="Вариант" description="Пропс variant.">
        <div class="flex flex-wrap items-center gap-3">
          <UButton
            v-for="item in variants"
            :key="item"
            color="neutral"
            :variant="item"
            :label="item"
          />
        </div>
      </UCard>

      <UCard title="Размер" description="Пропс size.">
        <div class="flex flex-wrap items-center gap-3">
          <UButton v-for="item in sizes" :key="item" :size="item" :label="item" />
        </div>
      </UCard>

      <UCard title="Иконки" description="leading / trailing, кнопка только с иконкой и square.">
        <div class="flex flex-wrap items-center gap-3">
          <UButton label="Ведущая" leading-icon="i-lucide-sparkles" />
          <UButton label="Ведомая" trailing-icon="i-lucide-arrow-right" />
          <UButton icon="i-lucide-search" aria-label="Поиск" />
          <UButton
            icon="i-lucide-settings"
            color="neutral"
            variant="outline"
            square
            aria-label="Настройки"
          />
        </div>
      </UCard>

      <UCard title="Состояния" description="loading, disabled, active, block.">
        <div class="flex flex-wrap items-center gap-3">
          <UButton label="Загрузка" loading :trailing="false" />
          <UButton label="Отключена" color="neutral" disabled />
          <UButton
            label="Активна"
            color="neutral"
            variant="outline"
            active
            active-color="primary"
            active-variant="solid"
          />
        </div>
        <UButton class="mt-3" label="На всю ширину" color="neutral" variant="subtle" block />
      </UCard>

      <UCard title="Ссылка" description="UButton рендерит RouterLink через to.">
        <div class="flex flex-wrap items-center gap-3">
          <UButton
            label="Пример кнопки"
            to="/button-demo"
            color="neutral"
            variant="soft"
            leading-icon="i-lucide-house"
          />
          <UButton
            label="Документация Nuxt UI"
            to="https://ui.nuxt.com/components/button"
            target="_blank"
            color="neutral"
            variant="outline"
            trailing-icon="i-lucide-arrow-up-right"
          />
        </div>
      </UCard>

      <UCard title="Свои стили" description="class для base, ui — для слотов.">
        <div class="flex flex-wrap items-center gap-3">
          <UButton class="rounded-full font-semibold" label="Скруглённая" />
          <UButton
            label="Слот иконки"
            icon="i-lucide-flame"
            color="neutral"
            variant="outline"
            :ui="{ leadingIcon: 'text-error' }"
          />
        </div>
      </UCard>
    </section>
  </main>
</template>

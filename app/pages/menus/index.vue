<template>
  <div class="space-y-8">
    <div class="flex flex-col gap-4 sm:flex-row sm:items-start sm:justify-between">
      <div>
        <h1 class="text-2xl font-semibold tracking-tight">
          Menu Inventory
        </h1>
        <p class="mt-1 max-w-xl text-sm text-muted-foreground">
          Manage your offerings and real-time availability across all channels.
        </p>
      </div>
      <div class="flex flex-wrap gap-2">
        <Button variant="outline" class="rounded-full shadow-sm">
          <Filter class="size-4" />
          Filters
        </Button>
        <Button variant="outline" class="rounded-full shadow-sm">
          <Download class="size-4" />
          Export PDF
        </Button>
      </div>
    </div>

    <div class="grid gap-3 sm:grid-cols-2 xl:grid-cols-4">
      <button
        v-for="cat in categories"
        :key="cat.name"
        type="button"
        class="rounded-2xl border bg-card p-4 text-left shadow-sm transition hover:bg-muted/40"
        :class="selected === cat.name ? 'border-b-4 border-b-[#e65100] ring-1 ring-[#e65100]/20' : 'border-border'"
        @click="selectCategory(cat.name)"
      >
        <div class="mb-3 flex size-10 items-center justify-center rounded-xl bg-[#e65100]/10 text-[#e65100]">
          <component :is="cat.icon" class="size-5" />
        </div>
        <p class="font-semibold">
          {{ cat.name }}
        </p>
        <p class="mt-1 text-xs text-muted-foreground">
          {{ cat.summary }}
        </p>
      </button>
    </div>

    <section
      v-for="section in sections"
      :key="section.title"
      class="space-y-4"
    >
      <div class="flex items-center justify-between gap-4">
        <h2 class="text-lg font-semibold">
          {{ section.title }}
        </h2>
        <span class="text-xs font-semibold uppercase tracking-wide text-muted-foreground">
          {{ section.activeLabel }}
        </span>
      </div>

      <div class="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
        <Card
          v-for="item in section.items"
          :key="item.title"
          class="relative overflow-hidden border-0 shadow-md"
          :class="item.outOfStock ? 'border-l-4 border-l-red-500' : ''"
        >
          <CardContent class="p-0">
            <div class="flex gap-4 p-4">
              <div class="relative h-24 w-28 shrink-0 overflow-hidden rounded-xl bg-muted">
                <img
                  :src="item.image"
                  :alt="item.title"
                  class="size-full object-cover"
                >
                <Button
                  v-if="item.featured"
                  size="icon"
                  class="absolute bottom-2 right-2 size-8 rounded-full bg-[#e65100] text-white shadow-md hover:bg-[#e65100]/90"
                >
                  <Plus class="size-4" />
                </Button>
              </div>
              <div class="min-w-0 flex-1 space-y-2">
                <div class="flex items-start justify-between gap-2">
                  <p class="font-semibold leading-snug">
                    {{ item.title }}
                  </p>
                  <p class="shrink-0 text-sm font-semibold text-[#e65100]">
                    {{ item.price }}
                  </p>
                </div>
                <p
                  class="text-sm text-muted-foreground"
                  :class="item.outOfStock ? 'italic' : ''"
                >
                  {{ item.description }}
                </p>
                <div class="flex flex-wrap items-center gap-2 pt-1">
                  <Badge
                    v-for="b in item.badges"
                    :key="b"
                    variant="secondary"
                    class="rounded-full text-xs font-normal"
                  >
                    {{ b }}
                  </Badge>
                  <Badge
                    v-if="item.outOfStock"
                    variant="destructive"
                    class="rounded-full"
                  >
                    Out of stock
                  </Badge>
                </div>
                <div class="flex items-center justify-between gap-3 pt-2">
                  <span class="text-xs font-medium uppercase tracking-wide text-muted-foreground">
                    {{ item.live ? 'Live' : 'Offline' }}
                  </span>
                  <Switch :default-checked="item.live" />
                </div>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import type { FunctionalComponent } from 'vue'
import {
  Beef,
  Download,
  Filter,
  Fish,
  Leaf,
  Plus,
  Salad,
} from 'lucide-vue-next'

const selected = ref('Appetizers')

function selectCategory(name: string) {
  selected.value = name
}

const categories: { name: string; summary: string; icon: FunctionalComponent }[] = [
  { name: 'Appetizers', summary: '12 items · 3 out of stock', icon: Salad },
  { name: 'Mains', summary: '18 items · 1 out of stock', icon: Beef },
  { name: 'Seafood', summary: '9 items · 0 out of stock', icon: Fish },
  { name: 'Desserts', summary: '7 items · 0 out of stock', icon: Leaf },
]

const sections = computed(() => [
  {
    title: 'Appetizers',
    activeLabel: '4 active',
    items: [
      {
        title: 'Truffle Burrata',
        price: '$18.00',
        description: 'Creamy burrata with black truffle honey and grilled sourdough.',
        badges: ['Vegetarian', 'Signature'],
        live: true,
        featured: false,
        outOfStock: false,
        image: 'https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=400&h=300&fit=crop',
      },
      {
        title: 'Wild Mushroom Arancini',
        price: '$16.00',
        description: 'Crisp risotto bites, porcini aioli, pecorino dust.',
        badges: ['Vegetarian'],
        live: true,
        featured: true,
        outOfStock: false,
        image: 'https://images.unsplash.com/photo-1529042410759-befb1204b468?w=400&h=300&fit=crop',
      },
      {
        title: 'Wagyu Beef Tartare',
        price: '$22.00',
        description: 'Hand-cut wagyu with capers, shallot, and mustard cress — currently unavailable.',
        badges: ['GF Option'],
        live: false,
        featured: false,
        outOfStock: true,
        image: 'https://images.unsplash.com/photo-1544025162-d76694265947?w=400&h=300&fit=crop',
      },
    ],
  },
])
</script>

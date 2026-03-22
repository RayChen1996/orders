<template>
  <aside
    class="sticky top-0 flex h-screen w-[260px] shrink-0 flex-col border-r border-white/10 bg-[#1c1917] px-4 py-6 text-sidebar-foreground"
  >
    <div class="mb-8 px-1">
      <p class="text-lg font-semibold tracking-tight text-[#e65100]">
        The Culinary Architect
      </p>
      <p class="mt-1 text-[10px] font-semibold uppercase tracking-[0.2em] text-stone-400">
        Modern Maître d'
      </p>
    </div>

    <nav class="relative flex flex-1 flex-col gap-1">
      <NuxtLink
        v-for="item in items"
        :key="item.to"
        :to="item.to"
        class="relative flex items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-medium transition-colors"
        :class="isActive(item)
          ? 'bg-white/10 text-white shadow-sm'
          : 'text-stone-300 hover:bg-white/5 hover:text-white'"
      >
        <span
          class="absolute -left-4 h-8 w-1 rounded-r-full bg-[#e65100] transition-opacity"
          :class="isActive(item) ? 'opacity-100' : 'opacity-0'"
          aria-hidden="true"
        />
        <component :is="item.icon" class="size-[18px] shrink-0" />
        <span>{{ item.label }}</span>
      </NuxtLink>
    </nav>

    <div class="mt-4 space-y-2">
      <Button
        class="h-11 w-full rounded-xl bg-[#e65100] text-white hover:bg-[#e65100]/90"
        as-child
      >
        <NuxtLink to="/menus/edit" class="inline-flex w-full items-center justify-center gap-2">
          <Plus class="size-4" />
          New Menu Item
        </NuxtLink>
      </Button>
    </div>

    <div class="mt-auto space-y-1 border-t border-white/10 pt-4">
      <button
        type="button"
        class="flex w-full items-center gap-3 rounded-lg px-3 py-2 text-left text-sm text-stone-400 transition-colors hover:bg-white/5 hover:text-white"
      >
        <LifeBuoy class="size-4" />
        Support
      </button>
      <button
        type="button"
        class="flex w-full items-center gap-3 rounded-lg px-3 py-2 text-left text-sm text-stone-400 transition-colors hover:bg-white/5 hover:text-white"
      >
        <LogOut class="size-4" />
        Logout
      </button>
    </div>
  </aside>
</template>

<script setup lang="ts">
import type { FunctionalComponent } from 'vue'
import {
  BarChart3,
  LayoutDashboard,
  LifeBuoy,
  LogOut,
  Plus,
  Settings,
  ShoppingBag,
  UtensilsCrossed,
} from 'lucide-vue-next'

const route = useRoute()

const items: { label: string; to: string; icon: FunctionalComponent }[] = [
  { label: 'Dashboard', to: '/', icon: LayoutDashboard },
  { label: 'Menus', to: '/menus', icon: UtensilsCrossed },
  { label: 'Orders', to: '/orders', icon: ShoppingBag },
  { label: 'Analytics', to: '/analytics', icon: BarChart3 },
  { label: 'Settings', to: '/settings', icon: Settings },
]

function isActive(item: { to: string }) {
  const path = route.path
  if (item.to === '/')
    return path === '/'
  return path === item.to || path.startsWith(`${item.to}/`)
}
</script>

<template>
  <div class="min-h-screen flex bg-[#f5f5f4] text-foreground">
    <LayoutAppSidebar />
    <div class="flex min-w-0 flex-1 flex-col">
      <LayoutAppHeader :search-placeholder="headerPlaceholder" />
      <main class="flex-1 overflow-auto p-6 lg:p-8">
        <slot />
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()

const headerPlaceholder = computed(() => {
  if (route.path.startsWith('/menus/edit'))
    return 'Search menu items...'
  if (route.path.startsWith('/menus'))
    return 'Search menu items...'
  return 'Search orders, menus, or staff...'
})
</script>

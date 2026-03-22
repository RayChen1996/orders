<template>
  <header
    class="sticky top-0 z-20 flex flex-wrap items-center gap-4 border-b border-border/60 bg-[#fafaf9]/90 px-6 py-4 backdrop-blur-md lg:px-8"
  >
    <div class="relative min-w-[200px] flex-1">
      <Search
        class="pointer-events-none absolute left-3 top-1/2 size-4 -translate-y-1/2 text-muted-foreground"
      />
      <Input
        class="h-10 rounded-xl border-border/80 bg-white pl-9 shadow-sm"
        type="search"
        :placeholder="searchPlaceholder"
      />
    </div>

    <div class="ml-auto flex items-center gap-2 sm:gap-3">
      <Button variant="ghost" size="icon" class="text-muted-foreground hover:text-foreground">
        <Bell class="size-5" />
      </Button>
      <Button variant="ghost" size="icon" class="text-muted-foreground hover:text-foreground">
        <MessageCircle class="size-5" />
      </Button>
      <Button
        variant="outline"
        class="hidden rounded-full border-[#e65100] text-[#e65100] hover:bg-[#e65100]/10 sm:inline-flex"
      >
        Live View
      </Button>

      <div class="flex items-center gap-3 pl-2">
        <Avatar class="size-10 border border-border shadow-sm">
          <AvatarImage src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=128&h=128&fit=crop&crop=face" alt="Julian Rossi" />
          <AvatarFallback>JR</AvatarFallback>
        </Avatar>
        <div class="hidden leading-tight sm:block">
          <p class="text-sm font-semibold">Julian Rossi</p>
          <p class="text-xs text-muted-foreground">Executive Owner</p>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { Bell, MessageCircle, Search } from 'lucide-vue-next'

defineProps<{
  searchPlaceholder: string
}>()
</script>

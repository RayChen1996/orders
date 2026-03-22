<template>
  <div class="space-y-8">
    <div>
      <h1 class="text-2xl font-semibold tracking-tight">
        Menu Dashboard
      </h1>
      <p class="mt-1 text-sm text-muted-foreground">
        Real-time performance across service, menus, and kitchen flow.
      </p>
    </div>

    <section class="grid gap-4 lg:grid-cols-12">
      <Card class="relative overflow-hidden border-0 shadow-md lg:col-span-7">
        <div
          class="pointer-events-none absolute -right-6 -top-6 size-40 rounded-full bg-[#e65100]/5 blur-2xl"
        />
        <CardHeader class="flex flex-row items-start justify-between gap-4 pb-2">
          <div>
            <CardDescription>Daily revenue</CardDescription>
            <CardTitle class="mt-2 text-4xl font-semibold tracking-tight tabular-nums">
              $12,482.50
            </CardTitle>
          </div>
          <Badge class="rounded-full bg-emerald-600/10 text-emerald-700 hover:bg-emerald-600/15">
            +14% vs yesterday
          </Badge>
        </CardHeader>
        <CardContent>
          <p class="text-sm text-muted-foreground">
            Strong lunch rush and premium wine pairings lifted average ticket size.
          </p>
        </CardContent>
      </Card>

      <Card class="border-0 shadow-md lg:col-span-3">
        <CardHeader class="pb-2">
          <CardDescription>Total orders</CardDescription>
          <div class="flex items-center justify-between gap-2">
            <CardTitle class="text-3xl font-semibold tabular-nums">
              142
            </CardTitle>
            <div class="flex size-10 items-center justify-center rounded-xl bg-[#2e3d30]/10 text-[#2e3d30]">
              <UtensilsCrossed class="size-5" />
            </div>
          </div>
        </CardHeader>
      </Card>

      <Card class="border-0 shadow-md lg:col-span-2">
        <CardHeader class="pb-2">
          <CardDescription>Top dish</CardDescription>
          <CardTitle class="text-base leading-snug">
            Truffle Tagliatelle
          </CardTitle>
        </CardHeader>
        <CardContent class="space-y-3">
          <p class="text-xs text-muted-foreground">
            28 portions sold today
          </p>
          <div class="overflow-hidden rounded-xl border bg-muted/40">
            <img
              src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=400&h=240&fit=crop"
              alt="Truffle tagliatelle"
              class="aspect-[4/3] w-full object-cover"
            >
          </div>
        </CardContent>
      </Card>
    </section>

    <section class="grid gap-4 xl:grid-cols-12">
      <Card class="border-0 shadow-md xl:col-span-7">
        <CardHeader class="flex flex-row items-center justify-between gap-4">
          <div>
            <CardTitle>Menu evolution</CardTitle>
            <CardDescription>Recent updates across categories and channels.</CardDescription>
          </div>
          <Button variant="link" class="h-auto px-0 text-[#e65100]">
            View all history
          </Button>
        </CardHeader>
        <CardContent class="space-y-6">
          <div
            v-for="(row, i) in timeline"
            :key="row.title"
            class="relative flex gap-4"
          >
            <div class="flex flex-col items-center">
              <span
                class="mt-1.5 size-2.5 rounded-full"
                :class="row.dot"
              />
              <Separator
                v-if="i < timeline.length - 1"
                orientation="vertical"
                class="mt-2 h-full min-h-[48px] bg-border"
              />
            </div>
            <div class="flex-1 space-y-1 pb-2">
              <div class="flex flex-wrap items-center gap-2">
                <p class="font-medium leading-none">
                  {{ row.title }}
                </p>
                <Badge
                  v-for="tag in row.tags"
                  :key="tag.label"
                  class="rounded-full"
                  :class="tag.class"
                >
                  {{ tag.label }}
                </Badge>
              </div>
              <p class="text-xs text-muted-foreground">
                {{ row.time }}
              </p>
              <p class="text-sm text-muted-foreground">
                {{ row.body }}
              </p>
            </div>
          </div>
        </CardContent>
      </Card>

      <div class="space-y-4 xl:col-span-5">
        <Card class="border-0 shadow-md">
          <CardHeader>
            <CardTitle>Management actions</CardTitle>
            <CardDescription>Shortcuts your team uses every service.</CardDescription>
          </CardHeader>
          <CardContent class="grid gap-3 sm:grid-cols-2">
            <Button
              v-for="action in actions"
              :key="action.label"
              variant="secondary"
              class="h-auto flex-col items-start gap-2 rounded-2xl px-4 py-4 text-left shadow-sm"
            >
              <span class="flex size-10 items-center justify-center rounded-full bg-[#e65100]/10 text-[#e65100]">
                <component :is="action.icon" class="size-5" />
              </span>
              <span class="text-sm font-medium leading-snug">{{ action.label }}</span>
            </Button>
          </CardContent>
        </Card>

        <Card class="border-0 shadow-md">
          <CardHeader>
            <CardTitle>Kitchen pace</CardTitle>
            <CardDescription>Ticket pressure vs. target window.</CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="flex items-center justify-between gap-4">
              <p class="text-sm font-medium text-[#e65100]">
                Heating up
              </p>
              <p class="text-xs text-muted-foreground">
                Avg. ticket time 11m 20s
              </p>
            </div>
            <Progress :model-value="72" class="h-2 bg-muted [&_[data-slot=progress-indicator]]:bg-gradient-to-r [&_[data-slot=progress-indicator]]:from-[#0480ff] [&_[data-slot=progress-indicator]]:to-[#e65100]" />
          </CardContent>
        </Card>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import {
  ClipboardList,
  Flag,
  PackagePlus,
  UtensilsCrossed,
} from 'lucide-vue-next'

const timeline = [
  {
    title: 'Seasonal tasting menu refreshed',
    time: 'Today · 9:14 AM',
    body: 'Chef updated wine pairings and plating notes for Course 3.',
    dot: 'bg-[#2e3d30]',
    tags: [{ label: 'Seasonal', class: 'border-transparent bg-emerald-600/10 text-emerald-700' }],
  },
  {
    title: 'Lunch prix fixe published',
    time: 'Yesterday · 4:02 PM',
    body: 'Front-of-house notified; QR menus synced.',
    dot: 'bg-[#e65100]',
    tags: [{ label: 'Published', class: 'border-transparent bg-[#e65100]/10 text-[#c2410c]' }],
  },
  {
    title: 'Inventory sync · shellfish',
    time: 'Yesterday · 11:30 AM',
    body: 'Par levels adjusted after morning delivery.',
    dot: 'bg-[#0480ff]',
    tags: [],
  },
]

const actions = [
  { label: 'Add new menu item', icon: PackagePlus },
  { label: 'Update lunch specials', icon: UtensilsCrossed },
  { label: 'Flag out of stock items', icon: Flag },
  { label: 'Generate inventory report', icon: ClipboardList },
]
</script>

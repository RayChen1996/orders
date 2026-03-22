<template>
  <div class="space-y-6">
    <Breadcrumb>
      <BreadcrumbList>
        <BreadcrumbItem>
          <BreadcrumbLink as-child>
            <NuxtLink to="/menus">
              Menus
            </NuxtLink>
          </BreadcrumbLink>
        </BreadcrumbItem>
        <BreadcrumbSeparator />
        <BreadcrumbItem>
          <span class="text-muted-foreground">Signature mains</span>
        </BreadcrumbItem>
        <BreadcrumbSeparator />
        <BreadcrumbItem>
          <BreadcrumbPage>Edit item</BreadcrumbPage>
        </BreadcrumbItem>
      </BreadcrumbList>
    </Breadcrumb>

    <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
      <h1 class="text-2xl font-semibold tracking-tight">
        Edit menu item
      </h1>
      <div class="flex gap-2">
        <Button variant="ghost">
          Cancel
        </Button>
        <Button class="rounded-full bg-[#e65100] px-6 text-white hover:bg-[#e65100]/90">
          Save changes
        </Button>
      </div>
    </div>

    <div class="grid gap-6 xl:grid-cols-[minmax(0,1fr)_380px]">
      <div class="space-y-6">
        <Card class="border-0 shadow-md">
          <CardHeader>
            <CardTitle>Core details</CardTitle>
            <CardDescription>Name, price, and category for POS and QR menus.</CardDescription>
          </CardHeader>
          <CardContent class="grid gap-4 md:grid-cols-2">
            <div class="space-y-2 md:col-span-2">
              <Label for="name">Item name</Label>
              <Input id="name" default-value="Smoked Oak Wagyu Ribeye" />
            </div>
            <div class="space-y-2">
              <Label for="price">Price ($)</Label>
              <Input id="price" default-value="78.00" />
            </div>
            <div class="space-y-2">
              <Label>Category</Label>
              <Select default-value="signature">
                <SelectTrigger class="w-full">
                  <SelectValue placeholder="Signature mains" />
                </SelectTrigger>
                <SelectContent>
                  <SelectItem value="signature">
                    Signature mains
                  </SelectItem>
                  <SelectItem value="appetizers">
                    Appetizers
                  </SelectItem>
                  <SelectItem value="desserts">
                    Desserts
                  </SelectItem>
                </SelectContent>
              </Select>
            </div>
          </CardContent>
        </Card>

        <Card class="border-0 shadow-md">
          <CardHeader>
            <CardTitle>Presentation</CardTitle>
            <CardDescription>Describe the dish and upload a hero image.</CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="space-y-2">
              <Label for="desc">Detailed description</Label>
              <Textarea
                id="desc"
                class="min-h-[120px]"
                default-value="Oak-smoked wagyu ribeye finished with bone marrow butter, charred spring onion, and a red wine jus. Served with hand-cut frites and bordelaise."
              />
            </div>
            <div class="space-y-2">
              <Label>Item image</Label>
              <div
                class="flex cursor-pointer flex-col items-center justify-center rounded-2xl border border-dashed border-border bg-muted/30 px-6 py-12 text-center transition hover:bg-muted/50"
              >
                <Upload class="mb-3 size-8 text-muted-foreground" />
                <p class="text-sm font-medium">
                  Upload a file or drag and drop
                </p>
                <p class="mt-1 text-xs text-muted-foreground">
                  PNG, JPG up to 10MB
                </p>
              </div>
            </div>
          </CardContent>
        </Card>

        <Card class="border-0 shadow-md">
          <CardHeader>
            <CardTitle>Dietary information</CardTitle>
            <CardDescription>Shown as badges on guest-facing menus.</CardDescription>
          </CardHeader>
          <CardContent>
            <div class="grid gap-4 sm:grid-cols-2">
              <label
                v-for="opt in dietary"
                :key="opt.id"
                class="flex cursor-pointer items-center gap-3 rounded-xl border border-transparent px-1 py-2 transition hover:bg-muted/50"
              >
                <Checkbox :id="opt.id" :default-checked="opt.checked" />
                <span class="text-sm font-medium">{{ opt.label }}</span>
              </label>
            </div>
          </CardContent>
        </Card>
      </div>

      <div class="space-y-4">
        <div class="flex items-center justify-between gap-3">
          <p class="text-xs font-semibold uppercase tracking-[0.2em] text-muted-foreground">
            Live preview
          </p>
          <span class="inline-flex items-center gap-2 rounded-full bg-emerald-600/10 px-3 py-1 text-xs font-medium text-emerald-700">
            <span class="size-2 rounded-full bg-emerald-600" />
            Online
          </span>
        </div>

        <Card class="overflow-hidden border-0 shadow-lg">
          <div class="relative">
            <img
              src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=800&h=520&fit=crop"
              alt="Wagyu ribeye"
              class="aspect-[4/3] w-full object-cover"
            >
            <div class="absolute right-3 top-3 flex gap-2">
              <Badge class="rounded-full bg-black/60 text-white backdrop-blur-sm">
                GF
              </Badge>
              <Badge class="rounded-full bg-black/60 text-white backdrop-blur-sm">
                DF
              </Badge>
            </div>
          </div>
          <CardContent class="space-y-3 p-5">
            <div class="flex items-start justify-between gap-3">
              <h3 class="text-lg font-semibold leading-snug">
                Smoked Oak Wagyu Ribeye
              </h3>
              <p class="text-lg font-semibold text-[#e65100]">
                $78.00
              </p>
            </div>
            <p class="text-sm text-muted-foreground">
              Oak-smoked wagyu ribeye finished with bone marrow butter, charred spring onion, and a red wine jus.
            </p>
            <div class="flex items-center justify-between border-t border-border pt-3">
              <span class="text-[10px] font-semibold uppercase tracking-[0.25em] text-muted-foreground">Chef's signature</span>
              <div class="flex text-[#e65100]">
                <Star v-for="n in 5" :key="n" class="size-4 fill-current" />
              </div>
            </div>
          </CardContent>
        </Card>

        <Card class="border-0 shadow-md">
          <CardHeader>
            <CardTitle>Active availability</CardTitle>
            <CardDescription>Turn off to hide from digital menus while keeping the recipe on file.</CardDescription>
          </CardHeader>
          <CardContent class="flex items-center justify-between gap-4">
            <p class="text-sm text-muted-foreground">
              Guests can order this item right now.
            </p>
            <Switch :default-checked="true" />
          </CardContent>
        </Card>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { Star, Upload } from 'lucide-vue-next'

const dietary = [
  { id: 'vegan', label: 'Vegan', checked: false },
  { id: 'gf', label: 'Gluten-free', checked: true },
  { id: 'nut', label: 'Nut-free', checked: false },
  { id: 'dairy', label: 'Dairy-free', checked: true },
]
</script>

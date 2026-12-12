<script setup lang="ts">
definePageMeta({
  layout: false,
})

const { title, description } = useAppConfig()
</script>

<template>
  <div class="relative min-h-svh overflow-hidden bg-white text-black antialiased selection:bg-black selection:text-white">
    <!-- Apple 式：顶部只有一抹很淡的光 -->
    <div class="pointer-events-none absolute inset-0">
      <div class="absolute left-1/2 top-[-240px] h-[480px] w-[900px] -translate-x-1/2 rounded-full bg-zinc-100 blur-[100px]" />
      <div class="noise absolute inset-0 opacity-[0.025]" />
    </div>

    <!-- X 式顶部栏：极简，只有 Logo 和一个黑按钮 -->
    <header class="relative z-10 mx-auto flex w-full max-w-5xl items-center justify-between px-6 py-5">
      <a href="/" class="flex items-center gap-2">
        <span class="flex size-8 items-center justify-center rounded-full bg-black text-sm font-bold text-white">S</span>
        <span class="text-[16px] font-bold tracking-tight">{{ title }}</span>
      </a>
      <a
        href="/dashboard"
        class="inline-flex h-9 items-center rounded-full bg-black px-5 text-[13px] font-bold text-white transition hover:bg-zinc-800"
      >
        进入控制台
      </a>
    </header>

    <!-- Apple 式主体：大字、居中、留白大 -->
    <main class="relative z-10 mx-auto flex w-full max-w-5xl flex-col items-center px-6 pb-24 pt-16 text-center md:pt-24">
      <h1 class="max-w-4xl text-[72px] font-bold leading-[0.95] tracking-[-0.05em] md:text-[112px]">
        {{ title }}
      </h1>

      <p class="mt-6 max-w-xl text-balance text-[19px] leading-relaxed text-zinc-500 md:text-[21px]">
        {{ description }}
      </p>

      <div class="mt-10 flex items-center gap-3">
        <a
          href="/dashboard"
          class="inline-flex h-[52px] items-center rounded-full bg-black px-8 text-[15px] font-bold text-white transition hover:bg-zinc-800"
        >
          进入控制台
        </a>
        <a
          href="/dashboard"
          class="inline-flex h-[52px] items-center rounded-full border border-zinc-200 bg-white px-8 text-[15px] font-bold text-black transition hover:bg-zinc-50"
        >
          创建短链 →
        </a>
      </div>

      <!-- Apple 式产品图：白色卡片 + 细边框 + 柔和阴影 -->
      <div class="mt-20 w-full max-w-3xl overflow-hidden rounded-[28px] border border-zinc-200/80 bg-zinc-50 text-left shadow-[0_20px_60px_rgba(0,0,0,0.06)]">
        <div class="flex items-center gap-2 border-b border-zinc-200/70 px-6 py-4">
          <span class="size-3 rounded-full bg-zinc-300" />
          <span class="size-3 rounded-full bg-zinc-300" />
          <span class="size-3 rounded-full bg-zinc-300" />
          <span class="ml-3 text-[13px] font-medium text-zinc-400">sink — links</span>
        </div>
        <div class="space-y-3 p-5">
          <div class="flex items-center justify-between rounded-2xl border border-zinc-200/80 bg-white px-5 py-4 shadow-sm">
            <div>
              <p class="text-[15px] font-semibold">go.example.com/a1b2c3</p>
              <p class="mt-0.5 truncate text-[13px] text-zinc-400">example.com/very-long-link</p>
            </div>
            <span class="rounded-full bg-black px-3 py-1.5 text-xs font-bold text-white">1,248</span>
          </div>
          <div class="flex items-center justify-between rounded-2xl border border-zinc-200/80 bg-white px-5 py-4 shadow-sm">
            <div>
              <p class="text-[15px] font-semibold">go.example.com/launch</p>
              <p class="mt-0.5 truncate text-[13px] text-zinc-400">example.com/product-launch</p>
            </div>
            <span class="rounded-full bg-zinc-100 px-3 py-1.5 text-xs font-bold text-zinc-600">862</span>
          </div>
          <div class="flex items-center justify-between rounded-2xl border border-zinc-200/80 bg-white px-5 py-4 shadow-sm">
            <div>
              <p class="text-[15px] font-semibold">go.example.com/blog</p>
              <p class="mt-0.5 truncate text-[13px] text-zinc-400">example.com/blog/post</p>
            </div>
            <span class="rounded-full bg-zinc-100 px-3 py-1.5 text-xs font-bold text-zinc-600">431</span>
          </div>
        </div>
      </div>
    </main>

    <footer class="relative z-10 mx-auto flex w-full max-w-5xl items-center justify-between border-t border-zinc-100 px-6 py-6 text-xs text-zinc-400">
      <span>© {{ title }}</span>
      <span>100% RUN ON CLOUDFLARE</span>
    </footer>
  </div>
</template>

<style scoped>
.noise {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.6'/%3E%3C/svg%3E");
}
</style>

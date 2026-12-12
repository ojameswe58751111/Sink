<script setup lang="ts">
definePageMeta({
  layout: false,
})

const { title, description } = useAppConfig()
</script>

<template>
  <div class="relative flex min-h-svh flex-col items-center justify-center overflow-hidden bg-background px-6 text-foreground">
    <!-- 背景光晕 -->
    <div class="pointer-events-none absolute inset-0">
      <div class="absolute left-1/2 top-0 h-[420px] w-[720px] -translate-x-1/2 -translate-y-1/2 rounded-full bg-primary/20 blur-[120px]" />
      <div class="absolute bottom-0 left-1/4 h-[300px] w-[420px] rounded-full bg-primary/10 blur-[100px]" />
      <div class="absolute inset-0 bg-[linear-gradient(to_right,transparent_0,transparent_calc(100%-1px))] opacity-[0.03] [background-size:72px_72px] [background-image:linear-gradient(to_right,hsl(var(--foreground))_1px,transparent_1px),linear-gradient(to_bottom,hsl(var(--foreground))_1px,transparent_1px)]" />
    </div>

    <!-- 内容 -->
    <div class="relative z-10 flex flex-col items-center text-center">
      <p class="mb-6 inline-flex items-center gap-2 rounded-full border px-3 py-1 text-xs tracking-[0.2em] text-muted-foreground">
        SIMPLE · FAST · SECURE
      </p>

      <h1 class="bg-gradient-to-b from-foreground to-foreground/60 bg-clip-text text-6xl font-semibold leading-[1.05] tracking-tight text-transparent md:text-7xl xl:text-8xl">
        {{ title }}
      </h1>

      <p class="mt-6 max-w-md text-balance text-base leading-relaxed text-muted-foreground md:text-lg">
        {{ description }}
      </p>

      <div class="mt-12 flex flex-col items-center gap-3 sm:flex-row">
        <a
          href="/dashboard"
          class="inline-flex h-12 items-center justify-center rounded-full bg-foreground px-8 text-sm font-medium text-background transition hover:opacity-85"
        >
          进入控制台 →
        </a>
      </div>
    </div>

    <!-- 底部小字 -->
    <p class="absolute bottom-8 text-xs tracking-widest text-muted-foreground/60">
      100% RUN ON CLOUDFLARE
    </p>
  </div>
</template>

<style scoped>
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.relative.z-10 {
  animation: fade-up 0.8s ease both;
}
</style>

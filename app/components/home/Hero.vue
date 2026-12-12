<script setup lang="ts">
import { GitHubIcon } from 'vue3-simple-icons'

const { title, github } = useAppConfig()
</script>

<template>
  <section class="bg-background text-foreground">
    <div class="py-16 md:py-24">
      <div class="mx-auto flex max-w-6xl flex-col items-center px-6">
        <div class="max-w-lg text-center">
          <h1 class="text-4xl font-medium text-balance md:text-5xl xl:text-6xl">
            {{ title }}
          </h1>

          <div class="mt-10 flex flex-col items-center justify-center gap-2 sm:flex-row">
            <Button
              as-child
              size="lg"
            >
              <NuxtLink to="/dashboard">
                <span class="text-nowrap">{{ $t('dashboard.title') }}</span>
              </NuxtLink>
            </Button>

            <Button
              as-child
              size="lg"
              variant="ghost"
            >
              <a
                :href="github"
                target="_blank"
                rel="noopener noreferrer"
                :title="$t('layouts.footer.social.github')"
              >
                <GitHubIcon aria-hidden="true" />
                <span class="text-nowrap">{{ $t('home.hero.github_repo') }}</span>
              </a>
            </Button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

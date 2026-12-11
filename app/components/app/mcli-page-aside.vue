<script setup lang="ts">
import type { PageLink } from '@nuxt/ui'
import type { ContentNavigationItem } from '@nuxt/content'

const { data: navigation } = await useAsyncData(`docs-mcli-navigation`, () => {
  return queryCollectionNavigation('docsMcli').where('published', '=', true)
})

if (!navigation.value) {
  throw createError({ status: 500, message: 'Unexpected value', fatal: true })
}

const links = ref<PageLink[]>([
  {
    label: 'MCLI on GitHub',
    to: 'https://github.com/mangofanfan/mcli',
    icon: 'ant-design:github-filled',
    target: '_blank',
  },
  {
    label: 'MCLI on PyPI',
    to: 'https://pypi.org/project/mmccli/',
    icon: 'devicon:pypi',
    target: '_blank',
  },
  {
    label: 'Minecraft 中文 Wiki',
    to: 'https://zh.minecraft.wiki/',
    icon: 'vscode-icons:file-type-minecraft',
    target: '_blank',
  },
  {
    label: 'BMCLAPI 文档',
    to: 'https://bmclapidoc.bangbang93.com/#',
    icon: 'vscode-icons:folder-type-docs',
    target: '_blank',
  },
])

const setCNI = inject('set-content-navigation-items') as (newVal: ContentNavigationItem[]) => void
setCNI(navigation.value[0]!.children![0]!.children!)
</script>

<template>
  <UPageAside :ui="{ container: 'space-y-6' }">
    <UContentNavigation
      :navigation="navigation![0]!.children![0]!.children"
      highlight
      :collapsible="false"
    />

    <UPageLinks title="外部链接" :links />

    <div
      class="border border-primary/40 rounded-md bg-accented/40 px-3 py-2 space-y-1 hover:bg-accented transition"
    >
      <p class="text-sm">
        代码 <span class="text-primary-400 font-semibold font-mono">MIT License</span>
      </p>
      <p class="text-sm">
        文档 <span class="text-primary-400 font-semibold font-mono">CC BY-NC</span>
      </p>
    </div>
  </UPageAside>
</template>

<style scoped></style>

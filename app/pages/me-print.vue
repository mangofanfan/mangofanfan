<script setup lang="ts">
const title = '芒果帆帆-打印版'
const description = '芒果帆帆是谁呢？-打印版'
useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  ogUrl: 'https://mango.js.cn/me-print',
})

const FH2 = (props: { label: string }) =>
  h(
    'h2',
    {
      class: 'text-lg font-sans font-bold border-l-3 border-l-primary bg-primary/10 px-4 py-2',
    },
    props.label,
  )

const FCard = (props: { class?: string }, { slots }: { slots: { default: () => VNode[] } }) =>
  h(
    'div',
    {
      class: [
        'bg-accented rounded-xl px-6 py-3 font-sans leading-6 print:bg-muted text-sm shadow shadow-lg',
        props.class,
      ],
    },
    slots.default?.(),
  )
</script>

<template>
  <div class="w-full h-full flex flex-col items-center gap-y-4 px-4 py-8">
    <img src="/images/avatar.png" alt="avatar" class="size-20 rounded-full" />
    <h1 class="text-2xl font-bold">芒果帆帆 mangofanfan</h1>
    <p class="font-medium text-sm print:text-xs">+86 ███ ████ ████| mangofanfanw@icloud.com</p>

    <div class="space-y-3 w-full mt-4">
      <FH2 label="个人总结" />
      <FCard>
        <ul class="list-disc list-inside">
          <li>主修软件工程核心课程，涵盖数据结构、算法设计与数据库原理</li>
          <li>
            掌握 Python、Rust、Node 及 Vue + Nuxt
            全栈技术栈，独立完成多个前端/全栈实践项目，具备完整开发链路经验
          </li>
        </ul>
      </FCard>
    </div>

    <div class="space-y-3 w-full mt-4">
      <FH2 label="个人经历" />
      <FCard>
        <p class="w-full flex flex-row">
          <span class="font-bold">南京邮电大学</span>
          <span class="ml-auto"><time>2024年9月</time> - <time>2028年6月</time></span>
        </p>

        <p class="w-full flex flex-row gap-x-3">
          <span>软件工程</span>
          <span>本科</span>
          <span>计算机学院、软件学院、网络空间安全学院</span>
          <span>全日制</span>
        </p>
      </FCard>
    </div>

    <div class="space-y-3 w-full mt-4">
      <FH2 label="项目经历" />
      <FCard>
        <div class="pb-2">
          <p class="w-full flex flex-row">
            <span class="font-bold">MCFPP VS Code Extension</span>
            <span class="ml-auto"><time>2026年7月</time> - <time>2026年8月</time></span>
          </p>
          <p>
            MCFPP 是一个为 Minecraft（我的世界）数据包开发所设计的编程语言，MCFPP VS Code Extension
            是该语言的 VS Code 语言扩展。
          </p>
          <p>扩展基于已有的语言服务器，实现了更丰富的悬浮提示、项目模板生成与构建指南。</p>
        </div>

        <div class="pt-2">
          <p class="w-full flex flex-row">
            <span class="font-bold">芒果客栈-个人博客</span>
            <span class="ml-auto"><time>2026年8月</time> - <time>2026年10月</time></span>
          </p>
          <p>
            使用 Nuxt 实现的 Vue 前端+Nitro 后端应用程序，作为新的个人博客。构建部署在 Cloudflare
            Worker，前端纯 SSG 静态部署，后端在 Worker 中动态执行。
          </p>
          <p>该博客网站同时还作为项目 MCFPP VSCode Extension 的在线文档。</p>
        </div>
      </FCard>
    </div>

    <div class="space-y-3 w-full mt-4">
      <FH2 label="技能证书" />
      <FCard>
        <ul class="list-disc list-inside">
          <li>
            <strong>技能：</strong>
            <span>Office 系列软件使用、AI Agent 配置与扩展、文档工程、服务器运维</span>
          </li>
          <li>
            <strong>证书：</strong>
            <span>CET4、<del>不知道、不关心、人生的意义是什么</del></span>
          </li>
        </ul>
      </FCard>
    </div>
  </div>
</template>

<style scoped></style>

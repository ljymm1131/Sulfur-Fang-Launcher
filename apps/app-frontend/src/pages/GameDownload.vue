<script setup lang="ts">
import { onMounted, ref, useTemplateRef } from 'vue'
import { appDataDir, join } from '@tauri-apps/api/path'
import { openUrl } from '@tauri-apps/plugin-opener'

import DownloadJavaModal from '@/components/ui/settings/DownloadJavaModal.vue'
import { get_game_versions } from '@/helpers/metadata.js'
import { install_create_instance } from '@/helpers/install'

type LoaderName = 'vanilla' | 'fabric' | 'forge' | 'neoforge'
type GameKind = 'java' | 'bedrock' | 'horizon' | 'eaglercraft'

const kindLabels: Record<GameKind, string> = {
    java: 'Java 版',
    bedrock: '基岩版',
    horizon: 'Horizon',
    eaglercraft: 'Eaglercraft',
}

const kinds: GameKind[] = ['java', 'bedrock', 'horizon', 'eaglercraft']

const kind = ref<GameKind>('java')
const instanceName = ref('')
const gameVersion = ref('')
const loader = ref<LoaderName>('vanilla')
const versions = ref<string[]>([])
const versionsLoading = ref(true)
const busy = ref(false)
const status = ref('')

const loaders: Array<{ value: LoaderName; label: string }> = [
    { value: 'vanilla', label: '原版' },
    { value: 'fabric', label: 'Fabric' },
    { value: 'forge', label: 'Forge' },
    { value: 'neoforge', label: 'NeoForge' },
]

const javaModal = useTemplateRef<InstanceType<typeof DownloadJavaModal>>('javaModal')

function parseVersions(manifest: unknown): string[] {
    const anyManifest = manifest as Record<string, unknown> | undefined
    let raw: unknown = []
    if (Array.isArray(manifest)) {
        raw = manifest
    } else if (anyManifest && Array.isArray(anyManifest.gameVersions)) {
        raw = anyManifest.gameVersions
    } else if (anyManifest && Array.isArray(anyManifest.versions)) {
        raw = anyManifest.versions
    }
    const ids = (raw as unknown[])
        .map((v) => {
            if (typeof v === 'string') return v
            const obj = v as Record<string, unknown> | undefined
            if (!obj) return undefined
            return (obj.id ?? obj.version) as string | undefined
        })
        .filter((v): v is string => typeof v === 'string' && v.length > 0)
    return [...new Set(ids)].reverse()
}

onMounted(async () => {
    try {
        const manifest = await get_game_versions()
        versions.value = parseVersions(manifest)
        if (versions.value.length) gameVersion.value = versions.value[0]
    } catch (_e) {
        status.value = '版本列表加载失败，请检查网络后重试。'
    } finally {
        versionsLoading.value = false
    }
})

async function handleCreateJava() {
    if (!gameVersion.value) {
        status.value = '请先选择一个游戏版本。'
        return
    }
    busy.value = true
    status.value = '正在创建并下载实例，请稍候…'
    try {
        await install_create_instance({
            name: instanceName.value.trim() || `Java ${gameVersion.value}`,
            gameVersion: gameVersion.value,
            loader: loader.value as never,
            loaderVersion: null,
            adjuncts: [],
            iconPath: null,
            gameDirOverride: null,
        })
        status.value = '已创建！请到下载页查看进度。'
    } catch (e) {
        status.value = `创建失败：${e instanceof Error ? e.message : String(e)}`
    } finally {
        busy.value = false
    }
}

function openJavaDownload() {
    javaModal.value?.show()
}

async function openExternal(url: string) {
    await openUrl(url)
}

async function launchHorizon() {
    status.value = '正在尝试启动 Horizon…'
    try {
        const exe = await join(await appDataDir(), 'horizon', 'horizon-launcher.exe')
        await openUrl(exe)
        status.value = '已向系统请求启动 Horizon。'
    } catch (_e) {
        status.value = '未检测到 Horizon，请先从官网安装。'
    }
}

async function launchBedrock() {
    status.value = '正在尝试启动基岩版…'
    try {
        await openUrl('shell:AppsFolder\\Microsoft.MinecraftUWP_8wekyb3d8bbwe!App')
        status.value = '已向系统请求启动基岩版。'
    } catch (_e) {
        status.value = '未检测到基岩版，请先从微软商店安装（需开启开发者模式）。'
    }
}
</script>

<template>
    <div class="box-border flex min-h-full w-full flex-col gap-4 p-6">
        <div class="flex flex-col gap-1">
            <h1 class="m-0 text-2xl font-bold text-[var(--color-text-primary)]">游戏下载中心</h1>
            <p class="m-0 text-sm text-[var(--color-text-tertiary)]">
                在一个页面里下载并启动不同版本的 Minecraft。
            </p>
        </div>

        <div class="flex flex-wrap gap-2">
            <Button
                v-for="item in kinds"
                :key="item"
                :type="kind === item ? 'colored' : 'outlined'"
                :color="kind === item ? 'brand' : undefined"
                @click="kind = item; status = ''"
            >
                {{ kindLabels[item] }}
            </Button>
        </div>

        <div v-if="kind === 'java'" class="flex flex-col gap-4">
            <div class="flex flex-col gap-4 rounded-xl border border-[var(--color-border)] p-5 md:flex-row">
                <div class="flex flex-1 flex-col gap-3">
                    <label class="flex flex-col gap-1">
                        <span class="text-sm font-semibold text-[var(--color-text-primary)]">实例名称</span>
                        <input
                            v-model="instanceName"
                            type="text"
                            placeholder="留空自动生成"
                            class="rounded-lg border border-[var(--color-border)] bg-transparent px-3 py-2 text-sm text-[var(--color-text-primary)] outline-none"
                        />
                    </label>
                    <label class="flex flex-col gap-1">
                        <span class="text-sm font-semibold text-[var(--color-text-primary)]">游戏版本</span>
                        <select
                            v-model="gameVersion"
                            :disabled="versionsLoading"
                            class="rounded-lg border border-[var(--color-border)] bg-transparent px-3 py-2 text-sm text-[var(--color-text-primary)] outline-none"
                        >
                            <option v-for="v in versions" :key="v" :value="v">{{ v }}</option>
                        </select>
                    </label>
                </div>
                <div class="flex flex-1 flex-col gap-3">
                    <span class="text-sm font-semibold text-[var(--color-text-primary)]">加载器</span>
                    <div class="flex flex-wrap gap-2">
                        <Button
                            v-for="item in loaders"
                            :key="item.value"
                            :type="loader === item.value ? 'colored' : 'outlined'"
                            :color="loader === item.value ? 'brand' : undefined"
                            @click="loader = item.value"
                        >
                            {{ item.label }}
                        </Button>
                    </div>
                </div>
            </div>

            <div class="flex flex-wrap gap-2">
                <Button type="colored" color="brand" :disabled="busy" @click="handleCreateJava">
                    {{ busy ? '下载中…' : '下载并安装' }}
                </Button>
                <Button type="outlined" @click="openJavaDownload">下载 Java 运行时</Button>
            </div>
            <p class="m-0 text-xs text-[var(--color-text-tertiary)]">
                Java 版走国内镜像加速（BMCLAPI），速度与 PCL 相当。
            </p>
        </div>

        <div v-else-if="kind === 'bedrock'" class="flex flex-col gap-3 rounded-xl border border-[var(--color-border)] p-5">
            <h2 class="m-0 text-lg font-semibold text-[var(--color-text-primary)]">基岩版（Windows）</h2>
            <p class="m-0 max-w-2xl text-sm leading-relaxed text-[var(--color-text-tertiary)]">
                基岩版是微软 UWP 应用，无法由第三方启动器直接托管下载。若已安装可一键启动；未安装请前往微软商店获取（需正版账号，首次使用需开启开发者模式）。
            </p>
            <div class="flex flex-wrap gap-2">
                <Button type="colored" color="brand" @click="launchBedrock">启动基岩版</Button>
                <Button type="outlined" @click="openExternal('https://www.minecraft.net/en-us/download')">
                    前往微软商店
                </Button>
            </div>
        </div>

        <div v-else-if="kind === 'horizon'" class="flex flex-col gap-3 rounded-xl border border-[var(--color-border)] p-5">
            <h2 class="m-0 text-lg font-semibold text-[var(--color-text-primary)]">Horizon（Rust 客户端）</h2>
            <p class="m-0 max-w-2xl text-sm leading-relaxed text-[var(--color-text-tertiary)]">
                Horizon 本身没有稳定的下载直链，且需要你已用官方启动器装好 Java 版并登录微软账号。已安装可一键启动；未安装前往官网下载。
            </p>
            <div class="flex flex-wrap gap-2">
                <Button type="colored" color="brand" @click="launchHorizon">启动 Horizon</Button>
                <Button type="outlined" @click="openExternal('https://playhorizon.dev/docs/install')">
                    前往官网下载
                </Button>
            </div>
        </div>

        <div v-else class="flex flex-col gap-3 rounded-xl border border-[var(--color-border)] p-5">
            <div class="flex flex-wrap items-center justify-between gap-2">
                <h2 class="m-0 text-lg font-semibold text-[var(--color-text-primary)]">Eaglercraft（浏览器轻量版）</h2>
                <Button type="outlined" @click="openExternal('https://dev.eaglercraft.com/zh/play')">
                    在新窗口打开
                </Button>
            </div>
            <p class="m-0 text-xs text-[var(--color-text-tertiary)]">
                无需 Java，直接在下方游玩。若画面空白，请点“在新窗口打开”。
            </p>
            <iframe
                src="https://dev.eaglercraft.com/zh/play"
                class="h-[70vh] w-full rounded-lg border-0 bg-black"
                allow="fullscreen"
                title="Eaglercraft"
            />
        </div>

        <p
            v-if="status"
            class="m-0 rounded-lg bg-[var(--color-surface-3)] px-4 py-2 text-sm text-[var(--color-text-secondary)]"
        >
            {{ status }}
        </p>

        <DownloadJavaModal ref="javaModal" @downloaded="status = 'Java 已下载安装完成。'" />
    </div>
</template>

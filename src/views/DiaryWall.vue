<script setup lang="ts">
import { computed, ref, watch, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useUserStore } from '@/stores/user'
import { useDiaryStore } from '@/stores/diary'
import { useDiary } from '@/composables/useDiary'
import TimelineControl from '@/components/timeline/TimelineControl.vue'
import DiaryCard from '@/components/diary/DiaryCard.vue'
import CreateDiaryModal from '@/components/diary/CreateDiaryModal.vue'
import type { DiaryState } from '@/types'
import { STATE_NAMES, STATE_COLORS } from '@/types'
import { globalTimeline } from '@/engine/Timeline'
import { pluginLoader } from '@/engine/PluginLoader'

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()
const diaryStore = useDiaryStore()

const showCreateModal = ref(false)
const { isOwner } = useDiary()

const filterState = ref<DiaryState | 'all'>('all')
const filterTags = ref<string[]>([])
const filterType = ref<string>('all')

const isVisiting = computed(() => !!route.params.userId)

const wallOwner = computed(() => {
  if (route.params.userId) {
    return userStore.getUserById(route.params.userId as string)
  }
  return userStore.currentUser
})

const diaries = computed(() => {
  if (route.params.userId) {
    const now = globalTimeline.getTime()
    return diaryStore.getDiariesByUser(route.params.userId as string)
      .filter(d => {
        if (!d.isPublic) return false
        if (d.state === 'scheduled') return false
        if (d.schedule.publishAt && d.schedule.publishAt > now) return false
        return true
      })
  }
  return diaryStore.currentUserDiaries
})

const availableTags = computed(() => {
  return diaryStore.getAllTagsFromDiaries(diaries.value)
})

const tagStats = computed(() => {
  return diaryStore.getTagStats(diaries.value)
})

const diaryTypes = computed(() => {
  const map = pluginLoader.getDiaryTypes()
  return Array.from(map.entries())
})

const availableDiaryTypes = computed(() => {
  const typeSet = new Set<string>()
  diaries.value.forEach(d => typeSet.add(d.type))
  return typeSet
})

const typeStats = computed(() => {
  const stats: Record<string, number> = {}
  diaries.value.forEach(d => {
    stats[d.type] = (stats[d.type] || 0) + 1
  })
  return stats
})

const stateStats = computed(() => {
  const stats: Record<string, number> = {
    all: diaries.value.length
  }
  
  diaries.value.forEach(d => {
    stats[d.state] = (stats[d.state] || 0) + 1
  })
  
  return stats
})

const filteredDiaries = computed(() => {
  let result = diaries.value
  
  if (filterState.value !== 'all') {
    result = result.filter(d => d.state === filterState.value)
  }
  
  if (filterType.value !== 'all') {
    result = result.filter(d => d.type === filterType.value)
  }
  
  if (filterTags.value.length > 0) {
    result = result.filter(d => {
      if (!d.tags || d.tags.length === 0) return false
      return filterTags.value.some(tag => d.tags.includes(tag))
    })
  }
  
  return result
})

const canCreate = computed(() => {
  return !isVisiting.value && userStore.currentUserId
})

function startVisiting() {
  if (route.params.userId) {
    userStore.startVisiting(route.params.userId as string)
  }
}

function handleDiaryCreated() {
  showCreateModal.value = false
}

function updateQueryParams() {
  const query: Record<string, string> = {}
  if (filterState.value !== 'all') {
    query.state = filterState.value
  }
  if (filterTags.value.length > 0) {
    query.tags = filterTags.value.join(',')
  }
  if (filterType.value !== 'all') {
    query.type = filterType.value
  }
  
  router.replace({
    path: route.path,
    params: route.params,
    query
  })
}

const FILTER_STORAGE_KEY = 'diaryWallFilters'

function saveFiltersToStorage() {
  const filters = {
    state: filterState.value,
    tags: filterTags.value,
    type: filterType.value
  }
  try {
    localStorage.setItem(FILTER_STORAGE_KEY, JSON.stringify(filters))
  } catch (e) {
    // ignore storage errors
  }
}

function loadFiltersFromStorage(): { state?: string; tags?: string[]; type?: string } | null {
  try {
    const stored = localStorage.getItem(FILTER_STORAGE_KEY)
    if (stored) {
      return JSON.parse(stored)
    }
  } catch (e) {
    // ignore storage errors
  }
  return null
}

function initFromQueryParams() {
  const query = route.query
  
  const hasQueryFilters = query.state || query.tags || query.type
  
  if (!hasQueryFilters) {
    const stored = loadFiltersFromStorage()
    if (stored) {
      if (stored.state) {
        const validStates: (DiaryState | 'all')[] = ['all', 'scheduled', 'fresh', 'rotting', 'rotted', 'dying', 'dead']
        if (validStates.includes(stored.state as any)) {
          filterState.value = stored.state as any
        }
      }
      if (stored.tags && Array.isArray(stored.tags)) {
        filterTags.value = stored.tags
      }
      if (stored.type) {
        filterType.value = stored.type
      }
      return
    }
  }
  
  if (query.state && typeof query.state === 'string') {
    const validStates: (DiaryState | 'all')[] = ['all', 'scheduled', 'fresh', 'rotting', 'rotted', 'dying', 'dead']
    if (validStates.includes(query.state as any)) {
      filterState.value = query.state as any
    }
  }
  
  if (query.tags && typeof query.tags === 'string') {
    const tags = query.tags.split(',').filter(Boolean)
    filterTags.value = tags
  }
  
  if (query.type && typeof query.type === 'string') {
    filterType.value = query.type
  }
}

function toggleTag(tag: string) {
  const index = filterTags.value.indexOf(tag)
  if (index === -1) {
    filterTags.value.push(tag)
  } else {
    filterTags.value.splice(index, 1)
  }
}

function clearAllFilters() {
  filterState.value = 'all'
  filterTags.value = []
  filterType.value = 'all'
  try {
    localStorage.removeItem(FILTER_STORAGE_KEY)
  } catch (e) {
    // ignore
  }
}

function visitUser(userId: string) {
  userStore.startVisiting(userId)
  
  const query: Record<string, string> = {}
  if (filterState.value !== 'all') {
    query.state = filterState.value
  }
  if (filterTags.value.length > 0) {
    query.tags = filterTags.value.join(',')
  }
  if (filterType.value !== 'all') {
    query.type = filterType.value
  }
  
  router.push({
    path: `/visit/${userId}`,
    query
  })
}

function goHome() {
  const query: Record<string, string> = {}
  if (filterState.value !== 'all') {
    query.state = filterState.value
  }
  if (filterTags.value.length > 0) {
    query.tags = filterTags.value.join(',')
  }
  if (filterType.value !== 'all') {
    query.type = filterType.value
  }
  
  router.push({
    path: '/',
    query
  })
}

function getTypeName(typeId: string): string {
  const type = pluginLoader.getDiaryType(typeId)
  return type?.name || typeId
}

const activeFilterCount = computed(() => {
  let count = 0
  if (filterState.value !== 'all') count++
  if (filterTags.value.length > 0) count++
  if (filterType.value !== 'all') count++
  return count
})

watch([filterState, filterTags, filterType], () => {
  updateQueryParams()
  saveFiltersToStorage()
}, { deep: true })

watch(() => route.params.userId, () => {
  startVisiting()
}, { immediate: true })

watch(() => route.query, () => {
  initFromQueryParams()
}, { immediate: true })

onMounted(() => {
  startVisiting()
})
</script>

<template>
  <div class="space-y-6">
    <div class="flex items-center justify-between flex-wrap gap-4">
      <div>
        <h1 class="font-vt323 text-3xl text-diary-fresh glow-text mb-1">
          {{ isVisiting ? `${wallOwner?.name} 的日记墙` : '我的日记墙' }}
        </h1>
        <p class="text-gray-400 font-vt323">
          {{ isVisiting ? '正在串门，轻手轻脚...' : '每篇日记都有自己的生命周期' }}
        </p>
      </div>
      
      <div class="flex items-center gap-3">
        <div class="relative">
          <select
            class="appearance-none bg-gray-800/50 border-2 border-gray-700 rounded px-4 py-2 pr-8 font-vt323 text-sm text-gray-300 hover:border-gray-500 focus:border-diary-fresh transition-colors cursor-pointer outline-none"
            :value="isVisiting ? (route.params.userId as string) : ''"
            @change="(e) => {
              const val = (e.target as HTMLSelectElement).value
              if (val) {
                visitUser(val)
              } else {
                goHome()
              }
            }"
          >
            <option value="">🏠 我的日记墙</option>
            <option
              v-for="user in userStore.publicUsers"
              :key="user.id"
              :value="user.id"
            >
              👀 串门: {{ user.name }}
            </option>
          </select>
          <span class="absolute right-2 top-1/2 -translate-y-1/2 text-gray-500 pointer-events-none text-xs">▼</span>
        </div>
        
        <button
          v-if="canCreate"
          class="btn-pixel text-diary-fresh border-diary-fresh"
          @click="showCreateModal = true"
        >
          ✏️ 写新日记
        </button>
      </div>
    </div>
    
    <TimelineControl />
    
    <div class="space-y-4">
      <div class="flex items-center justify-between flex-wrap gap-2">
        <h2 class="font-vt323 text-lg text-diary-fresh/80">
          📊 状态筛选
        </h2>
        <button
          v-if="activeFilterCount > 0"
          class="text-xs font-vt323 text-gray-400 hover:text-diary-fresh transition-colors"
          @click="clearAllFilters"
        >
          ✕ 清除所有筛选 ({{ activeFilterCount }})
        </button>
      </div>
      
      <div class="flex flex-wrap gap-2">
        <button
          v-for="(count, state) in stateStats"
          :key="state"
          class="px-3 py-1 rounded font-vt323 text-sm transition-all border-2"
          :class="[
            filterState === state 
              ? 'bg-diary-fresh/20 border-diary-fresh text-diary-fresh' 
              : 'bg-gray-800/50 border-gray-700 text-gray-400 hover:border-gray-500'
          ]"
          :style="state !== 'all' ? { 
            color: filterState === state ? STATE_COLORS[state as DiaryState] : undefined,
            borderColor: filterState === state ? STATE_COLORS[state as DiaryState] : undefined 
          } : {}"
          @click="filterState = state as any"
        >
          {{ state === 'all' ? '全部' : STATE_NAMES[state as DiaryState] }} ({{ count }})
        </button>
      </div>
    </div>
    
    <div v-if="diaryTypes.length > 0" class="space-y-4">
      <h2 class="font-vt323 text-lg text-diary-fresh/80">
        📝 类型筛选
      </h2>
      
      <div class="flex flex-wrap gap-2">
        <button
          class="px-3 py-1 rounded font-vt323 text-sm transition-all border-2"
          :class="[
            filterType === 'all' 
              ? 'bg-blue-500/20 border-blue-500 text-blue-400' 
              : 'bg-gray-800/50 border-gray-700 text-gray-400 hover:border-gray-500'
          ]"
          @click="filterType = 'all'"
        >
          全部类型 ({{ diaries.length }})
        </button>
        <button
          v-for="[id, type] in diaryTypes"
          :key="id"
          v-show="availableDiaryTypes.has(id)"
          class="px-3 py-1 rounded font-vt323 text-sm transition-all border-2"
          :class="[
            filterType === id 
              ? 'bg-blue-500/20 border-blue-500 text-blue-400' 
              : 'bg-gray-800/50 border-gray-700 text-gray-400 hover:border-gray-500'
          ]"
          @click="filterType = id"
        >
          {{ type.name }} ({{ typeStats[id] || 0 }})
        </button>
      </div>
    </div>
    
    <div v-if="availableTags.length > 0" class="space-y-4">
      <h2 class="font-vt323 text-lg text-diary-fresh/80">
        🏷️ 标签筛选
        <span v-if="filterTags.length > 0" class="text-sm text-gray-400 ml-2">
          (已选 {{ filterTags.length }} 个，点击切换)
        </span>
      </h2>
      
      <div class="flex flex-wrap gap-2">
        <button
          v-for="tag in availableTags"
          :key="tag"
          class="px-3 py-1 rounded font-vt323 text-sm transition-all border-2"
          :class="[
            filterTags.includes(tag)
              ? 'bg-purple-500/20 border-purple-500 text-purple-400'
              : 'bg-gray-800/50 border-gray-700 text-gray-400 hover:border-gray-500'
          ]"
          @click="toggleTag(tag)"
        >
          #{{ tag }} ({{ tagStats[tag] || 0 }})
        </button>
      </div>
    </div>
    
    <div v-if="activeFilterCount > 0" class="flex items-center gap-2 p-3 bg-gray-800/30 rounded-lg border border-gray-700">
      <span class="font-vt323 text-sm text-diary-fresh">🔍 当前筛选：</span>
      <span
        v-if="filterState !== 'all'"
        class="px-2 py-0.5 rounded text-xs font-vt323 bg-diary-fresh/10 text-diary-fresh border border-diary-fresh/30"
      >
        状态: {{ STATE_NAMES[filterState as DiaryState] }}
      </span>
      <span
        v-if="filterType !== 'all'"
        class="px-2 py-0.5 rounded text-xs font-vt323 bg-blue-500/10 text-blue-400 border border-blue-500/30"
      >
        类型: {{ getTypeName(filterType) }}
      </span>
      <template v-if="filterTags.length > 0">
        <span
          v-for="tag in filterTags"
          :key="tag"
          class="px-2 py-0.5 rounded text-xs font-vt323 bg-purple-500/10 text-purple-400 border border-purple-500/30"
        >
          #{{ tag }}
        </span>
      </template>
      <span class="font-vt323 text-sm text-gray-400 ml-auto">
        共 {{ filteredDiaries.length }} 篇日记
      </span>
    </div>
    
    <div class="ascii-divider">
      ----------------------------------------------------------------
    </div>
    
    <div v-if="filteredDiaries.length === 0" class="text-center py-16">
      <div class="text-6xl mb-4">📭</div>
      <p class="text-gray-500 font-vt323 text-xl">
        {{ canCreate ? '没有符合条件的日记，换个筛选试试？' : '这里还没有符合条件的公开日记' }}
      </p>
      <button
        v-if="activeFilterCount > 0"
        class="mt-4 btn-pixel text-diary-fresh border-diary-fresh text-sm"
        @click="clearAllFilters"
      >
        清除筛选条件
      </button>
    </div>
    
    <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
      <DiaryCard
        v-for="diary in filteredDiaries"
        :key="diary.id"
        :diary="diary"
        :isOwner="!isVisiting"
      />
    </div>
    
    <CreateDiaryModal
      v-if="showCreateModal"
      @close="showCreateModal = false"
      @created="handleDiaryCreated"
    />
  </div>
</template>

<script setup>
import { computed, nextTick, ref, watch } from 'vue'

const storageKey = 'daylight-planner-tasks'
const themeStorageKey = 'daylight-planner-theme'
const categoryStorageKey = 'daylight-planner-categories'
const defaultCategories = ['Personal', 'Work', 'Wellbeing']
const today = new Date()
const dateLabel = new Intl.DateTimeFormat('en', {
  weekday: 'long',
  month: 'long',
  day: 'numeric',
}).format(today)

const starterTasks = [
  { id: 1, title: 'Review project roadmap', category: 'Work', done: true },
  { id: 2, title: 'Prepare notes for the team sync', category: 'Work', done: false },
  { id: 3, title: 'Take a proper lunch break', category: 'Personal', done: false },
  { id: 4, title: 'Go for an evening walk', category: 'Wellbeing', done: false },
]

function normalizeCategory(value) { //first comment
  return String(value ?? '').trim().replace(/\s+/g, ' ').slice(0, 30)
}

function uniqueCategories(values) {
  const seen = new Set()

  return values.reduce((result, value) => {
    const name = normalizeCategory(value)
    const key = name.toLowerCase()
    if (!name || seen.has(key)) return result

    seen.add(key)
    result.push(name)
    return result
  }, [])
}

function categorySlug(category) {
  return normalizeCategory(category)
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '') || 'general'
}

function categoryClasses(category) {
  const slug = categorySlug(category)
  if (slug === 'work') {
    return 'bg-[#f0f3f6] text-[#8190a0] dark:bg-[#303b46] dark:text-[#b5c3d0]'
  }
  if (slug === 'wellbeing') {
    return 'bg-[#fbf3e8] text-[#be9861] dark:bg-[#473c2d] dark:text-[#d5b887]'
  }
  return 'bg-[#f2f5ef] text-[#7e927f] dark:bg-[#344238] dark:text-[#b2c6b4]'
}

function loadTasks() {
  try {
    const savedTasks = localStorage.getItem(storageKey)
    if (!savedTasks) return starterTasks

    const parsedTasks = JSON.parse(savedTasks)
    return Array.isArray(parsedTasks) ? parsedTasks : starterTasks
  } catch (error) {
    console.error('Unable to load saved tasks:', error)
    return starterTasks
  }
}

function loadCategories(taskList) {
  const taskCategories = taskList.map((task) => task?.category)

  try {
    const savedCategories = localStorage.getItem(categoryStorageKey)
    const parsedCategories = savedCategories ? JSON.parse(savedCategories) : []
    const extraCategories = Array.isArray(parsedCategories) ? parsedCategories : []
    return uniqueCategories([...defaultCategories, ...extraCategories, ...taskCategories])
  } catch (error) {
    console.error('Unable to load saved categories:', error)
    return uniqueCategories([...defaultCategories, ...taskCategories])
  }
}

function loadDarkMode() {
  try {
    return localStorage.getItem(themeStorageKey) === 'dark'
  } catch (error) {
    console.error('Unable to load saved theme:', error)
    return false
  }
}

const initialTasks = loadTasks()
const tasks = ref(initialTasks)
const categories = ref(loadCategories(initialTasks))
const isDarkMode = ref(loadDarkMode())
const newTask = ref('')
const newTaskCategory = ref(categories.value[0] ?? 'Personal')
const isAddingCategory = ref(false)
const newCategoryName = ref('')
const newCategoryInput = ref(null)
const editingTaskId = ref(null)
const editedTaskTitle = ref('')
const activeFilter = ref('All')
const filters = ['All', 'To do', 'Done']
const activeCategory = ref('')

const completedCount = computed(() => tasks.value.filter((task) => task.done).length)
const remainingCount = computed(() => tasks.value.length - completedCount.value)
const progress = computed(() => (
  tasks.value.length ? Math.round((completedCount.value / tasks.value.length) * 100) : 0
))
const filteredTasks = computed(() => tasks.value.filter((task) => {
  if (activeFilter.value === 'To do' && task.done) return false
  if (activeFilter.value === 'Done' && !task.done) return false
  if (activeCategory.value && task.category?.toLowerCase() !== activeCategory.value.toLowerCase()) return false
  return true
}))
const emptyState = computed(() => {
  const category = activeCategory.value

  if (category && activeFilter.value === 'Done') {
    return {
      icon: '✦',
      title: `Nothing completed in ${category} yet.`,
      copy: 'Check off a task when you finish it.',
    }
  }
  if (category && activeFilter.value === 'To do') {
    return {
      icon: '☁',
      title: `All clear in ${category}.`,
      copy: 'Add a task above whenever you’re ready.',
    }
  }
  if (category) {
    return {
      icon: '☁',
      title: `No tasks in ${category} yet.`,
      copy: 'Add a task above whenever you’re ready.',
    }
  }
  if (activeFilter.value === 'Done') {
    return {
      icon: '✦',
      title: 'Nothing completed just yet.',
      copy: 'Check off a task when you finish it.',
    }
  }
  return {
    icon: '☁',
    title: 'All clear here.',
    copy: 'Add a task above whenever you’re ready.',
  }
})

watch(
  tasks,
  (value) => {
    try {
      localStorage.setItem(storageKey, JSON.stringify(value))
    } catch (error) {
      console.error('Unable to save tasks:', error)
    }
  },
  { deep: true },
)

watch(
  categories,
  (value) => {
    try {
      localStorage.setItem(categoryStorageKey, JSON.stringify(value))
    } catch (error) {
      console.error('Unable to save categories:', error)
    }
  },
  { deep: true },
)

watch(isDarkMode, (value) => {
  try {
    localStorage.setItem(themeStorageKey, value ? 'dark' : 'light')
  } catch (error) {
    console.error('Unable to save theme:', error)
  }
})

function addTask() {
  const title = newTask.value.trim()
  if (!title) return

  tasks.value.unshift({
    id: Date.now(),
    title,
    category: newTaskCategory.value || categories.value[0],
    done: false,
  })
  newTask.value = ''
  resetFilters()
}

function resetFilters() {
  activeFilter.value = 'All'
  activeCategory.value = ''
}

function startAddingCategory() {
  isAddingCategory.value = true
  newCategoryName.value = ''
  nextTick(() => newCategoryInput.value?.focus())
}

function cancelAddingCategory() {
  isAddingCategory.value = false
  newCategoryName.value = ''
}

function addCategory() {
  const name = normalizeCategory(newCategoryName.value)
  if (!name) return

  const existing = categories.value.find((category) => category.toLowerCase() === name.toLowerCase())
  if (existing) {
    newTaskCategory.value = existing
  } else {
    categories.value.push(name)
    newTaskCategory.value = name
  }
  cancelAddingCategory()
}

function removeTask(id) {
  if (editingTaskId.value === id) cancelEditing()
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function startEditing(task) {
  editingTaskId.value = task.id
  editedTaskTitle.value = task.title
}

function cancelEditing() {
  editingTaskId.value = null
  editedTaskTitle.value = ''
}

function updateTask(id) {
  const title = editedTaskTitle.value.trim()
  if (!title) return

  const task = tasks.value.find((item) => item.id === id)
  if (!task) return

  task.title = title
  cancelEditing()
}

function clearCompleted() {
  if (tasks.value.some((task) => task.id === editingTaskId.value && task.done)) {
    cancelEditing()
  }
  tasks.value = tasks.value.filter((task) => !task.done)
}
</script>

<template>
  <div
    class="grid min-h-screen grid-cols-[252px_minmax(0,1fr)] bg-[#f5f6f2] text-[#29312d] max-[900px]:grid-cols-[215px_minmax(0,1fr)] max-[640px]:block max-[640px]:pb-[62px] dark:bg-[#171d19] dark:text-[#e2e9e3] dark:[color-scheme:dark]"
    :class="{ 'dark-mode': isDarkMode }"
  >
    <aside
      class="fixed inset-y-0 left-0 z-[2] flex w-[252px] flex-col border-r border-[#eff1ed] bg-white px-[18px] pt-[31px] pb-[18px] dark:border-[#303a33] dark:bg-[#1d2520] max-[900px]:w-[215px] max-[640px]:inset-x-0 max-[640px]:top-auto max-[640px]:bottom-0 max-[640px]:h-[62px] max-[640px]:w-full max-[640px]:flex-row max-[640px]:items-center max-[640px]:justify-center max-[640px]:border-t max-[640px]:border-t-[#e9ede7] max-[640px]:border-r-0 max-[640px]:px-4 max-[640px]:py-[6px]"
    >
      <a
        class="mb-[57px] ml-2 inline-flex w-fit items-center gap-[9px] font-heading text-[21px] font-extrabold tracking-[-1.2px] text-[#303b33] no-underline dark:text-[#e2e9e3] max-[640px]:hidden"
        href="#"
        aria-label="Daylight home"
      >
        <span class="text-[25px] leading-none text-[#81a98b]" aria-hidden="true">✳</span>
        <span>daylight</span>
      </a>

      <div class="grid gap-[6px] max-[640px]:w-full">
        <p class="mb-[9px] ml-[10px] text-[10px] font-bold tracking-[1.15px] text-[#a0a8a2] dark:text-[#9aa79d] max-[640px]:hidden">YOUR SPACE</p>
        <button
          class="flex min-h-[43px] cursor-pointer items-center gap-3 rounded-lg bg-[#eef4ee] px-[11px] text-left text-[13px] font-semibold text-[#4f765e] dark:bg-[#2a3930] dark:text-[#b1d0b4] max-[640px]:min-h-[42px] max-[640px]:justify-center"
          type="button"
        >
          <span class="w-[17px] text-center text-[19px] leading-none text-[#758d7b] dark:text-[#a4c1a8]" aria-hidden="true">◷</span>
          <span>My day</span>
          <span class="ml-auto text-[12px] text-[#83a28a] dark:text-[#a4c1a8]">{{ remainingCount }}</span>
        </button>
        <button
          class="flex min-h-[43px] cursor-pointer items-center gap-3 rounded-lg bg-transparent px-[11px] text-left text-[13px] text-[#737e76] dark:text-[#b0bcb2] max-[640px]:hidden"
          type="button"
          @click="resetFilters"
        >
          <span class="w-[17px] text-center text-[16px] leading-none text-[#758d7b] dark:text-[#a4c1a8]" aria-hidden="true">▦</span>
          <span>All tasks</span>
        </button>
      </div>

      <div
        class="relative mt-auto mb-5 overflow-hidden rounded-[11px] border border-[#edf1e9] bg-[linear-gradient(140deg,#f8faf5_0%,#f5f7f1_100%)] px-[15px] pt-[17px] pb-[18px] dark:border-[#303c33] dark:bg-[linear-gradient(140deg,#253129,#202a23)] max-[640px]:hidden"
      >
        <span class="text-[16px] text-[#a2b996]" aria-hidden="true">✦</span>
        <p class="mt-3 mb-[5px] text-[12px] font-bold">A little reminder</p>
        <p class="text-[11px] leading-[1.6] text-[#87918a] dark:text-[#aab5ac]">You don’t have to do it all at once. Just begin.</p>
      </div>

      <div class="flex items-center gap-[10px] border-t border-[#eff1ed] px-0.5 pt-[14px] pb-0.5 dark:border-[#303a33] max-[640px]:hidden">
        <div class="grid size-[34px] place-items-center rounded-full bg-[#e7eee6] font-heading text-[13px] font-bold text-[#58765e] dark:bg-[#304137] dark:text-[#b5d1b8]" aria-hidden="true">S</div>
        <div>
          <p class="text-[11px] font-bold">Sam Taylor</p>
          <p class="mt-[3px] text-[10px] text-[#9aa29d] dark:text-[#9aa79d]">Your personal space</p>
        </div>
        <span class="ml-auto tracking-[2px] text-[#909991] dark:text-[#c4cec5]" aria-hidden="true">···</span>
      </div>
    </aside>

    <main class="col-start-2 min-w-0 max-[640px]:pb-3">
      <header class="flex h-[70px] items-center justify-between border-b border-[#ebeee9] bg-white/[0.53] px-[7.1%] dark:border-[#303a33] dark:bg-[#1d2520]/90 max-[900px]:px-[5%] max-[640px]:h-[58px] max-[640px]:px-5">
        <div class="flex items-center gap-[11px] text-[11px] text-[#9ba39d] dark:text-[#9aa79d]">
          <span>My space</span>
          <span class="text-[#c4cbc5] dark:text-[#627067]">/</span>
          <strong class="font-semibold text-[#525d55] dark:text-[#c4cec5]">My day</strong>
        </div>
        <div class="flex items-center gap-[9px] max-[640px]:gap-[6px]">
          <button
            class="inline-flex cursor-pointer items-center gap-[7px] rounded-[7px] border border-[#e8ece6] bg-white px-[10px] py-2 text-[11px] text-[#77817a] dark:border-[#39453d] dark:bg-[#252e28] dark:text-[#c0cbc1] max-[640px]:size-[34px] max-[640px]:justify-center max-[640px]:p-0"
            type="button"
            :aria-label="`Switch to ${isDarkMode ? 'light' : 'dark'} mode`"
            :aria-pressed="isDarkMode"
            @click="isDarkMode = !isDarkMode"
          >
            <span class="text-[14px] text-[#829a84] dark:text-[#b0c9ad]" aria-hidden="true">{{ isDarkMode ? '☀' : '☾' }}</span>
            <span class="max-[640px]:hidden">{{ isDarkMode ? 'Light mode' : 'Dark mode' }}</span>
          </button>
          <button
            class="inline-flex cursor-pointer items-center gap-2 rounded-[7px] border border-[#e8ece6] bg-white px-[11px] py-2 text-[11px] text-[#77817a] dark:border-[#39453d] dark:bg-[#252e28] dark:text-[#c0cbc1]"
            type="button"
            aria-label="Today's date"
          >
            <span class="text-[14px] text-[#88a38a] dark:text-[#b0c9ad]" aria-hidden="true">▦</span>{{ dateLabel }}
          </button>
        </div>
      </header>

      <section class="mx-auto w-[min(100%_-_64px,805px)] pt-[49px] pb-7 max-[900px]:w-[min(100%_-_48px,805px)] max-[640px]:w-[calc(100%_-_40px)] max-[640px]:pt-[34px]">
        <div class="relative flex min-h-[149px] items-start justify-between max-[640px]:min-h-[142px]">
          <div>
            <p class="mt-1 mb-3 text-[10px] font-bold tracking-[1.22px] text-[#89a18c]">YOUR DAY, AT YOUR PACE</p>
            <h1 class="mb-[9px] font-heading text-[clamp(26px,3vw,33px)] font-bold tracking-[-1.4px] text-[#303b33] dark:text-[#e2e9e3] max-[640px]:max-w-[260px] max-[640px]:text-[26px]">Good morning, Sam <span class="text-[24px] text-[#eab968]" aria-hidden="true">☀</span></h1>
            <p class="text-[12px] text-[#89938b] dark:text-[#9aa79d] max-[640px]:max-w-[260px] max-[640px]:leading-[1.6]">A fresh day is a fresh start. Here’s what’s on your mind.</p>
          </div>
          <div class="relative mt-[-5px] mr-[25px] h-[112px] w-[136px] max-[640px]:mr-[-3px] max-[640px]:origin-top-right max-[640px]:scale-[.78]" aria-hidden="true">
            <span class="absolute top-[17px] left-10 size-[68px] rounded-full border border-[#e9e9d9] dark:border-[#555440]"></span>
            <span class="absolute top-[25px] left-[49px] text-[52px] leading-none text-[#e9bf73]">☀</span>
            <span class="absolute top-[68px] left-[5px] h-[14px] w-[43px] rounded-[20px] bg-[#eff2e9] before:absolute before:top-[-7px] before:left-2 before:size-4 before:rounded-full before:bg-inherit before:content-[''] after:absolute after:top-[-4px] after:left-[19px] after:size-[13px] after:rounded-full after:bg-inherit after:content-[''] dark:bg-[#303a32]"></span>
            <span class="absolute top-[84px] right-0 h-[11px] w-[51px] rounded-[20px] bg-[#f1f3eb] before:absolute before:top-[-6px] before:left-2 before:size-[14px] before:rounded-full before:bg-inherit before:content-[''] after:absolute after:top-[-3px] after:left-[19px] after:size-[11px] after:rounded-full after:bg-inherit after:content-[''] dark:bg-[#303a32]"></span>
          </div>
        </div>

        <section
          class="flex min-h-[106px] items-center justify-between gap-6 rounded-[11px] border border-[#e9eee7] bg-white px-6 py-[21px] shadow-[0_4px_14px_rgba(48,62,48,0.025)] dark:border-[#303a33] dark:bg-[#202822] dark:shadow-[0_4px_14px_rgba(0,0,0,0.12)] max-[640px]:flex-col max-[640px]:items-start max-[640px]:gap-[18px] max-[640px]:p-[18px]"
          aria-label="Daily progress"
        >
          <div>
            <div class="flex items-center gap-[9px]">
              <span class="grid size-[21px] place-items-center rounded-full bg-[#eff5ed] text-[12px] text-[#76a07c] dark:bg-[#2b3a2f] dark:text-[#a8c9ad]" aria-hidden="true">✓</span>
              <span class="text-[12px] font-bold text-[#3e4a41] dark:text-[#d7e0d8]">Today’s progress</span>
            </div>
            <p v-if="remainingCount > 0" class="mt-2 mb-0 ml-[30px] text-[11px] text-[#9aa29c] dark:text-[#9aa79d]">
              You’ve got this — <strong class="font-semibold text-[#6f7d71] dark:text-[#bdcbbf]">{{ remainingCount }} {{ remainingCount === 1 ? 'task' : 'tasks' }}</strong> left to go.
            </p>
            <p v-else class="mt-2 mb-0 ml-[30px] text-[11px] text-[#9aa29c] dark:text-[#9aa79d]"><strong class="font-semibold text-[#6f7d71] dark:text-[#bdcbbf]">Everything is done.</strong> Take a moment to enjoy it.</p>
          </div>
          <div class="w-[195px] shrink-0 text-right max-[640px]:w-full max-[640px]:text-left">
            <span class="mb-[7px] block font-heading text-[14px] font-bold text-[#75987b] max-[640px]:mr-2 max-[640px]:inline-block">{{ progress }}%</span>
            <div class="h-[5px] overflow-hidden rounded-[10px] bg-[#edf1eb] dark:bg-[#354139]" role="progressbar" :aria-valuenow="progress" aria-valuemin="0" aria-valuemax="100" :aria-label="`${progress}% of tasks complete`">
              <span class="block h-full rounded-[inherit] bg-[#8db194] transition-[width] duration-[180ms] ease-[ease]" :style="{ width: `${progress}%` }"></span>
            </div>
            <span class="mt-[6px] block text-[9px] text-[#a1a9a2] dark:text-[#9aa79d] max-[640px]:float-right max-[640px]:mt-[-14px]">{{ completedCount }} of {{ tasks.length }} complete</span>
          </div>
        </section>

        <section class="mt-[37px]" aria-labelledby="tasks-heading">
          <div class="mb-[18px] flex items-end justify-between gap-[14px] max-[640px]:flex-col max-[640px]:items-start">
            <div>
              <h2 id="tasks-heading" class="mb-[6px] flex items-center gap-[9px] font-heading text-[17px] font-bold tracking-[-0.5px] text-[#364139] dark:text-[#e2e9e3]">Your focus list <span class="grid size-5 place-items-center rounded-md bg-[#eaf1e9] font-sans text-[10px] font-semibold tracking-[0] text-[#719278] dark:bg-[#2b3a2f] dark:text-[#a8c9ad]">{{ tasks.length }}</span></h2>
              <p class="text-[11px] text-[#a0a8a2] dark:text-[#9aa79d]">One thing at a time. You’re doing great.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2 max-[640px]:self-end">
              <div class="flex gap-[3px] rounded-lg border border-[#e9ede7] bg-[#f8f9f6] p-[3px] dark:border-[#343e37] dark:bg-[#202822]" role="group" aria-label="Filter tasks">
                <button
                  v-for="filter in filters"
                  :key="filter"
                  type="button"
                  class="cursor-pointer rounded-md px-[10px] py-[6px] text-[10px]"
                  :class="activeFilter === filter
                    ? 'bg-white font-semibold text-[#526e58] shadow-[0_1px_3px_rgba(37,51,38,0.08)] dark:bg-[#344238] dark:text-[#c2d7c3] dark:shadow-[0_1px_3px_rgba(0,0,0,0.2)]'
                    : 'font-normal text-[#929b94] dark:text-[#a2ada4]'"
                  :aria-pressed="activeFilter === filter"
                  @click="activeFilter = filter"
                >
                  {{ filter }}
                </button>
              </div>
              <select
                v-model="activeCategory"
                class="cursor-pointer rounded-lg border border-[#e9ede7] bg-[#f8f9f6] px-[10px] py-[9px] text-[10px] hover:border-[#d7e0d5] focus-visible:outline-2 focus-visible:outline-offset-1 focus-visible:outline-[#89aa8e] dark:border-[#343e37] dark:bg-[#202822] dark:hover:border-[#465349]"
                :class="activeCategory
                  ? 'font-semibold text-[#526e58] dark:text-[#c2d7c3]'
                  : 'font-normal text-[#929b94] dark:text-[#a2ada4]'"
                aria-label="Filter by category"
              >
                <option value="">All categories</option>
                <option v-for="category in categories" :key="category" :value="category">{{ category }}</option>
              </select>
            </div>
          </div>

          <form
            class="flex min-h-12 items-center gap-[11px] rounded-[9px] border border-[#e7ece5] bg-white py-[6px] pr-2 pl-[14px] shadow-[0_3px_12px_rgba(48,62,48,0.025)] focus-within:border-[#b6cbb7] focus-within:shadow-[0_0_0_3px_rgba(132,168,137,0.11)] dark:border-[#343e37] dark:bg-[#202822] dark:shadow-none dark:focus-within:border-[#67866d] dark:focus-within:shadow-none max-[640px]:flex-wrap max-[640px]:px-[10px] max-[640px]:py-[9px]"
            @submit.prevent="addTask"
          >
            <span class="text-[21px] font-normal leading-none text-[#87a78b]" aria-hidden="true">+</span>
            <input
              v-model="newTask"
              class="w-full min-w-0 border-0 bg-transparent text-[11px] text-[#465149] outline-none placeholder:text-[#adb5ae] dark:text-[#e1e8e2] dark:placeholder:text-[#849087] max-[640px]:w-auto max-[640px]:flex-[1_1_130px]"
              type="text"
              maxlength="120"
              aria-label="New task"
              placeholder="Add a task to your day..."
            />
            <select
              v-model="newTaskCategory"
              class="max-w-[120px] shrink-0 cursor-pointer rounded-md border border-[#e7ece5] bg-[#f7f9f5] px-2 py-[7px] text-[10px] text-[#6c7f6f] hover:border-[#cddccc] focus-visible:outline-2 focus-visible:outline-offset-1 focus-visible:outline-[#89aa8e] dark:border-[#39453d] dark:bg-[#252e28] dark:text-[#c0cbc1] dark:hover:border-[#465349] max-[640px]:max-w-[104px]"
              aria-label="Task category"
            >
              <option v-for="category in categories" :key="category" :value="category">{{ category }}</option>
            </select>
            <button
              class="grid size-7 shrink-0 cursor-pointer place-items-center rounded-md border border-dashed border-[#d7e2d4] bg-transparent p-0 text-[15px] leading-none text-[#87a78b] transition-[border-color,color,background-color] duration-150 ease-[ease] hover:border-[#a9c4ac] hover:bg-[#f3f7f1] hover:text-[#5f8065] dark:border-[#465349] dark:text-[#a4c1a8] dark:hover:bg-[#2a3930] dark:hover:text-[#c2d7c3]"
              type="button"
              aria-label="Add a new category"
              :aria-expanded="isAddingCategory"
              aria-controls="new-category-form"
              @click="isAddingCategory ? cancelAddingCategory() : startAddingCategory()"
            >
              <span aria-hidden="true">{{ isAddingCategory ? '×' : '+' }}</span>
            </button>
            <button
              class="inline-flex min-w-[87px] cursor-pointer items-center justify-center gap-2 rounded-md bg-[#76967a] px-[10px] py-[9px] text-[10px] text-white transition-colors duration-150 ease-[ease] enabled:hover:bg-[#5f8065] disabled:cursor-not-allowed disabled:bg-[#aebdae] dark:bg-[#56785e] dark:enabled:hover:bg-[#63866a] dark:disabled:bg-[#45554a] dark:disabled:text-[#a5b0a7] max-[640px]:flex-auto"
              type="submit"
              :disabled="!newTask.trim()"
            >Add task <span aria-hidden="true">↗</span></button>
          </form>

          <form
            v-if="isAddingCategory"
            id="new-category-form"
            class="mt-2 flex items-center gap-[7px] rounded-lg border border-[#e7ece5] bg-[#fafbf8] py-[7px] pr-2 pl-3 dark:border-[#343e37] dark:bg-[#1b221e] max-[640px]:flex-wrap"
            @submit.prevent="addCategory"
          >
            <label class="sr-only" for="new-category-name">New category name</label>
            <input
              id="new-category-name"
              ref="newCategoryInput"
              v-model="newCategoryName"
              class="min-w-0 flex-1 rounded-[5px] border border-[#e2e9df] bg-white px-2 py-[6px] text-[11px] text-[#465149] outline-none focus:border-[#b6cbb7] focus:shadow-[0_0_0_3px_rgba(132,168,137,0.11)] dark:border-[#465349] dark:bg-[#202822] dark:text-[#e1e8e2] dark:focus:border-[#67866d] max-[640px]:basis-full"
              type="text"
              maxlength="30"
              placeholder="New category name"
            />
            <button
              class="cursor-pointer rounded-[5px] bg-[#76967a] px-[9px] py-[7px] text-[10px] text-white enabled:hover:bg-[#5f8065] disabled:cursor-not-allowed disabled:bg-[#aebdae] dark:bg-[#56785e] dark:text-white dark:enabled:hover:bg-[#63866a] dark:disabled:bg-[#45554a] dark:disabled:text-[#a5b0a7]"
              type="submit"
              :disabled="!newCategoryName.trim()"
            >Save category</button>
            <button
              class="cursor-pointer rounded-[5px] bg-[#eef4ee] px-[9px] py-[7px] text-[10px] text-[#5c7862] hover:bg-[#e4ecdf] dark:bg-[#344238] dark:text-[#c2d7c3] dark:hover:bg-[#3a4b3e]"
              type="button"
              @click="cancelAddingCategory"
            >Cancel</button>
          </form>

          <div v-if="filteredTasks.length" class="mt-3 overflow-hidden rounded-[9px] border border-[#e9ede7] bg-white dark:border-[#343e37] dark:bg-[#202822]">
            <article
              v-for="task in filteredTasks"
              :key="task.id"
              class="group flex min-h-[57px] items-center gap-[13px] border-b border-[#f0f2ef] px-[14px] last:border-b-0 dark:border-[#303a33] max-[640px]:gap-[10px] max-[640px]:px-[11px]"
            >
              <button
                class="grid size-[17px] shrink-0 cursor-pointer place-items-center rounded-full border-[1.5px] p-0 text-[10px] text-white"
                :class="task.done
                  ? 'border-[#8eae92] bg-[#8eae92] dark:border-[#719777] dark:bg-[#719777]'
                  : 'border-[#d5ded5] bg-white hover:border-[#8eae92] dark:border-[#58665b] dark:bg-[#202822] dark:hover:border-[#58665b]'"
                type="button"
                :aria-label="task.done ? `Mark ${task.title} as not done` : `Mark ${task.title} as done`"
                :aria-pressed="task.done"
                @click="task.done = !task.done"
              >
                <span v-if="task.done" aria-hidden="true">✓</span>
              </button>
              <form v-if="editingTaskId === task.id" class="flex min-w-0 flex-1 items-center gap-[5px]" @submit.prevent="updateTask(task.id)">
                <input
                  v-model="editedTaskTitle"
                  class="min-w-0 flex-1 rounded-[5px] border border-[#dfe7dd] px-2 py-[7px] text-[11px] text-[#465149] dark:border-[#465349] dark:bg-[#1b221e] dark:text-[#e1e8e2]"
                  type="text"
                  maxlength="120"
                  :aria-label="`Edit ${task.title}`"
                  @keydown.esc.prevent="cancelEditing"
                />
                <button
                  class="cursor-pointer rounded-[5px] bg-[#f2f5ef] px-[7px] py-[6px] text-[9px] text-[#657b67] enabled:hover:bg-[#e7eee5] disabled:cursor-not-allowed disabled:text-[#adb5ae] dark:bg-[#344238] dark:text-[#c2d7c3] dark:enabled:hover:bg-[#3a4b3e] dark:disabled:bg-[#344238] dark:disabled:text-[#879389]"
                  type="submit"
                  :disabled="!editedTaskTitle.trim()"
                >Save</button>
                <button
                  class="cursor-pointer rounded-[5px] bg-[#f2f5ef] px-[7px] py-[6px] text-[9px] text-[#657b67] enabled:hover:bg-[#e7eee5] disabled:cursor-not-allowed disabled:text-[#adb5ae] dark:bg-[#344238] dark:text-[#c2d7c3] dark:enabled:hover:bg-[#3a4b3e] dark:disabled:bg-[#344238] dark:disabled:text-[#879389]"
                  type="button"
                  @click="cancelEditing"
                >Cancel</button>
              </form>
              <span
                v-else
                class="min-w-0 flex-1 overflow-hidden text-ellipsis whitespace-nowrap text-[11px]"
                :class="task.done
                  ? 'text-[#a6aea7] line-through decoration-[#c4ccc4] dark:text-[#8d9990] dark:decoration-[#647168]'
                  : 'text-[#556057] dark:text-[#c4cec5]'"
              >{{ task.title }}</span>
              <span class="ml-auto rounded-[20px] px-2 py-[5px] text-[9px] max-[640px]:px-[7px]" :class="categoryClasses(task.category)">{{ task.category }}</span>
              <button
                v-if="editingTaskId !== task.id"
                class="cursor-pointer rounded-[5px] bg-transparent px-[6px] py-[5px] text-[10px] text-[#8d9b8e] opacity-0 group-hover:opacity-100 hover:bg-[#f2f5ef] hover:text-[#526e58] focus-visible:opacity-100 dark:text-[#aab9ac] dark:hover:bg-[#3a4b3e] dark:hover:text-[#d0e0d1] max-[640px]:opacity-100"
                type="button"
                :aria-label="`Edit ${task.title}`"
                @click="startEditing(task)"
              >
                Edit
              </button>
              <button
                class="size-6 shrink-0 cursor-pointer rounded-[5px] bg-transparent text-[18px] text-[#adb5ae] opacity-0 group-hover:opacity-100 hover:bg-[#f8eeee] hover:text-[#b66f6f] focus-visible:opacity-100 dark:text-[#a0aaa2] dark:hover:bg-[#443333] dark:hover:text-[#e0aaaa] max-[640px]:opacity-100"
                type="button"
                :aria-label="`Delete ${task.title}`"
                @click="removeTask(task.id)"
              >×</button>
            </article>
          </div>
          <div v-else class="mt-3 flex min-h-[150px] flex-col items-center justify-center rounded-[9px] border border-dashed border-[#dfe6dc] bg-white/45 text-center dark:border-[#3a463d] dark:bg-[#202822]/60">
            <span class="mb-[9px] text-[23px] text-[#9fb59b]" aria-hidden="true">{{ emptyState.icon }}</span>
            <p class="mb-[5px] text-[12px] font-semibold text-[#657369] dark:text-[#c1ccc2]">{{ emptyState.title }}</p>
            <span class="text-[10px] text-[#a0aaa1] dark:text-[#9ba79d]">{{ emptyState.copy }}</span>
          </div>

          <div v-if="completedCount > 0" class="flex justify-between px-[3px] pt-[13px] text-[10px] text-[#9aa39c] dark:text-[#9ba79d]">
            <span>{{ completedCount }} {{ completedCount === 1 ? 'task' : 'tasks' }} completed today</span>
            <button
              class="cursor-pointer bg-transparent p-0 text-[10px] text-[#7e9782] hover:text-[#536f59] hover:underline dark:text-[#b0c9b3] dark:hover:text-[#d3e2d4]"
              type="button"
              @click="clearCompleted"
            >Clear completed</button>
          </div>
        </section>

        <footer class="mt-[50px] flex justify-center gap-[6px] text-[10px] text-[#b0b8b1] dark:text-[#87938a] max-[640px]:mt-9">
          <span>Made for a more mindful day</span>
          <span class="text-[9px] text-[#caa89b]" aria-hidden="true">♥</span>
        </footer>
      </section>
    </main>
  </div>
</template>

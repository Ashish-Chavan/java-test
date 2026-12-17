<script setup lang="ts" generic="T extends { id: string | number }">
import { computed, useId } from 'vue'

export interface ColumnDef<TItem> {
  key: keyof TItem
  label: string
  sortable?: boolean
}

// 1. Reactive Props Destructure (Vue 3.5+)
// Destructured props remain reactive without needing `toRefs()`
const {
  items,
  columns,
  emptyMessage = 'No records match your criteria.',
  striped = true,
} = defineProps<{
  items: T[]
  columns: ColumnDef<T>[]
  emptyMessage?: string
  striped?: boolean
}>()

// 2. Typed Events (Vue 3.3+ Tuple Syntax)
const emit = defineEmits<{
  rowClick: [item: T]
}>()

// 3. defineModel with Modifiers & Transformers
// Supports <SmartDataGrid v-model:search.trim.lowercase="query" />
const [searchQuery, searchModifiers] = defineModel<string, 'trim' | 'lowercase'>('search', {
  default: '',
  set(value) {
    let val = value
    if (searchModifiers.trim) val = val.trim()
    if (searchModifiers.lowercase) val = val.toLowerCase()
    return val
  },
})

// Multiple independent two-way bindings
const selectedIds = defineModel<Array<T['id']>>('selected', { default: () => [] })

// 4. Strongly-Typed Scoped Slots
defineSlots<{
  header?: (props: { totalCount: number }) => any
  // Dynamic cell slots inferred from column keys
  [K in `cell-${string}`]?: (props: { item: T; value: unknown }) => any
  actions?: (props: { item: T }) => any
}>()

// 5. SSR-Safe Unique ID Generation (Vue 3.5+)
const searchInputId = useId()

// Computed filtering
const filteredItems = computed(() => {
  if (!searchQuery.value) return items
  const term = searchQuery.value.toLowerCase()
  return items.filter((item) =>
    Object.values(item).some((val) => String(val).toLowerCase().includes(term))
  )
})

function toggleSelection(id: T['id']) {
  const index = selectedIds.value.indexOf(id)
  if (index === -1) {
    selectedIds.value = [...selectedIds.value, id]
  } else {
    selectedIds.value = selectedIds.value.filter((item) => item !== id)
  }
}

// 6. Expose public methods to parent via Template Refs
defineExpose({
  clearSelection: () => {
    selectedIds.value = []
  },
  filteredCount: computed(() => filteredItems.value.length),
})
</script>

<template>
  <section class="grid-wrapper">
    <header class="grid-toolbar">
      <slot name="header" :total-count="filteredItems.length">
        <h3>Records ({{ filteredItems.length }})</h3>
      </slot>

      <div class="search-box">
        <label :for="searchInputId" class="sr-only">Filter records</label>
        <input
          :id="searchInputId"
          v-model="searchQuery"
          type="search"
          placeholder="Search..."
        />
      </div>
    </header>

    <table v-if="filteredItems.length" :class="{ 'is-striped': striped }">
      <thead>
        <tr>
          <th style="width: 40px">Select</th>
          <th v-for="col in columns" :key="String(col.key)">
            {{ col.label }}
          </th>
          <th v-if="$slots.actions">Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="item in filteredItems"
          :key="item.id"
          @click="emit('rowClick', item)"
        >
          <td @click.stop>
            <input
              type="checkbox"
              :checked="selectedIds.includes(item.id)"
              @change="toggleSelection(item.id)"
            />
          </td>
          <td v-for="col in columns" :key="String(col.key)">
            <!-- Dynamic named slot fallback to raw value -->
            <slot
              :name="`cell-${String(col.key)}`"
              :item="item"
              :value="item[col.key]"
            >
              {{ item[col.key] }}
            </slot>
          </td>
          <td v-if="$slots.actions" @click.stop>
            <slot name="actions" :item="item" />
          </td>
        </tr>
      </tbody>
    </table>

    <p v-else class="empty-state">{{ emptyMessage }}</p>
  </section>
</template>

<style scoped>
.grid-wrapper {
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 1rem;
}
.grid-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}
table {
  width: 100%;
  border-collapse: collapse;
}
th, td {
  padding: 0.75rem;
  text-align: left;
  border-bottom: 1px solid #edf2f7;
}
tbody tr {
  cursor: pointer;
}
.is-striped tbody tr:nth-child(even) {
  background-color: #f8fafc;
}
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
}
</style>

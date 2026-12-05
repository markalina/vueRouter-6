<script setup>
import { ref, computed } from 'vue'

const students = ref([
  { id: 1, name: 'Алия Иванова', grade: 85 },
  { id: 2, name: 'Борис Петров', grade: 92 },
  { id: 3, name: 'Вера Сидорова', grade: 78 },
])

const columns = [
  { name: 'name', label: 'Имя', field: 'name', align: 'left', sortable: true },
  { name: 'grade', label: 'Оценка', field: 'grade', align: 'center', sortable: true },
  { name: 'actions', label: 'Действия', field: 'actions', align: 'right' },
]

// Поиск
const search = ref('')

const filteredStudents = computed(() => {
  const query = search.value.trim().toLowerCase()
  return students.value.filter((s) =>
    s.name.toLowerCase().includes(query)
  )
})
</script>

<template>
  <q-page padding>
    <div class="text-h5 q-mb-md">Список студентов</div>

      <q-table
        title="Студенты"
        :rows="filteredStudents"
        :columns="columns"
        row-key="id"
        flat
        bordered
        no-data-label="Студенты не найдены"
      >
        <template #top-right>
          <q-input
            v-model="search"
            dense
            outlined
            debounce="300"
            placeholder="Поиск по имени"
          >
            <template #append>
              <q-icon name="search" />
            </template>
          </q-input>
        </template>

        <template #body-cell-actions="props">
          <q-td :props="props">
            <q-btn
              label="Подробнее"
              color="primary"
              size="sm"
              unelevated
              icon-right="arrow_forward"
              :to="{ name: 'student', params: { id: props.row.id } }"
            />
          </q-td>
        </template>
      </q-table>
  </q-page>
</template>
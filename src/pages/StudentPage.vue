<script setup>
import { computed, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { PASS_GRADE } from '@/constants'

const route = useRoute()
const router = useRouter()

const students = [
  { id: 1, name: 'Алия Иванова', grade: 85 },
  { id: 2, name: 'Борис Петров', grade: 92 },
  { id: 3, name: 'Вера Сидорова', grade: 78 },
]

const studentId = computed(() => Number(route.params.id))

const student = computed(() =>
  students.find((s) => s.id === studentId.value) || null
)

const status = computed(() => {
  if (!student.value) return ''
  return student.value.grade >= PASS_GRADE ? 'Сдал' : 'Не сдал'
})

const currentIndex = computed(() =>
  students.findIndex((s) => s.id === studentId.value)
)

const prevStudent = computed(() =>
  currentIndex.value > 0 ? students[currentIndex.value - 1] : null
)

const nextStudent = computed(() =>
  currentIndex.value >= 0 && currentIndex.value < students.length - 1
    ? students[currentIndex.value + 1]
    : null
)

function goBack() {
  router.push('/students')
}

function goTo(id) {
  router.push({ name: 'student', params: { id } })
}

watch(
  student,
  (value) => {
    if (value === null) {
      setTimeout(() => {
        router.push('/students')
      }, 3000)
    }
  },
  { immediate: true }
)
</script>

<template>
  <q-page padding>
    <q-btn
      flat
      color="primary"
      icon="arrow_back"
      label="Назад к списку"
      class="q-mb-lg"
      @click="goBack"
    />

    <div v-if="student" class="flex column" style="gap: 16px;">
      <h3 class="q-mt-none q-mb-none">{{ student.name }}</h3>

      <div>
        <q-chip color="primary" text-color="white">
          ID: {{ student.id }}
        </q-chip>
      </div>

      <q-banner class="bg-grey-2" rounded>
        <div class="text-h6">Оценка: {{ student.grade }}</div>
        <div
          class="text-subtitle1 q-mt-xs"
          :class="status === 'Сдал' ? 'text-positive' : 'text-negative'"
        >
          Статус: <strong>{{ status }}</strong>
        </div>
      </q-banner>

      <div class="row justify-between">
        <q-btn
          outline
          color="primary"
          icon="chevron_left"
          label="Предыдущий"
          :disable="!prevStudent"
          @click="prevStudent && goTo(prevStudent.id)"
        />
        <q-btn
          outline
          color="primary"
          icon-right="chevron_right"
          label="Следующий"
          :disable="!nextStudent"
          @click="nextStudent && goTo(nextStudent.id)"
        />
      </div>
    </div>

    <q-banner v-else class="bg-negative text-white" rounded>
      <template #avatar>
        <q-icon name="error" size="md" />
      </template>
      <div class="text-subtitle1">
        Студент с ID {{ studentId }} не найден. Перенаправление через 3 секунды…
      </div>
      <template #action>
        <q-btn flat color="white" label="Вернуться к списку" @click="goBack" />
      </template>
    </q-banner>
  </q-page>
</template>
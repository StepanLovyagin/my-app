<template>
  <div class="container mt-5 mb-5">
    <h1 class="text-center main-title mb-4">
      Панель управления курсами | LearnSpace
    </h1>

    <div class="row">
      <div class="col-md-4">
        <div class="card p-3 shadow-sm mb-4">
          <h5 class="card-title text-center mb-3">Новое обучение</h5>
          <form @submit.prevent="addNewCourse">
            <div class="mb-2">
              <label class="small fw-bold">Название:</label>
              <input v-model="form.name" type="text" class="form-control" required>
            </div>
            <div class="mb-2">
              <label class="small fw-bold">Описание:</label>
              <textarea v-model="form.info" class="form-control" rows="3" required></textarea>
            </div>
            <div class="mb-3">
              <label class="small fw-bold">Статус:</label>
              <select v-model="form.state" class="form-select">
                <option value="В планах">В планах</option>
                <option value="Учусь">Учусь</option>
                <option value="Готово">Готово</option>
              </select>
            </div>
            <button class="btn btn-primary w-100" type="submit">Добавить</button>
          </form>
        </div>
      </div>

      <div class="col-md-8">
        <div class="alert alert-info py-2 shadow-sm" v-if="myList.length > 0">
          <div class="d-flex justify-content-between align-items-center">
            <span>Прогресс обучения: <strong>{{ progress }}%</strong></span>
            <div class="progress w-50" style="height: 10px;">
              <div class="progress-bar bg-success" :style="{ width: progress + '%' }"></div>
            </div>
          </div>
        </div>

        <div class="d-flex gap-2 mb-4">
          <input v-model="search" type="text" class="form-control" placeholder="Найти курс...">
          <select v-model="sortBy" class="form-select w-25">
            <option value="date">По дате</option>
            <option value="name">По имени</option>
          </select>
        </div>

        <div v-if="myList.length === 0" class="text-center py-5 border rounded bg-white text-muted">
          Тут пока ничего нет. Добавьте первый курс!
        </div>

        <div v-for="item in filteredCourses" :key="item.id" class="card mb-3 shadow-sm course-card">
          <div class="card-body">
            <div class="d-flex justify-content-between">
              <h5 class="fw-bold m-0">{{ item.name }}</h5>
              <span class="badge" :class="getBadgeClass(item.state)">{{ item.state }}</span>
            </div>
            <p class="text-muted mt-2 small">{{ item.info }}</p>
            <hr>
            <div class="d-flex justify-content-end gap-2">
              <button v-if="item.state !== 'Готово'" @click="setDone(item.id)" class="btn btn-sm btn-success">Сделано</button>
              <button @click="deleteItem(item.id)" class="btn btn-sm btn-danger">Удалить</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const myList = ref(JSON.parse(localStorage.getItem('my_courses_data')) || [])
const search = ref('')
const sortBy = ref('date')

const form = ref({
  name: '',
  info: '',
  state: 'В планах'
})

watch(myList, (val) => {
  localStorage.setItem('my_courses_data', JSON.stringify(val))
}, { deep: true })

function addNewCourse() {
  const newObj = {
    id: Date.now(),
    name: form.value.name,
    info: form.value.info,
    state: form.value.state
  }
  myList.value.push(newObj)
  form.value.name = ''
  form.value.info = ''
  form.value.state = 'В планах'
}

function deleteItem(id) {
  if (confirm('Удалить этот курс?')) {
    myList.value = myList.value.filter(c => c.id !== id)
  }
}

function setDone(id) {
  const found = myList.value.find(c => c.id === id)
  if (found) {
    found.state = 'Готово'
  }
}

function getBadgeClass(state) {
  if (state === 'Готово') return 'bg-success'
  if (state === 'Учусь') return 'bg-warning text-dark'
  return 'bg-secondary'
}

const progress = computed(function() {
  if (myList.value.length === 0) return 0
  const done = myList.value.filter(c => c.state === 'Готово').length
  return Math.round((done / myList.value.length) * 100)
})

const filteredCourses = computed(function() {
  let temp = myList.value

  if (search.value) {
    temp = temp.filter(c => c.name.toLowerCase().includes(search.value.toLowerCase()))
  }

  if (sortBy.value === 'name') {
    temp.sort((a, b) => a.name.localeCompare(b.name))
  } else {
    temp.sort((a, b) => b.id - a.id)
  }

  return temp
})
</script>

<style scoped>
.main-title {
  color: #2c3e50;
  border-bottom: 2px solid #3498db;
  display: inline-block;
  padding-bottom: 10px;
}
.container {
  max-width: 1000px;
}
.course-card:hover {
  border-color: #3498db;
  transform: scale(1.01);
  transition: 0.2s;
}
</style>
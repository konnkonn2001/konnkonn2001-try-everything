<script setup>
import axios from 'axios'
import { ref, onMounted } from 'vue'
import HelloWorld from './components/HelloWorld.vue'

// 予約情報の状態
const reservation = ref({
  name: '',
  date: '',
  time: '',
  course: ''
})

// ゴルフ場リスト
const courses = ref([
  { id: 1, name: '富士ゴルフクラブ' },
  { id: 2, name: '箱根カントリー倶楽部' },
  { id: 3, name: '湘南ゴルフリゾート' }
])

const golfCourses = ref([])

async function fetchGolfCourses() {
  const appId = '取得したAPIキー'
  const url = `https://app.rakuten.co.jp/services/api/Gora/GoraGolfCourseSearch/20170623?applicationId=${appId}&keyword=富士`
  const res = await axios.get(url)
  golfCourses.value = res.data.Items
}

function submitReservation() {
  alert(`予約完了: ${reservation.value.name}さん, ${reservation.value.date} ${reservation.value.time}, ${reservation.value.course}`)
}

onMounted(() => {
  fetchGolfCourses()
})
</script>

<template>
  <el-card class="reservation-form" shadow="hover">
    <h2>ゴルフ場予約フォーム</h2>
    <el-form @submit.prevent="submitReservation" :model="reservation" label-width="80px">
      <el-form-item label="名前">
        <el-input v-model="reservation.name" required />
      </el-form-item>
      <el-form-item label="予約日">
        <el-date-picker
          v-model="reservation.date"
          type="date"
          placeholder="日付を選択"
          style="width: 100%;"
          required
        />
      </el-form-item>
      <el-form-item label="予約時間">
        <el-time-picker
          v-model="reservation.time"
          placeholder="時間を選択"
          style="width: 100%;"
          required
        />
      </el-form-item>
      <el-form-item label="ゴルフ場">
        <el-select v-model="reservation.course" placeholder="ゴルフ場を選択" required>
          <el-option
            v-for="course in courses"
            :key="course.id"
            :label="course.name"
            :value="course.name"
          />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="submitReservation">予約する</el-button>
      </el-form-item>
    </el-form>
  </el-card>
</template>



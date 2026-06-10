<template>
  <div class="exchanges">
    <div class="card">
      <h1 class="page-title">交换进度看板</h1>

      <div class="stage-filter">
        <div
          v-for="stage in stages"
          :key="stage.value"
          class="filter-tab"
          :class="{ active: activeStage === stage.value }"
          @click="activeStage = stage.value"
        >
          <span class="tab-name">{{ stage.label }}</span>
          <span class="tab-count">({{ getStageCount(stage.value) }})</span>
        </div>
      </div>

      <div class="exchange-list">
        <div v-for="exchange in filteredExchanges" :key="exchange.id" class="exchange-card">
          <div class="exchange-header">
            <div class="exchange-users">
              <el-avatar :src="getUserAvatar(exchange.initiatorId)" :size="40" />
              <el-icon class="exchange-icon"><Switch /></el-icon>
              <el-avatar :src="getUserAvatar(exchange.partnerId)" :size="40" />
            </div>
            <div class="exchange-status" :class="exchange.status">
              {{ getStatusLabel(exchange.status) }}
            </div>
          </div>

          <div class="progress-bar">
            <div
              v-for="(s, idx) in progressStages"
              :key="s.value"
              class="progress-step"
              :class="{
                done: getStageIndex(exchange.status) > idx,
                current: exchange.status === s.value
              }"
            >
              <div class="step-dot">
                <el-icon v-if="getStageIndex(exchange.status) > idx"><Check /></el-icon>
                <span v-else>{{ idx + 1 }}</span>
              </div>
              <span class="step-label">{{ s.label }}</span>
            </div>
            <div class="progress-line">
              <div
                class="progress-fill"
                :style="{ width: getProgressPercent(exchange.status) }"
              ></div>
            </div>
          </div>

          <div class="exchange-skills">
            <div class="skill-col">
              <span class="label">你将教授:</span>
              <span v-for="skill in getMyTeachSkills(exchange)" :key="skill" class="skill-tag skill-teach">{{ skill }}</span>
            </div>
            <div class="skill-col">
              <span class="label">你将学习:</span>
              <span v-for="skill in getMyLearnSkills(exchange)" :key="skill" class="skill-tag skill-learn">{{ skill }}</span>
            </div>
          </div>

          <div class="exchange-footer">
            <span class="exchange-time">{{ formatTime(exchange.createdAt) }}</span>
            <div class="exchange-actions">
              <template v-if="exchange.status === 'pending_accept' && exchange.partnerId === myId">
                <el-button type="success" @click="acceptExchange(exchange)" :loading="actioningId === exchange.id">
                  <el-icon><Check /></el-icon>接受
                </el-button>
                <el-button @click="rejectExchange(exchange)" :loading="actioningId === exchange.id">
                  <el-icon><Close /></el-icon>拒绝
                </el-button>
              </template>
              <template v-else-if="exchange.status === 'pending_accept' && exchange.initiatorId === myId">
                <el-button type="info" disabled>等待对方接受</el-button>
              </template>
              <template v-else-if="exchange.status !== 'completed' && exchange.status !== 'pending_confirm'">
                <el-button type="primary" @click="goNextStage(exchange)" :loading="actioningId === exchange.id">
                  <el-icon><ArrowRight /></el-icon>{{ getNextButtonLabel(exchange.status) }}
                </el-button>
              </template>
              <template v-else-if="exchange.status === 'pending_confirm'">
                <el-button type="primary" @click="confirmExchange(exchange)" :disabled="exchange.confirmedBy?.includes(myId)" :loading="actioningId === exchange.id">
                  <el-icon><Check /></el-icon>
                  {{ exchange.confirmedBy?.includes(myId) ? '已确认' : '确认完成' }}
                  <span style="margin-left: 4px;">({{ exchange.confirmedBy?.length || 0 }}/2)</span>
                </el-button>
              </template>
              <template v-else-if="exchange.status === 'completed'">
                <el-button type="success" @click="showReviewDialog(exchange)" :disabled="hasReviewed(exchange)">
                  <el-icon><Star /></el-icon>
                  {{ hasReviewed(exchange) ? '已评价' : '去评价' }}
                </el-button>
              </template>
              <el-button @click="goToChat(exchange)">
                <el-icon><ChatDotRound /></el-icon>联系对方
              </el-button>
            </div>
          </div>
        </div>
        <el-empty v-if="filteredExchanges.length === 0" description="暂无交换记录" />
      </div>
    </div>

    <el-dialog v-model="showReview" title="评价这次交换" width="500px">
      <div v-if="currentExchange" class="review-form">
        <div class="review-user">
          <el-avatar :src="getUserAvatar(getOtherUserId(currentExchange))" :size="56" />
          <span class="username">{{ getUserName(getOtherUserId(currentExchange)) }}</span>
        </div>
        <el-form :model="reviewForm" label-position="top">
          <el-form-item label="评分">
            <el-rate v-model="reviewForm.rating" size="large" />
          </el-form-item>
          <el-form-item label="评价内容">
            <el-input v-model="reviewForm.comment" type="textarea" :rows="4" placeholder="分享一下这次交换的体验..." maxlength="500" show-word-limit />
          </el-form-item>
        </el-form>
      </div>
      <template #footer>
        <el-button @click="showReview = false">取消</el-button>
        <el-button type="primary" @click="submitReview" :loading="submitting">提交评价</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { exchangeAPI, reviewAPI, authAPI } from '../api'
import { useUserStore } from '../stores/user'
import { ElMessage } from 'element-plus'
import dayjs from 'dayjs'
import { Switch, Check, ChatDotRound, Star, Close, ArrowRight } from '@element-plus/icons-vue'

const router = useRouter()
const userStore = useUserStore()
const myId = userStore.user?.id

const exchanges = ref([])
const users = ref({})
const activeStage = ref('all')
const actioningId = ref(null)
const showReview = ref(false)
const currentExchange = ref(null)
const submitting = ref(false)
const reviewForm = ref({ rating: 5, comment: '' })

const stages = [
  { value: 'all', label: '全部' },
  { value: 'pending_accept', label: '待接受' },
  { value: 'scheduling', label: '约时间' },
  { value: 'learning', label: '学习中' },
  { value: 'pending_confirm', label: '待双方确认' },
  { value: 'completed', label: '已完成' }
]

const progressStages = [
  { value: 'pending_accept', label: '待接受' },
  { value: 'scheduling', label: '约时间' },
  { value: 'learning', label: '学习中' },
  { value: 'pending_confirm', label: '待确认' },
  { value: 'completed', label: '已完成' }
]

const filteredExchanges = computed(() => {
  if (activeStage.value === 'all') {
    return exchanges.value
  }
  return exchanges.value.filter(e => e.status === activeStage.value)
})

function getStageCount(stageValue) {
  if (stageValue === 'all') return exchanges.value.length
  return exchanges.value.filter(e => e.status === stageValue).length
}

function getStageIndex(status) {
  return progressStages.findIndex(s => s.value === status)
}

function getProgressPercent(status) {
  const idx = getStageIndex(status)
  if (idx === -1) return '0%'
  const percent = (idx / (progressStages.length - 1)) * 100
  return `${percent}%`
}

function getStatusLabel(status) {
  const stage = stages.find(s => s.value === status)
  return stage?.label || status
}

function getNextButtonLabel(status) {
  const nextMap = {
    'scheduling': '开始学习',
    'learning': '学习完成'
  }
  return nextMap[status] || '下一步'
}

onMounted(async () => {
  await loadExchanges()
})

async function loadExchanges() {
  const res = await exchangeAPI.getExchanges()
  exchanges.value = res.data.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))

  const userIds = new Set()
  exchanges.value.forEach(e => {
    userIds.add(e.initiatorId)
    userIds.add(e.partnerId)
  })

  for (const id of userIds) {
    try {
      const userRes = await authAPI.getUser(id)
      users.value[id] = userRes.data
    } catch (e) {}
  }
}

function getUserAvatar(id) {
  return users.value[id]?.avatar || ''
}

function getUserName(id) {
  return users.value[id]?.username || '未知用户'
}

function getOtherUserId(exchange) {
  return exchange.initiatorId === myId ? exchange.partnerId : exchange.initiatorId
}

function getMyTeachSkills(exchange) {
  if (exchange.initiatorId === myId) {
    return exchange.skills?.teach || []
  } else {
    return exchange.skills?.learn || []
  }
}

function getMyLearnSkills(exchange) {
  if (exchange.initiatorId === myId) {
    return exchange.skills?.learn || []
  } else {
    return exchange.skills?.teach || []
  }
}

function formatTime(time) {
  return dayjs(time).format('YYYY-MM-DD HH:mm')
}

async function acceptExchange(exchange) {
  try {
    actioningId.value = exchange.id
    await exchangeAPI.acceptExchange(exchange.id)
    ElMessage.success('已接受交换')
    await loadExchanges()
  } catch (e) {
    ElMessage.error(e.message || '操作失败')
  } finally {
    actioningId.value = null
  }
}

async function rejectExchange(exchange) {
  try {
    actioningId.value = exchange.id
    await exchangeAPI.rejectExchange(exchange.id)
    ElMessage.success('已拒绝交换')
    await loadExchanges()
  } catch (e) {
    ElMessage.error(e.message || '操作失败')
  } finally {
    actioningId.value = null
  }
}

async function goNextStage(exchange) {
  try {
    actioningId.value = exchange.id
    await exchangeAPI.nextStage(exchange.id)
    ElMessage.success('已进入下一阶段')
    await loadExchanges()
  } catch (e) {
    ElMessage.error(e.message || '操作失败')
  } finally {
    actioningId.value = null
  }
}

async function confirmExchange(exchange) {
  try {
    actioningId.value = exchange.id
    await exchangeAPI.confirmExchange(exchange.id)
    ElMessage.success('确认成功')
    await loadExchanges()
  } catch (e) {
    ElMessage.error(e.message || '确认失败')
  } finally {
    actioningId.value = null
  }
}

function goToChat(exchange) {
  const otherId = getOtherUserId(exchange)
  router.push(`/chat/${otherId}`)
}

function hasReviewed(exchange) {
  return exchange.reviewedBy?.includes(myId)
}

function showReviewDialog(exchange) {
  currentExchange.value = exchange
  reviewForm.value = { rating: 5, comment: '' }
  showReview.value = true
}

async function submitReview() {
  if (!currentExchange.value) return
  if (!reviewForm.value.rating) {
    ElMessage.warning('请选择评分')
    return
  }

  try {
    submitting.value = true
    await reviewAPI.createReview({
      exchangeId: currentExchange.value.id,
      targetUserId: getOtherUserId(currentExchange.value),
      rating: reviewForm.value.rating,
      comment: reviewForm.value.comment
    })

    if (!currentExchange.value.reviewedBy) {
      currentExchange.value.reviewedBy = []
    }
    currentExchange.value.reviewedBy.push(myId)

    ElMessage.success('评价成功')
    showReview.value = false
  } catch (e) {
    ElMessage.error(e.message || '评价失败')
  } finally {
    submitting.value = false
  }
}
</script>

<style scoped>
.exchanges {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.stage-filter {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
  flex-wrap: wrap;
  background: #f5f5f5;
  padding: 8px;
  border-radius: 12px;
}

.filter-tab {
  padding: 10px 20px;
  cursor: pointer;
  font-weight: 500;
  color: #666;
  border-radius: 8px;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  gap: 6px;
}

.filter-tab:hover {
  background: #e8e8e8;
}

.filter-tab.active {
  background: #667eea;
  color: white;
}

.tab-name {
  font-size: 14px;
}

.tab-count {
  font-size: 13px;
  opacity: 0.8;
}

.exchange-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.exchange-card {
  background: #fafafa;
  border-radius: 16px;
  padding: 24px;
  transition: all 0.3s;
  border: 2px solid transparent;
}

.exchange-card:hover {
  border-color: #667eea;
}

.exchange-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.exchange-users {
  display: flex;
  align-items: center;
  gap: 12px;
}

.exchange-icon {
  font-size: 24px;
  color: #667eea;
}

.exchange-status {
  padding: 6px 16px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 14px;
}

.exchange-status.pending_accept {
  background: #fff7e6;
  color: #fa8c16;
}

.exchange-status.scheduling {
  background: #e6f7ff;
  color: #1890ff;
}

.exchange-status.learning {
  background: #f9f0ff;
  color: #722ed1;
}

.exchange-status.pending_confirm {
  background: #fff0f6;
  color: #eb2f96;
}

.exchange-status.completed {
  background: #f6ffed;
  color: #52c41a;
}

.progress-bar {
  position: relative;
  display: flex;
  justify-content: space-between;
  margin-bottom: 24px;
  padding: 0 10px;
}

.progress-line {
  position: absolute;
  top: 14px;
  left: 30px;
  right: 30px;
  height: 3px;
  background: #e0e0e0;
  z-index: 0;
}

.progress-fill {
  height: 100%;
  background: #667eea;
  transition: width 0.3s ease;
  border-radius: 2px;
}

.progress-step {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: 1;
}

.step-dot {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #e0e0e0;
  color: #999;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 14px;
  margin-bottom: 6px;
  transition: all 0.3s;
}

.progress-step.done .step-dot {
  background: #667eea;
  color: white;
}

.progress-step.current .step-dot {
  background: #667eea;
  color: white;
  box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.3);
}

.step-label {
  font-size: 12px;
  color: #999;
  text-align: center;
  white-space: nowrap;
}

.progress-step.done .step-label,
.progress-step.current .step-label {
  color: #667eea;
  font-weight: 500;
}

.exchange-skills {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 20px;
  padding: 20px;
  background: white;
  border-radius: 12px;
}

.skill-col {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.skill-col .label {
  font-size: 13px;
  color: #666;
  font-weight: 500;
}

.skill-tag {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 13px;
  font-weight: 500;
}

.skill-tag.skill-teach {
  background: #e6f7ff;
  color: #1890ff;
}

.skill-tag.skill-learn {
  background: #f6ffed;
  color: #52c41a;
}

.exchange-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.exchange-time {
  color: #999;
  font-size: 13px;
}

.exchange-actions {
  display: flex;
  gap: 12px;
}

.review-form {
  text-align: center;
}

.review-user {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  margin-bottom: 24px;
}

.review-user .username {
  font-weight: 600;
  font-size: 18px;
  color: #333;
}
</style>

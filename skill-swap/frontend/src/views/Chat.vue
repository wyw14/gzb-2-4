<template>
  <div class="chat-page">
    <div class="chat-layout">
      <div class="sidebar">
        <div class="sidebar-header">
          <h3>消息列表</h3>
        </div>
        <div class="conversation-list">
          <div
            v-for="conv in conversations"
            :key="conv.userId"
            class="conversation-item"
            :class="{ active: currentUserId === conv.userId }"
            @click="selectConversation(conv.userId)"
          >
            <el-avatar :src="conv.avatar" :size="48" />
            <div class="conv-info">
              <div class="conv-header">
                <span class="conv-name">{{ conv.username }}</span>
                <span class="conv-time">{{ formatTime(conv.lastMessageTime) }}</span>
              </div>
              <div class="conv-message">
                <span class="last-msg">{{ conv.lastMessage }}</span>
                <el-badge v-if="conv.unreadCount > 0" :value="conv.unreadCount" class="unread-badge" />
              </div>
            </div>
          </div>
          <el-empty v-if="conversations.length === 0" description="暂无消息" />
        </div>
      </div>

      <div class="chat-main">
        <div v-if="currentUser" class="chat-header">
          <el-avatar :src="currentUser.avatar" :size="40" />
          <div class="header-user-info">
            <span class="chat-username">{{ currentUser.username }}</span>
            <div v-if="currentExchange" class="current-exchange-status">
              <span class="status-dot" :class="currentExchange.status"></span>
              <span class="status-text">{{ getStatusLabel(currentExchange.status) }}</span>
            </div>
          </div>
          <div class="header-actions">
            <el-button v-if="!currentExchange" type="primary" size="small" @click="showExchangeDialog = true">
              <el-icon><Handshake /></el-icon>发起交换
            </el-button>
          </div>
        </div>

        <div v-if="currentExchange && currentUserId" class="exchange-status-bar">
          <div class="status-bar-content">
            <div class="mini-progress">
              <div
                v-for="(s, idx) in progressStages"
                :key="s.value"
                class="mini-step"
                :class="{
                  done: getStageIndex(currentExchange.status) > idx,
                  current: currentExchange.status === s.value
                }"
              >
                <div class="mini-dot">
                  <el-icon v-if="getStageIndex(currentExchange.status) > idx" size="12"><Check /></el-icon>
                  <span v-else>{{ idx + 1 }}</span>
                </div>
              </div>
              <div class="mini-line">
                <div class="mini-fill" :style="{ width: getProgressPercent(currentExchange.status) }"></div>
              </div>
            </div>
            <div class="status-action">
              <span class="next-step-text">{{ getNextStepText() }}</span>
              <template v-if="currentExchange.status === 'pending_accept' && currentExchange.partnerId === myId">
                <el-button type="success" size="small" @click="acceptExchange" :loading="actionLoading">接受</el-button>
                <el-button size="small" @click="rejectExchange" :loading="actionLoading">拒绝</el-button>
              </template>
              <template v-else-if="currentExchange.status !== 'completed' && currentExchange.status !== 'pending_confirm'">
                <el-button type="primary" size="small" @click="goNextStage" :loading="actionLoading">
                  {{ getNextButtonLabel() }}
                </el-button>
              </template>
              <template v-else-if="currentExchange.status === 'pending_confirm'">
                <el-button
                  type="primary"
                  size="small"
                  @click="confirmExchange"
                  :disabled="currentExchange.confirmedBy?.includes(myId)"
                  :loading="actionLoading"
                >
                  {{ currentExchange.confirmedBy?.includes(myId) ? '已确认' : '确认完成' }}
                  ({{ currentExchange.confirmedBy?.length || 0 }}/2)
                </el-button>
              </template>
            </div>
          </div>
        </div>

        <div v-if="currentUserId" class="messages-container" ref="messagesContainer">
          <div v-for="msg in messages" :key="msg.id" class="message-row" :class="msg.senderId === myId ? 'sent' : 'received'">
            <el-avatar v-if="msg.senderId !== myId" :src="currentUser?.avatar" :size="32" />
            <div class="chat-bubble" :class="msg.senderId === myId ? 'sent' : 'received'">
              {{ msg.content }}
            </div>
          </div>
          <el-empty v-if="messages.length === 0" description="开始你们的对话吧" />
        </div>

        <div v-else class="chat-empty">
          <el-icon size="64"><ChatDotRound /></el-icon>
          <p>选择一个会话开始聊天</p>
        </div>

        <div v-if="currentUserId" class="chat-input-area">
          <el-input
            v-model="messageInput"
            placeholder="输入消息..."
            size="large"
            @keyup.enter="sendMessage"
          >
            <template #append>
              <el-button type="primary" @click="sendMessage" :loading="sending">
                <el-icon><Promotion /></el-icon>发送
              </el-button>
            </template>
          </el-input>
        </div>
      </div>
    </div>

    <el-dialog v-model="showExchangeDialog" title="发起技能交换" width="500px">
      <el-form :model="exchangeForm" label-position="top">
        <el-form-item label="你想教授的技能">
          <el-select v-model="exchangeForm.teachSkill" placeholder="选择你可以教的技能" style="width: 100%">
            <el-option v-for="s in myTeachSkills" :key="s.id" :label="s.name" :value="s.name" />
          </el-select>
        </el-form-item>
        <el-form-item label="你想学习的技能">
          <el-select v-model="exchangeForm.learnSkill" placeholder="选择你想要学习的技能" style="width: 100%">
            <el-option v-for="s in otherTeachSkills" :key="s.id" :label="s.name" :value="s.name" />
          </el-select>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="showExchangeDialog = false">取消</el-button>
        <el-button type="primary" @click="createExchange">确认发起</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, nextTick } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { messageAPI, skillAPI, exchangeAPI, authAPI } from '../api'
import { useUserStore } from '../stores/user'
import { ElMessage } from 'element-plus'
import dayjs from 'dayjs'
import { ChatDotRound, Promotion, Handshake, Check } from '@element-plus/icons-vue'

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()
const myId = userStore.user?.id

const conversations = ref([])
const messages = ref([])
const currentUserId = ref(null)
const currentUser = ref(null)
const messageInput = ref('')
const sending = ref(false)
const messagesContainer = ref(null)
const showExchangeDialog = ref(false)
const myTeachSkills = ref([])
const otherTeachSkills = ref([])
const exchangeForm = ref({
  teachSkill: '',
  learnSkill: ''
})
const currentExchange = ref(null)
const actionLoading = ref(false)

const progressStages = [
  { value: 'pending_accept', label: '待接受' },
  { value: 'scheduling', label: '约时间' },
  { value: 'learning', label: '学习中' },
  { value: 'pending_confirm', label: '待确认' },
  { value: 'completed', label: '已完成' }
]

const statusLabels = {
  pending_accept: '待接受',
  scheduling: '约时间',
  learning: '学习中',
  pending_confirm: '待双方确认',
  completed: '已完成'
}

function getStatusLabel(status) {
  return statusLabels[status] || status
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

function getNextButtonLabel() {
  if (!currentExchange.value) return '下一步'
  const nextMap = {
    'scheduling': '开始学习',
    'learning': '学习完成'
  }
  return nextMap[currentExchange.value.status] || '下一步'
}

function getNextStepText() {
  if (!currentExchange.value) return ''
  const stepTextMap = {
    'pending_accept': currentExchange.value.partnerId === myId ? '对方发起了交换邀请' : '等待对方接受交换',
    'scheduling': '和对方约定学习时间吧',
    'learning': '正在学习中，加油！',
    'pending_confirm': '双方确认完成后交换结束',
    'completed': '交换已完成，去评价吧'
  }
  return stepTextMap[currentExchange.value.status] || ''
}

onMounted(async () => {
  await loadConversations()
  if (route.params.userId) {
    await selectConversation(route.params.userId)
  }
})

watch(() => route.params.userId, async (newId) => {
  if (newId) {
    await selectConversation(newId)
  }
})

async function loadConversations() {
  try {
    const res = await messageAPI.getConversations()
    conversations.value = res.data
  } catch (e) {}
}

async function selectConversation(userId) {
  currentUserId.value = userId
  currentExchange.value = null
  await loadMessages(userId)
  await loadConversations()

  const userRes = await authAPI.getUser(userId)
  currentUser.value = userRes.data

  const [mySkills, otherSkills] = await Promise.all([
    skillAPI.getSkills({ userId: myId, type: 'teach' }),
    skillAPI.getSkills({ userId, type: 'teach' })
  ])
  myTeachSkills.value = mySkills.data
  otherTeachSkills.value = otherSkills.data

  await loadCurrentExchange(userId)
}

async function loadCurrentExchange(partnerId) {
  try {
    const res = await exchangeAPI.getCurrentExchange(partnerId)
    currentExchange.value = res.data
  } catch (e) {
    currentExchange.value = null
  }
}

async function loadMessages(userId) {
  try {
    const res = await messageAPI.getMessages(userId)
    messages.value = res.data
    await nextTick()
    scrollToBottom()
  } catch (e) {}
}

async function sendMessage() {
  if (!messageInput.value.trim()) return
  try {
    sending.value = true
    await messageAPI.sendMessage({
      receiverId: currentUserId.value,
      content: messageInput.value.trim()
    })
    messageInput.value = ''
    await loadMessages(currentUserId.value)
    await loadConversations()
  } catch (e) {
    ElMessage.error('发送失败')
  } finally {
    sending.value = false
  }
}

function scrollToBottom() {
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
  }
}

function formatTime(time) {
  const now = dayjs()
  const msgTime = dayjs(time)
  if (now.diff(msgTime, 'day') === 0) {
    return msgTime.format('HH:mm')
  } else if (now.diff(msgTime, 'day') === 1) {
    return '昨天'
  } else {
    return msgTime.format('MM-DD')
  }
}

async function createExchange() {
  try {
    await exchangeAPI.createExchange({
      partnerId: currentUserId.value,
      skills: {
        teach: [exchangeForm.value.teachSkill],
        learn: [exchangeForm.value.learnSkill]
      }
    })
    ElMessage.success('交换请求已发送')
    showExchangeDialog.value = false
    exchangeForm.value = { teachSkill: '', learnSkill: '' }
    await loadCurrentExchange(currentUserId.value)
  } catch (e) {
    ElMessage.error(e.message || '发起失败')
  }
}

async function acceptExchange() {
  if (!currentExchange.value) return
  try {
    actionLoading.value = true
    await exchangeAPI.acceptExchange(currentExchange.value.id)
    ElMessage.success('已接受交换')
    await loadCurrentExchange(currentUserId.value)
  } catch (e) {
    ElMessage.error(e.message || '操作失败')
  } finally {
    actionLoading.value = false
  }
}

async function rejectExchange() {
  if (!currentExchange.value) return
  try {
    actionLoading.value = true
    await exchangeAPI.rejectExchange(currentExchange.value.id)
    ElMessage.success('已拒绝交换')
    currentExchange.value = null
  } catch (e) {
    ElMessage.error(e.message || '操作失败')
  } finally {
    actionLoading.value = false
  }
}

async function goNextStage() {
  if (!currentExchange.value) return
  try {
    actionLoading.value = true
    await exchangeAPI.nextStage(currentExchange.value.id)
    ElMessage.success('已进入下一阶段')
    await loadCurrentExchange(currentUserId.value)
  } catch (e) {
    ElMessage.error(e.message || '操作失败')
  } finally {
    actionLoading.value = false
  }
}

async function confirmExchange() {
  if (!currentExchange.value) return
  try {
    actionLoading.value = true
    await exchangeAPI.confirmExchange(currentExchange.value.id)
    ElMessage.success('确认成功')
    await loadCurrentExchange(currentUserId.value)
  } catch (e) {
    ElMessage.error(e.message || '确认失败')
  } finally {
    actionLoading.value = false
  }
}
</script>

<style scoped>
.chat-page {
  height: calc(100vh - 120px);
}

.chat-layout {
  display: flex;
  height: 100%;
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.sidebar {
  width: 320px;
  border-right: 1px solid #eee;
  display: flex;
  flex-direction: column;
}

.sidebar-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
}

.sidebar-header h3 {
  margin: 0;
  font-size: 18px;
  color: #333;
}

.conversation-list {
  flex: 1;
  overflow-y: auto;
}

.conversation-item {
  display: flex;
  gap: 12px;
  padding: 16px 20px;
  cursor: pointer;
  transition: all 0.2s;
  border-bottom: 1px solid #f5f5f5;
}

.conversation-item:hover {
  background: #f5f7ff;
}

.conversation-item.active {
  background: #eef1ff;
}

.conv-info {
  flex: 1;
  min-width: 0;
}

.conv-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}

.conv-name {
  font-weight: 600;
  color: #333;
}

.conv-time {
  font-size: 12px;
  color: #999;
}

.conv-message {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.last-msg {
  color: #666;
  font-size: 13px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 180px;
}

.unread-badge {
  margin-left: 8px;
}

.chat-main {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.chat-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px 24px;
  border-bottom: 1px solid #eee;
}

.header-user-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.chat-username {
  font-weight: 600;
  font-size: 16px;
  color: #333;
}

.current-exchange-status {
  display: flex;
  align-items: center;
  gap: 6px;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #999;
}

.status-dot.pending_accept {
  background: #fa8c16;
}

.status-dot.scheduling {
  background: #1890ff;
}

.status-dot.learning {
  background: #722ed1;
}

.status-dot.pending_confirm {
  background: #eb2f96;
}

.status-dot.completed {
  background: #52c41a;
}

.status-text {
  font-size: 12px;
  color: #666;
}

.header-actions {
  display: flex;
  gap: 8px;
}

.exchange-status-bar {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 12px 24px;
  color: white;
}

.status-bar-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}

.mini-progress {
  position: relative;
  display: flex;
  justify-content: space-between;
  flex: 1;
  max-width: 400px;
  padding: 0 8px;
}

.mini-line {
  position: absolute;
  top: 7px;
  left: 20px;
  right: 20px;
  height: 2px;
  background: rgba(255, 255, 255, 0.3);
  z-index: 0;
}

.mini-fill {
  height: 100%;
  background: white;
  transition: width 0.3s ease;
  border-radius: 1px;
}

.mini-step {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.mini-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  color: rgba(255, 255, 255, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 10px;
  transition: all 0.3s;
}

.mini-step.done .mini-dot,
.mini-step.current .mini-dot {
  background: white;
  color: #667eea;
}

.status-action {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}

.next-step-text {
  font-size: 13px;
  opacity: 0.9;
}

.messages-container {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
  background: #fafafa;
}

.message-row {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}

.message-row.sent {
  flex-direction: row-reverse;
}

.chat-empty {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #999;
  gap: 16px;
}

.chat-input-area {
  padding: 16px 24px;
  border-top: 1px solid #eee;
}
</style>

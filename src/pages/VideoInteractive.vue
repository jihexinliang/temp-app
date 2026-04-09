<template>
  <div class="classroom-container">
    <!-- 顶部导航栏 -->
    <header class="top-header">
      <div class="header-left">
        <div class="logo">
          <div class="logo-icon">
            <svg width="28" height="28" viewBox="0 0 28 28" fill="none">
              <defs>
                <linearGradient id="logoGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" style="stop-color:#6366f1"/>
                  <stop offset="100%" style="stop-color:#8b5cf6"/>
                </linearGradient>
              </defs>
              <path d="M14 2L4 7v14l10 5 10-5V7L14 2z" fill="url(#logoGradient)"/>
              <path d="M14 8v12M9 11v6M19 11v6" stroke="#fff" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </div>
          <span class="logo-text">华医科技</span>
        </div>
      </div>
      <div class="header-center">
        <div class="course-info-header">
          <span class="course-title">{{ currentCourse.title }}</span>
        </div>
      </div>
      <div class="header-right">
        <!-- <el-button text class="header-btn">
          <el-icon><Bell /></el-icon>
        </el-button>
        <el-button text class="header-btn">
          <el-icon><Setting /></el-icon>
        </el-button> -->
        <div class="user-info">
          <el-avatar :size="32" src="https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png" />
          <span class="user-name">学员</span>
        </div>
      </div>
    </header>

    <!-- 主内容区域：左右结构 -->
    <div class="main-wrapper">
      <!-- 左侧：视频 + 信息 -->
      <div class="left-panel">
        <!-- 视频播放区 -->
        <div class="video-panel">
          <div class="video-wrapper">
            <video 
              ref="videoRef"
              class="video-player" 
              @play="onPlay"
              @pause="onPause"
              @timeupdate="onTimeUpdate"
              @loadedmetadata="onLoadedMetadata"
              poster="https://images.unsplash.com/photo-1576091160399-112ba8d25d1f?w=800&q=80"
            >
              <source src="../assets/1112.mp4" type="video/mp4" />
              您的浏览器不支持 video 标签。
            </video>
          </div>
          
          <!-- 视频控制区域 -->
          <div class="video-control-area">
            <!-- 控制栏 -->
            <div class="video-controls">
              <!-- 音量 -->
              <div class="control-item" @click="toggleMute">
                <svg class="control-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path v-if="!isMuted" d="M11 5L6 9H2v6h4l5 4V5zM19.07 4.93a10 10 0 0 1 0 14.14M15.54 8.46a5 5 0 0 1 0 7.07" stroke-linecap="round" stroke-linejoin="round"/>
                  <path v-else d="M11 5L6 9H2v6h4l5 4V5zM23 9l-6 6M17 9l6 6" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </div>
              
              <!-- 倍速 -->
              <div class="control-item speed-item" @click="cycleSpeed">
                <span class="speed-label">{{ playbackSpeed }}x</span>
              </div>
              
              <!-- 分隔线 -->
              <div class="control-divider"></div>
              
              <!-- 上一节 -->
              <div class="control-item" @click="prevSection">
                <svg class="control-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M15 18l-6-6 6-6" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </div>
              
              <!-- 结束讨论按钮（讨论模式时显示） -->
              <div class="end-discussion-btn" v-if="isInDiscussion" @click="endDiscussion">
                <span class="discussion-dot"></span>
                <span>结束讨论</span>
              </div>
              
              <!-- 播放/暂停（非讨论模式时显示） -->
              <div class="control-item play-item" v-else @click="togglePlay">
                <svg class="control-svg" viewBox="0 0 24 24" fill="currentColor">
                  <path v-if="!isPlaying" d="M8 5v14l11-7z"/>
                  <path v-else d="M6 4h4v16H6zM14 4h4v16h-4z"/>
                </svg>
              </div>
              
              <!-- 下一节 -->
              <div class="control-item" @click="nextSection">
                <svg class="control-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M9 18l6-6-6-6" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </div>
              
              <!-- 分隔线 -->
              <div class="control-divider"></div>
              
              <!-- 循环播放 -->
              <div class="control-item" :class="{ active: isLoop }" @click="toggleLoop">
                <svg class="control-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M17 1l4 4-4 4" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M3 11V9a4 4 0 0 1 4-4h14" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M7 23l-4-4 4-4" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M21 13v2a4 4 0 0 1-4 4H3" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </div>
              
              <!-- 画笔/标注 -->
              <div class="control-item" :class="{ active: isDrawing }" @click="toggleDrawing">
                <svg class="control-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M12 19l7-7 3 3-7 7-3-3z" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M18 13l-1.5-7.5L2 2l3.5 14.5L13 18l5-5z" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M2 2l7.586 7.586" stroke-linecap="round" stroke-linejoin="round"/>
                  <circle cx="11" cy="11" r="2"/>
                </svg>
              </div>
            </div>
          </div>
        </div>

        <!-- 互动区域：老师-对话-学员 布局 -->
        <div class="interaction-area">
          <!-- 左侧：讲师头像 -->
          <div class="teacher-section" :class="{ 'is-speaking': isTeacherSpeaking }">
            <div class="avatar-with-tooltip">
              <div class="avatar-ring" :class="{ active: isTeacherSpeaking }">
                <el-avatar :size="64" src="https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png" />
              </div>
              <!-- 老师简介悬浮卡片 - 上方显示 -->
              <div class="profile-tooltip top-tooltip">
                <div class="tooltip-header">
                  <el-avatar :size="48" src="https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png" />
                  <div class="tooltip-info">
                    <span class="tooltip-name">{{ teacher.name }}</span>
                    <span class="tooltip-badge teacher">教师</span>
                  </div>
                </div>
                <p class="tooltip-desc">{{ teacher.description }}</p>
              </div>
            </div>
            <span class="role-label">{{ teacher.name }}</span>
          </div>

          <!-- 中间：对话气泡区域 -->
          <div class="conversation-section">
            <div class="conversation-bubble">
              <!-- 老师讲话气泡 -->
              <div class="bubble-header">
                <el-avatar :size="28" src="https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png" />
                <span class="bubble-name">{{ teacher.name }}</span>
                <span class="speaking-indicator" v-if="isTeacherSpeaking && isPlaying">
                  <i></i><i></i><i></i>
                </span>
              </div>
              <div class="bubble-content" ref="subtitleRef">
                <span class="bubble-text">{{ currentSubtitleText || '等待老师开始讲解...' }}</span>
                <span class="typing-cursor" v-if="isPlaying && isTeacherSpeaking">▋</span>
              </div>
            </div>
          </div>

          <!-- 右侧：学员输入区域 + 在线成员 -->
          <div class="student-section">
            <!-- 在线成员（头像上方） -->
            <div class="online-members-top">
              <div 
                v-for="(member, idx) in onlineMembers" 
                :key="idx"
                class="member-avatar-wrapper"
                :class="{ 
                  'is-discussing': isDiscussingMember(member.name),
                  'is-question-target': isDiscussingMember(member.name) && currentDiscussion?.type === 'question'
                }"
              >
                <el-avatar 
                  :size="36" 
                  :src="member.avatar"
                  class="member-avatar-top"
                  :class="{ 
                    'highlight-ring': isDiscussingMember(member.name) && currentDiscussion?.type === 'discussion',
                    'highlight-ring-question': isDiscussingMember(member.name) && currentDiscussion?.type === 'question'
                  }"
                />
                <!-- 成员简介悬浮卡片 -->
                <div class="profile-tooltip top-tooltip" v-if="!isDiscussingMember(member.name)">
                  <div class="tooltip-header">
                    <el-avatar :size="48" :src="member.avatar" />
                    <div class="tooltip-info">
                      <span class="tooltip-name">{{ member.name }}</span>
                      <span class="tooltip-badge" :class="member.isAssistant ? 'assistant' : 'student'">
                        {{ member.isAssistant ? '助教' : '学员' }}
                      </span>
                    </div>
                  </div>
                  <p class="tooltip-desc">{{ member.description }}</p>
                </div>
                
                <!-- 讨论邀请弹窗（显示在对应头像旁边） -->
                <transition name="discussion-popup">
                  <div 
                    class="member-discussion-popup" 
                    :class="{ 'question-popup': currentDiscussion?.type === 'question' }"
                    v-if="isDiscussingMember(member.name)"
                    :style="{ '--countdown-progress': countdownProgress + '%' }"
                  >
                    <div class="popup-arrow"></div>
                    <button class="popup-close" @click="dismissDiscussion">×</button>
                    <div class="popup-header">
                      <!-- 显示发起人信息（讨论显示发起学员，提问显示老师） -->
                      <el-avatar :size="32" :src="getPopupInitiator()?.avatar" />
                      <span class="popup-initiator">{{ getPopupInitiator()?.name }}</span>
                      <span class="popup-tag" :class="{ 'question-tag': currentDiscussion?.type === 'question' }">
                        {{ currentDiscussion?.type === 'question' ? '提问' : '讨论' }}
                      </span>
                    </div>
                    <div class="popup-topic">{{ currentDiscussion?.topic }}</div>
                    <div class="popup-actions">
                      <button class="join-discussion-btn" @click="joinDiscussion">
                        <svg v-if="isQuestionToMe()" viewBox="0 0 24 24" fill="currentColor" width="16" height="16">
                          <path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm0 14H6l-2 2V4h16v12z"/>
                        </svg>
                        <svg v-else viewBox="0 0 24 24" fill="currentColor" width="16" height="16">
                          <path d="M8 5v14l11-7z"/>
                        </svg>
                        {{ isQuestionToMe() ? '回答问题' : '加入讨论' }}
                      </button>
                      <button class="skip-discussion-btn" @click="skipDiscussion">
                        <svg viewBox="0 0 24 24" fill="currentColor" width="16" height="16">
                          <rect x="6" y="4" width="4" height="16"/>
                          <rect x="14" y="4" width="4" height="16"/>
                        </svg>
                      </button>
                    </div>
                    <div class="popup-participants">
                      <el-avatar 
                        v-for="(p, pIdx) in currentDiscussion?.participants?.slice(0, 4)" 
                        :key="pIdx" 
                        :size="24" 
                        :src="p.avatar"
                        class="participant-avatar"
                      />
                    </div>
                  </div>
                </transition>
              </div>
            </div>

            <!-- 下方区域：输入框 + 按钮 + 头像 -->
            <div class="student-bottom-area">
              <!-- 输入框区域（点击对话按钮后显示） -->
              <div class="input-area" v-show="showInputBox">
                <input 
                  v-model="interruptInput" 
                  placeholder="输入你的消息...."
                  @keyup.enter="sendInterrupt"
                  @focus="onInputFocus"
                  class="interrupt-input"
                  :disabled="isTeacherTyping"
                  ref="interruptInputRef"
                />
                <button class="send-interrupt-btn" @click="sendInterrupt" :disabled="!interruptInput.trim() || isTeacherTyping">
                  <svg viewBox="0 0 24 24" fill="currentColor" width="20" height="20">
                    <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
                  </svg>
                </button>
              </div>
              
              <!-- 功能按钮 -->
              <div class="action-buttons">
                <button 
                  class="action-btn" 
                  :class="{ active: showInputBox }"
                  title="发起对话" 
                  @click="toggleInputBox"
                >
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="18" height="18">
                    <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
                  </svg>
                </button>
              </div>

              <!-- 学员头像 -->
              <div class="student-avatar-section" :class="{ 'is-speaking': isStudentSpeaking }">
                <div class="avatar-with-tooltip">
                  <div class="avatar-ring student-ring" :class="{ active: isStudentSpeaking }">
                    <el-avatar :size="56" src="https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png" />
                  </div>
                  <!-- 学员简介悬浮卡片 - 上方显示 -->
                  <div class="profile-tooltip top-tooltip">
                    <div class="tooltip-header">
                      <el-avatar :size="48" src="https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png" />
                      <div class="tooltip-info">
                        <span class="tooltip-name">{{ currentStudent.name }}</span>
                        <span class="tooltip-badge student">学员</span>
                      </div>
                    </div>
                    <p class="tooltip-desc">{{ currentStudent.description }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 右侧面板切换按钮 -->
      <div class="panel-toggle-btn" :class="{ 'panel-hidden': !showRightPanel }" @click="toggleRightPanel">
        <svg v-if="!showRightPanel" class="toggle-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        <svg v-else class="toggle-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M13 17l5-5-5-5M6 17l5-5-5-5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>

      <!-- 右侧：笔记+互动选项卡 -->
      <transition name="slide-drawer">
        <div class="right-panel" v-show="showRightPanel">
        <div class="tab-panel">
          <!-- 选项卡头部 -->
          <div class="tab-header">
            <div 
              class="tab-item" 
              :class="{ active: activeTab === 'chat' }"
              @click="activeTab = 'chat'"
            >
              <el-icon><ChatRound /></el-icon>
              <span>课堂互动</span>
              <span v-if="unreadMessages > 0" class="unread-badge">{{ unreadMessages }}</span>
            </div>
            <div 
              class="tab-item" 
              :class="{ active: activeTab === 'notes' }"
              @click="activeTab = 'notes'"
            >
              <el-icon><Notebook /></el-icon>
              <span>课程笔记</span>
            </div>
          </div>

          <!-- 笔记内容 -->
          <div class="tab-content notes-content" v-show="activeTab === 'notes'">
            <div class="notes-scroll" ref="notesScrollRef">
              <div v-for="(note, idx) in notes" :key="idx" class="note-item">
                <div class="note-header">
                  <div class="note-time-tag">
                    <el-icon><Clock /></el-icon>
                    <span>{{ note.timestamp }}</span>
                  </div>
                  <span class="note-date">{{ note.date }}</span>
                </div>
                <h3 class="note-title">{{ note.title }}</h3>
                <div class="note-body" v-html="note.content"></div>
                <div class="note-tags" v-if="note.tags && note.tags.length">
                  <span v-for="tag in note.tags" :key="tag" class="note-tag">{{ tag }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- 互动内容 - Q&A 可折叠对话 -->
          <div class="tab-content chat-content" v-show="activeTab === 'chat'">
            <div class="chat-messages" ref="chatScrollRef">
              <!-- Q&A 对话列表 -->
              <div 
                v-for="(qa, idx) in qaList" 
                :key="idx" 
                class="qa-item"
                :class="{ 'is-expanded': qa.isExpanded, 'is-active': qa.isActive }"
              >
                <!-- Q&A 头部（可点击折叠） -->
                <div class="qa-header" @click="toggleQA(idx)">
                  <div class="qa-header-left">
                    <span class="qa-dot" :class="{ active: qa.isActive }"></span>
                    <span class="qa-badge">Q&A</span>
                    <span class="qa-title">{{ qa.title || 'Q&A' }}</span>
                  </div>
                  <div class="qa-header-right">
                    <span class="qa-count">
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" width="14" height="14">
                        <path d="M9 12l2 2 4-4" stroke-linecap="round" stroke-linejoin="round"/>
                        <circle cx="12" cy="12" r="10"/>
                      </svg>
                      {{ qa.messages.length }}
                    </span>
                    <svg 
                      class="qa-arrow" 
                      :class="{ rotated: qa.isExpanded }"
                      viewBox="0 0 24 24" 
                      fill="none" 
                      stroke="currentColor" 
                      stroke-width="2" 
                      width="16" 
                      height="16"
                    >
                      <path d="M6 9l6 6 6-6" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                  </div>
                </div>
                
                <!-- Q&A 展开内容 -->
                <transition name="qa-expand">
                  <div class="qa-body" v-show="qa.isExpanded">
                    <!-- 对话消息列表 -->
                    <div 
                      v-for="(msg, msgIdx) in qa.messages" 
                      :key="msgIdx" 
                      class="qa-message"
                      :class="{ 
                        'is-teacher': msg.isTeacher, 
                        'is-student': !msg.isTeacher && !msg.isAssistant,
                        'is-assistant': msg.isAssistant,
                        'is-self': msg.isSelf
                      }"
                    >
                      <el-avatar :size="32" :src="msg.avatar" />
                      <div class="qa-message-content">
                        <div class="qa-message-header">
                          <span class="qa-message-user">{{ msg.user }}</span>
                          <span v-if="msg.isTeacher" class="qa-role-tag teacher">讲师</span>
                          <span v-if="msg.isAssistant" class="qa-role-tag assistant">助教</span>
                          <span v-if="msg.isSelf" class="qa-role-tag self">我</span>
                        </div>
                        <div class="qa-message-text">
                          <!-- 老师消息中的高亮标签 -->
                          <template v-if="msg.highlights && msg.highlights.length">
                            <span 
                              v-for="(hl, hlIdx) in msg.highlights" 
                              :key="hlIdx"
                              class="highlight-tag"
                              :class="hl.type"
                            >
                              <svg v-if="hl.type === 'spotlight'" viewBox="0 0 24 24" fill="currentColor" width="12" height="12">
                                <rect x="3" y="3" width="7" height="7" rx="1"/>
                                <rect x="14" y="3" width="7" height="7" rx="1"/>
                                <rect x="3" y="14" width="7" height="7" rx="1"/>
                                <rect x="14" y="14" width="7" height="7" rx="1"/>
                              </svg>
                              <svg v-else-if="hl.type === 'laser'" viewBox="0 0 24 24" fill="currentColor" width="12" height="12">
                                <path d="M12 2L9 9H2l6 4.5L5.5 22 12 17l6.5 5L16 13.5 22 9h-7L12 2z"/>
                              </svg>
                              <svg v-else-if="hl.type === 'shape'" viewBox="0 0 24 24" fill="currentColor" width="12" height="12">
                                <circle cx="12" cy="12" r="8"/>
                              </svg>
                              <svg v-else-if="hl.type === 'open'" viewBox="0 0 24 24" fill="currentColor" width="12" height="12">
                                <rect x="3" y="5" width="18" height="14" rx="2"/>
                                <path d="M8 10h8M8 14h5" stroke="#fff" stroke-width="1.5"/>
                              </svg>
                              <svg v-else-if="hl.type === 'line'" viewBox="0 0 24 24" fill="currentColor" width="12" height="12">
                                <path d="M4 12h16" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
                              </svg>
                              {{ hl.text }}
                            </span>
                          </template>
                          {{ msg.text }}
                          <span class="typing-dot" v-if="msg.isTyping">●</span>
                        </div>
                      </div>
                    </div>
                    
                    <!-- 已结束标记 -->
                    <div class="qa-ended" v-if="!qa.isActive">
                      <span class="ended-icon">◎</span>
                      <span>已结束</span>
                    </div>
                  </div>
                </transition>
              </div>
            </div>
          </div>
        </div>
      </div>
      </transition>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, nextTick, watch, onMounted, onUnmounted } from 'vue'
import { 
  VideoPlay, VideoPause, FullScreen, Setting, Bell, User, UserFilled,
  ChatRound, ChatDotRound, Promotion, Edit, Service, Notebook, Clock, Microphone
} from '@element-plus/icons-vue'

// 课程信息
const currentCourse = ref({
  title: '骨科急救课程 - 脱臼的识别与处理'
})

// 视频控制
const videoRef = ref(null)
const isPlaying = ref(false)
const currentTime = ref(0)
const duration = ref(0)
const playbackSpeed = ref(1)
const isMuted = ref(false)
const isLoop = ref(false)
const isDrawing = ref(false)

const progressPercent = computed(() => {
  if (!duration.value) return 0
  return (currentTime.value / duration.value) * 100
})

// 讲师信息
const teacher = ref({
  name: '林正医生',
  title: '骨科主任医师 | 20年临床经验',
  avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png',
  description: '资深骨科主治医师，拥有丰富的临床急诊经验，授课风格严谨且注重实操细节。他擅长将复杂的解剖学知识转化为通俗易懂的语言，确保每位学生都能掌握正确的诊断逻辑。',
  isSpeaking: true
})

// 当前学员信息
const currentStudent = ref({
  name: '张同学',
  avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png',
  description: '医学院大三学生，对骨科急救有浓厚兴趣，学习认真，积极参与课堂互动。'
})

// 字幕数据（模拟实时转写 - 约50秒视频）
const subtitleData = [
  { time: 0, text: '大家好，今天我们来学习如何诊断并治疗脱臼。脱臼，简单来说就是关节的骨头脱离了正常的位置。想象一下，关节就像一个精密的机械装置，当外力作用时，这个装置可能会"错位"。' },
  { time: 34, text: '脱臼主要分为两种类型：第一种是创伤性脱臼，通常由跌倒、撞击等外力引起，这是最常见的情况；第二种是病理性脱臼，由于关节疾病或先天发育异常导致，比如类风湿关节炎或先天性关节松弛。' },
  { time: 58, text: '那么如何识别脱臼呢？主要症状包括：第一，关节剧烈疼痛，患者常因疼痛而无法活动；第二，关节明显畸形，外观看起来"不正常"；第三，肿胀和淤血，这是软组织损伤的表现。' },
  { time: 90, text: '在等待专业救援时，我们可以采取以下现场急救措施：首先，让患者保持冷静，避免移动受伤部位；其次，用夹板或绷带固定关节，防止进一步损伤；切记，不要尝试自行复位。' },
  { time: 114, text: '到达医院后，医生会进行专业诊疗。首先是手法复位，这是最常见的方法，医生通过专业技巧将关节恢复到正常位置；如果手法复位失败或伴有骨折，可能需要手术干预。' },
  { time: 155, text: '复位成功后，康复同样重要。前三周是关键期，需要用石膏或支具固定关节；之后逐步进行康复训练，恢复关节活动度和肌肉力量；定期复查，确保关节稳定。' },
  { time: 200, text: '总结一下，脱臼是一种常见的关节损伤，及时正确的处理至关重要。记住：现场固定、及时就医、专业复位、科学康复。希望这些知识能帮助大家在关键时刻保护自己和他人。' }
]



const displayedSubtitles = ref([])
const currentSubtitleText = ref('')
const subtitleRef = ref(null)
let typingTimer = null
let currentTypingIndex = 0
let currentSubtitleIndex = -1
let targetFullText = '' // 目标完整文本

// 打字机效果 - 只对新增内容做动画，保留历史
function typeText(newText) {
  // 清除之前的定时器
  if (typingTimer) {
    clearInterval(typingTimer)
    typingTimer = null
  }
  
  // 设置目标文本
  targetFullText = newText
  
  // 从当前已显示的长度开始
  currentTypingIndex = currentSubtitleText.value.length
  
  // 如果当前文本已经等于或超过目标，不需要动画
  if (currentTypingIndex >= targetFullText.length) {
    return
  }
  
  // 计算需要打的字数
  const charsToType = targetFullText.length - currentTypingIndex
  // 根据字数动态计算速度，确保在约2.5秒内完成（留0.5秒缓冲）
  const typingSpeed = Math.max(80, Math.min(150, Math.floor(2500 / charsToType)))
  
  typingTimer = setInterval(() => {
    if (currentTypingIndex < targetFullText.length) {
      // 逐字追加新内容
      currentSubtitleText.value = targetFullText.substring(0, currentTypingIndex + 1)
      currentTypingIndex++
      // 滚动到底部
      nextTick(() => {
        if (subtitleRef.value) {
          subtitleRef.value.scrollTop = subtitleRef.value.scrollHeight
        }
      })
    } else {
      clearInterval(typingTimer)
      typingTimer = null
    }
  }, typingSpeed) // 动态打字速度：80-150ms/字
}

// 根据视频时间更新字幕
function updateSubtitles() {
  const currentSec = Math.floor(currentTime.value)
  
  // 找到当前应该显示的字幕
  let targetIndex = -1
  for (let i = subtitleData.length - 1; i >= 0; i--) {
    if (subtitleData[i].time <= currentSec) {
      targetIndex = i
      break
    }
  }
  
  // 如果字幕变化了，启动打字机效果
  if (targetIndex !== currentSubtitleIndex && targetIndex >= 0) {
    currentSubtitleIndex = targetIndex
    const allText = subtitleData
      .slice(0, targetIndex + 1)
      .map(s => s.text)
      .join('')
    
    // 如果是后退或跳转到很前面，直接显示目标文本
    if (allText.length < currentSubtitleText.value.length) {
      currentSubtitleText.value = allText
      targetFullText = allText
      currentTypingIndex = allText.length
    } 
    // 如果是跳转到很后面（跳过超过50字符），直接显示
    else if (allText.length - currentSubtitleText.value.length > 100) {
      currentSubtitleText.value = allText
      targetFullText = allText
      currentTypingIndex = allText.length
    } 
    // 正常播放，打字机效果显示新增部分
    else {
      typeText(allText)
    }
  }
}

// 监听视频时间变化
watch(currentTime, () => {
  updateSubtitles()
  checkDiscussionTrigger()
})

// 视频暂停时停止打字
watch(isPlaying, (playing) => {
  if (!playing && typingTimer) {
    clearInterval(typingTimer)
  }
})

// 学员列表（只保留3个）
const students = ref([
  { name: '张同学', avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png', isMe: true },
  { name: '李同学', avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png', isMe: false },
  { name: '王同学', avatar: 'https://fuss10.elemecdn.com/e/5d/4a731a90594a4af544c0c25941171jpeg.jpeg', isMe: false },
])
const onlineCount = computed(() => students.value.length)

// 选项卡
const activeTab = ref('chat')
const unreadMessages = ref(0)
const showRightPanel = ref(true)

// 打断交互相关
const interruptInput = ref('')
const interruptInputRef = ref(null)
const isTeacherSpeaking = ref(true)  // 老师正在讲话
const isStudentSpeaking = ref(false) // 学员正在提问
const isTeacherTyping = ref(false)   // 老师正在回复
const showInputBox = ref(false)      // 是否显示输入框
const isInDiscussion = ref(false)    // 是否处于讨论模式

// 在线成员（助教 + 学员）
const onlineMembers = ref([
  { 
    name: '小华助教', 
    avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png', 
    isAssistant: true,
    description: 'AI智能助教，随时解答您的课程疑问，提供学习支持和资料推荐。'
  },
  { 
    name: '张同学', 
    avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png', 
    isMe: true, // 当前用户
    description: '医学院大三学生，对骨科急救方向很感兴趣，正在认真学习中。'
  },
  { 
    name: '悦悦', 
    avatar: 'https://fuss10.elemecdn.com/e/5d/4a731a90594a4af544c0c25941171jpeg.jpeg', 
    isMe: false,
    description: '医学院研究生，对基层医疗管理有深入研究，善于提出专业问题。'
  },
  { 
    name: '李同学', 
    avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png', 
    isMe: false,
    description: '医学院大二学生，专注于急救医学方向，学习态度认真。'
  },
])

// 模拟老师回复
const mockTeacherReplies = {
  '脱臼': '同学们，看这里。脱臼在医学上就是骨头"出轨"了。简单说就是关节的两块骨头错位分离了。',
  '复位': '非常好的问题！复位必须由专业医生操作，切勿自行尝试，否则可能造成二次损伤。',
  '疼痛': '脱臼后疼痛是正常的保护性反应，可以先冰敷15-20分钟缓解，但不要自行活动关节。',
  '急救': '现场急救记住RICE原则：Rest休息、Ice冰敷、Compression加压、Elevation抬高。',
  '症状': '脱臼的典型症状包括：剧烈疼痛、关节明显畸形、活动受限、局部肿胀。',
  'default': '这是一个很好的问题！让我详细为你解答。脱臼的处理需要专业知识，建议在实际遇到时第一时间拨打120急救电话。'
}

// 输入框获得焦点时
function onInputFocus() {
  // 可以暂停视频或其他操作
}

// 切换输入框显示
function toggleInputBox() {
  showInputBox.value = !showInputBox.value
  if (showInputBox.value) {
    // 进入讨论模式
    isInDiscussion.value = true
    isStudentSpeaking.value = true
    isTeacherSpeaking.value = false
    // 暂停视频
    if (videoRef.value) {
      videoRef.value.pause()
    }
    // 如果没有活动的 Q&A，准备创建新的
    if (!currentActiveQAId.value) {
      // 这里不立即创建，等用户发送消息时再创建
    }
    nextTick(() => {
      if (interruptInputRef.value) {
        interruptInputRef.value.focus()
      }
    })
  } else {
    // 关闭输入框时，恢复老师高亮（但保持讨论模式直到点击结束讨论）
    isStudentSpeaking.value = false
    isTeacherSpeaking.value = true
  }
}

// 结束讨论，继续播放视频
function endDiscussion() {
  // 标记当前 Q&A 为已结束
  const activeQA = qaList.value.find(qa => qa.id === currentActiveQAId.value)
  if (activeQA) {
    activeQA.isActive = false
  }
  
  currentActiveQAId.value = null
  isInDiscussion.value = false
  showInputBox.value = false
  isStudentSpeaking.value = false
  isTeacherSpeaking.value = true
  isTeacherTyping.value = false
  // 继续播放视频
  if (videoRef.value) {
    videoRef.value.play()
  }
}

// 发送打断提问
function sendInterrupt() {
  if (!interruptInput.value.trim() || isTeacherTyping.value) return
  
  const question = interruptInput.value.trim()
  
  // 确保进入讨论模式
  isInDiscussion.value = true
  
  // 暂停视频
  if (videoRef.value) {
    videoRef.value.pause()
  }
  
  // 切换到学员高亮
  isTeacherSpeaking.value = false
  isStudentSpeaking.value = true
  
  // 判断是新建 Q&A 还是加入已有的
  if (!currentActiveQAId.value) {
    // 用户主动发起提问，创建新的 Q&A
    createNewQA(question, true)
  } else {
    // 加入别人的讨论，添加到当前活动的 Q&A
    addMessageToActiveQA({
      user: '张同学',
      avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png',
      text: question,
      isTeacher: false,
      isSelf: true
    })
  }
  
  // 添加到对话记录
  messages.value.push({
    user: '我',
    avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png',
    text: question,
    time: new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' }),
    isSelf: true
  })
  
  interruptInput.value = ''
  
  // 滚动聊天记录
  nextTick(() => {
    if (chatScrollRef.value) {
      chatScrollRef.value.scrollTop = chatScrollRef.value.scrollHeight
    }
  })
  
  // 模拟老师回复
  setTimeout(() => {
    isStudentSpeaking.value = false
    isTeacherSpeaking.value = true
    isTeacherTyping.value = true
    showInputBox.value = false  // 老师回复时隐藏输入框
    
    // 根据关键词匹配回复
    let reply = mockTeacherReplies.default
    for (const [keyword, response] of Object.entries(mockTeacherReplies)) {
      if (keyword !== 'default' && question.includes(keyword)) {
        reply = response
        break
      }
    }
    
    // 更新对话气泡显示老师回复
    currentSubtitleText.value = reply
    
    setTimeout(() => {
      isTeacherTyping.value = false
      
      // 添加老师回复到当前 Q&A
      addMessageToActiveQA({
        user: '林正医生',
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png',
        text: reply,
        isTeacher: true
      })
      
      // 添加到对话记录
      messages.value.push({
        user: '林正医生',
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png',
        text: reply,
        time: new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' }),
        isTeacher: true
      })
      
      nextTick(() => {
        if (chatScrollRef.value) {
          chatScrollRef.value.scrollTop = chatScrollRef.value.scrollHeight
        }
      })
      
      // 保持讨论模式，用户可以继续提问或点击"结束讨论"
    }, 1500)
  }, 800)
}

// 切换右侧面板
function toggleRightPanel() {
  showRightPanel.value = !showRightPanel.value
}

// 笔记数据
const notes = ref([
  {
    timestamp: '00:00 - 02:30',
    date: '2026-04-09',
    title: '课程导入：脱臼概述',
    content: `
      <p>脱臼（Dislocation）是指关节面完全失去正常的对合关系，是骨科常见的急症之一。</p>
      <p><strong>重点知识：</strong></p>
      <ul>
        <li>脱臼分为完全脱臼和不完全脱臼（半脱臼）</li>
        <li>常见部位：肩关节、肘关节、髋关节、下颌关节</li>
        <li>主要症状：剧烈疼痛、关节畸形、活动受限</li>
      </ul>
    `,
    tags: ['基础概念', '重点']
  },
  {
    timestamp: '02:30 - 08:00',
    date: '2026-04-09',
    title: '脱臼的识别与判断',
    content: `
      <p>如何快速识别脱臼？掌握以下"看、问、比、触"四步法：</p>
      <ol>
        <li><strong>看</strong>：观察患处是否有明显畸形、肿胀</li>
        <li><strong>问</strong>：询问受伤机制和疼痛程度</li>
        <li><strong>比</strong>：与健侧对比，观察长度、形态差异</li>
        <li><strong>触</strong>：轻柔检查，感受关节位置异常</li>
      </ol>
      <p class="note-warning">⚠️ 注意：非专业人员切勿尝试复位！</p>
    `,
    tags: ['诊断技巧', '四步法']
  },
  {
    timestamp: '08:00 - 15:00',
    date: '2026-04-09',
    title: '现场急救处理原则',
    content: `
      <p>脱臼现场急救遵循<strong>RICE原则</strong>：</p>
      <ul>
        <li><strong>R</strong>est（休息）：立即停止活动，保持静止</li>
        <li><strong>I</strong>ce（冰敷）：用冰袋或冷敷减轻肿胀</li>
        <li><strong>C</strong>ompression（加压）：适当包扎固定</li>
        <li><strong>E</strong>levation（抬高）：抬高患肢减少出血</li>
      </ul>
      <p>固定后应尽快送医，由专业医生进行复位治疗。</p>
    `,
    tags: ['急救处理', 'RICE原则', '重点']
  }
])
const notesScrollRef = ref(null)

// 聊天
const inputText = ref('')
const messages = ref([
  { user: '林正医生', avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', text: '欢迎大家来到今天的课程，有问题随时提出！', time: '10:00', isTeacher: true },
  { user: '小华助教', avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png', text: '大家好，我是AI助教小华，课程中有任何疑问可以随时问我~', time: '10:01', isAssistant: true },
  { user: '张同学', avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png', text: '老师好！期待今天的课程', time: '10:02', isSelf: false },
  { user: '李同学', avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png', text: '脱臼后第一时间应该怎么处理？', time: '10:05', isSelf: false },
  { user: '林正医生', avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', text: '好问题！首先要保持冷静，固定伤处，避免自行复位，及时就医。', time: '10:06', isTeacher: true },
])

// Q&A 对话列表（可折叠）
const qaList = ref([
  {
    id: 1,
    title: 'Q&A',
    isExpanded: false,
    isActive: false,
    videoTime: '11',
    initiator: null,
    messages: [
      { 
        user: '林正医生', 
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', 
        text: '同学们，看这里。脱臼在医学上就是骨头"出轨"了。注意这个示意图，肩关节和肘关节是最容易"离家出走"的常客。大家觉得，为什么这些部位最容易脱臼?',
        isTeacher: true,
        highlights: [
          { type: 'spotlight', text: 'Spotlight' },
          { type: 'laser', text: 'Laser' }
        ]
      },
      { 
        user: '阿强', 
        avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png', 
        text: '我觉得是因为这些关节平时动得最多，而且活动范围特别大，像肩膀就能甩好几圈，稳固性肯定不如膝盖那种吧?',
        isTeacher: false
      },
      { 
        user: '悦悦', 
        avatar: 'https://fuss10.elemecdn.com/e/5d/4a731a90594a4af544c0c25941171jpeg.jpeg', 
        text: '阿强说得对，这其实是"灵活性"牺牲了"稳定性"。从解剖学看，肩关节窝特别浅，就像一个小碟子托着大球，只要周围韧带稍微松弛或受外力，骨头就很容易滑出去了。',
        isTeacher: false
      },
      { 
        user: '林正医生', 
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', 
        text: '悦悦形容得太形象了！大家看白板，肩关节这种"大球托在小碟子上"的结构，确实极不稳定。这时如果外力从侧面一推，骨头就会像这样滑出轨道。那么，这种"滑出"除了骨头移位，还会扯断什么组织呢?',
        isTeacher: true,
        highlights: [
          { type: 'open', text: 'Open' },
          { type: 'shape', text: 'Shape' },
          { type: 'shape', text: 'Shape' },
          { type: 'line', text: 'Line' }
        ],
        isTyping: false
      }
    ]
  },
  {
    id: 2,
    title: 'Q&A',
    isExpanded: false,
    isActive: false,
    videoTime: '25',
    initiator: null,
    messages: [
      { 
        user: '王同学', 
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', 
        text: '老师，脱臼后可以自己复位吗？',
        isTeacher: false
      },
      { 
        user: '林正医生', 
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', 
        text: '这是一个非常重要的问题！答案是：绝对不可以！自行复位可能导致血管神经损伤、骨折等严重后果。正确做法是固定伤处，等待专业医生处理。',
        isTeacher: true
      }
    ]
  },
  {
    id: 3,
    title: 'Q&A',
    isExpanded: true,
    isActive: true,
    videoTime: '5',
    initiator: {
      name: '张同学',
      avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png',
      isSelf: true
    },
    messages: [
      { 
        user: '张同学', 
        avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png', 
        text: '老师，日常生活中最容易导致脱臼的动作有哪些？',
        isTeacher: false,
        isSelf: true
      },
      { 
        user: '林正医生', 
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', 
        text: '好问题！常见的有：摔倒时手撑地（肩脱臼）、剧烈运动碰撞、被人猛拉手臂、打哈欠太用力（下颌脱臼）。大家日常要注意避免这些动作。',
        isTeacher: true
      },
      { 
        user: '李同学', 
        avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png', 
        text: '打哈欠也能脱臼吗？这也太夸张了吧！',
        isTeacher: false
      },
      { 
        user: '林正医生', 
        avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png', 
        text: '是的！下颌关节脱臼在临床上并不少见，尤其是习惯性张大嘴或者关节本身较松弛的人。',
        isTeacher: true,
        isTyping: false
      }
    ]
  }
])

// 讨论邀请相关
const showDiscussionInvite = ref(false)
const currentDiscussion = ref(null)
const discussionTriggered = ref({}) // 记录已触发过的讨论时间点
const discussionCountdown = ref(5) // 倒计时秒数
const countdownProgress = ref(100) // 倒计时进度百分比
let countdownTimer = null
const currentActiveQAId = ref(null) // 当前活动的 Q&A ID

// 预设的讨论触发点
const discussionTriggers = [
  {
    time: 5,
    type: 'discussion', // 学员发起讨论
    topic: '基层高血压管理要素的落实挑战',
    initiator: {
      name: '悦悦',
      avatar: 'https://fuss10.elemecdn.com/e/5d/4a731a90594a4af544c0c25941171jpeg.jpeg',
      isSelf: false,
      isTeacher: false
    },
    target: null, // 学员发起讨论没有指定目标
    participants: [
      { avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png' },
      { avatar: 'https://fuss10.elemecdn.com/e/5d/4a731a90594a4af544c0c25941171jpeg.jpeg' },
      { avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png' },
      { avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png' }
    ]
  },
  {
    time: 10,
    type: 'question', // 老师提问
    topic: '张同学，请回答一下：脱臼后第一时间应该采取什么措施？',
    initiator: {
      name: '林正医生',
      avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png',
      isSelf: false,
      isTeacher: true
    },
    target: {
      name: '张同学', // 被提问的学员（当前用户）
      avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png',
      isSelf: true // 是自己
    },
    participants: [
      { avatar: 'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png' },
      { avatar: 'https://fuss10.elemecdn.com/e/5d/4a731a90594a4af544c0c25941171jpeg.jpeg' },
      { avatar: 'https://cube.elemecdn.com/9/c2/f0ee8a3c7c9638a54940382568c9dpng.png' }
    ]
  }
]

// 切换 Q&A 折叠状态
function toggleQA(idx) {
  qaList.value[idx].isExpanded = !qaList.value[idx].isExpanded
}

// 折叠所有非活动的 Q&A
function collapseOtherQAs(activeId) {
  qaList.value.forEach(qa => {
    if (qa.id !== activeId) {
      qa.isExpanded = false
      qa.isActive = false
    }
  })
}

// 创建新的 Q&A（用户主动提问）
function createNewQA(question, isSelf = true) {
  // 折叠之前的所有 Q&A
  collapseOtherQAs(null)
  
  const videoTime = Math.floor(currentTime.value)
  const newQA = {
    id: Date.now(),
    title: 'Q&A',
    isExpanded: true,
    isActive: true,
    videoTime: `${videoTime}`,
    initiator: isSelf ? {
      name: '张同学',
      avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png',
      isSelf: true
    } : null,
    messages: [
      {
        user: isSelf ? '张同学' : currentDiscussion.value?.initiator?.name,
        avatar: isSelf ? 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png' : currentDiscussion.value?.initiator?.avatar,
        text: question,
        isTeacher: false,
        isSelf: isSelf
      }
    ]
  }
  
  qaList.value.unshift(newQA)
  currentActiveQAId.value = newQA.id
  
  // 切换到互动面板
  activeTab.value = 'chat'
  
  return newQA
}

// 添加消息到当前活动的 Q&A
function addMessageToActiveQA(message) {
  const activeQA = qaList.value.find(qa => qa.id === currentActiveQAId.value)
  if (activeQA) {
    activeQA.messages.push(message)
  }
}

// 启动倒计时
function startCountdown() {
  discussionCountdown.value = 5
  countdownProgress.value = 100
  
  if (countdownTimer) {
    clearInterval(countdownTimer)
  }
  
  const startTime = Date.now()
  const duration = 5000 // 5秒
  
  countdownTimer = setInterval(() => {
    const elapsed = Date.now() - startTime
    const remaining = Math.max(0, duration - elapsed)
    
    discussionCountdown.value = Math.ceil(remaining / 1000)
    countdownProgress.value = (remaining / duration) * 100
    
    if (remaining <= 0) {
      clearInterval(countdownTimer)
      countdownTimer = null
      // 倒计时结束，自动跳过
      skipDiscussion()
    }
  }, 50) // 50ms 更新一次，使进度条更平滑
}

// 停止倒计时
function stopCountdown() {
  if (countdownTimer) {
    clearInterval(countdownTimer)
    countdownTimer = null
  }
}

// 检查是否需要触发讨论
function checkDiscussionTrigger() {
  const currentSec = Math.floor(currentTime.value)
  
  for (const trigger of discussionTriggers) {
    if (currentSec === trigger.time && !discussionTriggered.value[trigger.time]) {
      // 标记已触发
      discussionTriggered.value[trigger.time] = true
      // 暂停视频
      if (videoRef.value) {
        videoRef.value.pause()
      }
      // 显示讨论邀请
      currentDiscussion.value = {
        ...trigger,
        videoTime: `${trigger.time}s`
      }
      showDiscussionInvite.value = true
      // 高亮发起者
      highlightMember(trigger.initiator.name)
      // 启动倒计时
      startCountdown()
    }
  }
}

// 判断某个成员是否应该显示弹窗
// 如果是讨论，显示在发起者头像上
// 如果是提问，显示在被提问者（target）头像上
function isDiscussingMember(memberName) {
  if (!showDiscussionInvite.value || !currentDiscussion.value) return false
  
  // 如果是老师提问，弹窗显示在被提问学员头像上
  if (currentDiscussion.value.type === 'question' && currentDiscussion.value.target) {
    return currentDiscussion.value.target.name === memberName
  }
  
  // 如果是学员发起讨论，弹窗显示在发起者头像上
  return currentDiscussion.value.initiator?.name === memberName
}

// 判断老师是否正在发起提问（弹窗显示在学员头像上，不是老师头像）
function isTeacherAsking() {
  return false // 老师提问时弹窗不显示在老师头像上
}

// 判断当前是否是提问我（用于显示不同的按钮文案）
function isQuestionToMe() {
  return currentDiscussion.value?.type === 'question' && currentDiscussion.value?.target?.isSelf === true
}

// 获取弹窗显示的发起人信息
function getPopupInitiator() {
  if (currentDiscussion.value?.type === 'question') {
    // 提问类型显示老师信息
    return currentDiscussion.value.initiator
  }
  // 讨论类型显示发起者信息
  return currentDiscussion.value?.initiator
}

// 高亮某个成员
function highlightMember(name) {
  // 可以通过修改状态来高亮对应成员
  // 如果是老师提问，高亮被提问的学员
  if (currentDiscussion.value?.type === 'question' && currentDiscussion.value?.target) {
    isTeacherSpeaking.value = false
    isStudentSpeaking.value = true
  } else if (currentDiscussion.value?.initiator?.isTeacher) {
    isTeacherSpeaking.value = true
    isStudentSpeaking.value = false
  } else {
    isTeacherSpeaking.value = false
    isStudentSpeaking.value = true
  }
}

// 加入讨论
function joinDiscussion() {
  stopCountdown()
  showDiscussionInvite.value = false
  isInDiscussion.value = true
  showInputBox.value = true
  activeTab.value = 'chat'
  
  // 折叠之前的所有 Q&A
  collapseOtherQAs(null)
  
  // 添加一条新的 Q&A
  const isTeacherQuestion = currentDiscussion.value?.initiator?.isTeacher === true
  const newQA = {
    id: Date.now(),
    title: 'Q&A',
    isExpanded: true,
    isActive: true,
    videoTime: currentDiscussion.value?.videoTime,
    initiator: currentDiscussion.value?.initiator,
    type: currentDiscussion.value?.type, // 保存类型：discussion 或 question
    messages: [
      {
        user: currentDiscussion.value?.initiator?.name,
        avatar: currentDiscussion.value?.initiator?.avatar,
        text: currentDiscussion.value?.topic,
        isTeacher: isTeacherQuestion
      }
    ]
  }
  qaList.value.unshift(newQA)
  currentActiveQAId.value = newQA.id
  
  nextTick(() => {
    if (interruptInputRef.value) {
      interruptInputRef.value.focus()
    }
  })
}

// 跳过讨论
function skipDiscussion() {
  stopCountdown()
  showDiscussionInvite.value = false
  isStudentSpeaking.value = false
  isTeacherSpeaking.value = true
  // 继续播放视频
  if (videoRef.value) {
    videoRef.value.play()
  }
}

// 关闭讨论邀请（不参与也不跳过，只是关闭弹窗）
function dismissDiscussion() {
  stopCountdown()
  showDiscussionInvite.value = false
  isStudentSpeaking.value = false
  isTeacherSpeaking.value = true
  // 继续播放视频
  if (videoRef.value) {
    videoRef.value.play()
  }
}
const chatScrollRef = ref(null)

// 切换到互动时清除未读
watch(activeTab, (val) => {
  if (val === 'chat') {
    unreadMessages.value = 0
  }
})

// 视频方法
function togglePlay() {
  if (videoRef.value) {
    if (isPlaying.value) {
      videoRef.value.pause()
    } else {
      videoRef.value.play()
    }
  }
}

function onPlay() {
  isPlaying.value = true
}

function onPause() {
  isPlaying.value = false
}

function onTimeUpdate() {
  if (videoRef.value) {
    currentTime.value = videoRef.value.currentTime
  }
}

function onLoadedMetadata() {
  if (videoRef.value) {
    duration.value = videoRef.value.duration
    // 默认展示第一帧
    videoRef.value.currentTime = 0
    videoRef.value.pause()
  }
}

function handleProgressClick(e) {
  if (videoRef.value && duration.value) {
    const rect = e.currentTarget.getBoundingClientRect()
    const percent = (e.clientX - rect.left) / rect.width
    videoRef.value.currentTime = percent * duration.value
  }
}

function cycleSpeed() {
  const speeds = [0.5, 1, 1.5, 2]
  const idx = speeds.indexOf(playbackSpeed.value)
  playbackSpeed.value = speeds[(idx + 1) % speeds.length]
  if (videoRef.value) {
    videoRef.value.playbackRate = playbackSpeed.value
  }
}

function toggleMute() {
  isMuted.value = !isMuted.value
  if (videoRef.value) {
    videoRef.value.muted = isMuted.value
  }
}

function toggleLoop() {
  isLoop.value = !isLoop.value
  if (videoRef.value) {
    videoRef.value.loop = isLoop.value
  }
}

function toggleDrawing() {
  isDrawing.value = !isDrawing.value
}

function prevSection() {
  // 上一节逻辑
}

function nextSection() {
  // 下一节逻辑
}

function formatTime(seconds) {
  if (!seconds || isNaN(seconds)) return '00:00'
  const mins = Math.floor(seconds / 60)
  const secs = Math.floor(seconds % 60)
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}

function sendMessage() {
  if (inputText.value.trim()) {
    messages.value.push({
      user: '我',
      avatar: 'https://cube.elemecdn.com/3/7c/3ea6beec64369c2642b92c6726f1epng.png',
      text: inputText.value,
      time: new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' }),
      isSelf: true
    })
    inputText.value = ''
    nextTick(() => {
      if (chatScrollRef.value) {
        chatScrollRef.value.scrollTop = chatScrollRef.value.scrollHeight
      }
    })
  }
}

// 组件销毁时清理
onUnmounted(() => {
  stopCountdown()
  if (typingTimer) {
    clearInterval(typingTimer)
  }
})
</script>

<style scoped>
.classroom-container {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #f5f7fa 0%, #e4ecf7 50%, #eef2f7 100%);
  color: #333;
  overflow: visible;
}

/* 顶部导航 */
.top-header {
  height: 56px;
  min-height: 56px;
  background: linear-gradient(135deg, #ffffff 0%, #fafbfc 100%);
  border-bottom: 1px solid rgba(99, 102, 241, 0.1);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  flex-shrink: 0;
  box-shadow: 0 2px 12px rgba(99, 102, 241, 0.08);
}

.header-left {
  display: flex;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-icon {
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-text {
  font-size: 18px;
  font-weight: 600;
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: 1px;
}

.header-center {
  flex: 1;
  display: flex;
  justify-content: center;
}

.course-title {
  font-size: 15px;
  color: #374151;
  font-weight: 500;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 8px;
}

.header-btn {
  color: #6b7280;
  font-size: 18px;
  transition: color 0.2s;
}

.header-btn:hover {
  color: #6366f1;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: 12px;
  padding-left: 12px;
  border-left: 1px solid #e5e7eb;
}

.user-name {
  font-size: 14px;
  color: #374151;
}

/* 主内容区：左右结构 */
.main-wrapper {
  flex: 1;
  display: flex;
  padding: 16px;
  gap: 16px;
  overflow: visible;
  min-height: 0;
}

/* 左侧面板 */
.left-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 0;
  min-height: 0;
  overflow: visible;
}

/* 视频播放区 */
.video-panel {
  flex: 1;
  min-height: 0;
  border-radius: 20px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 8px 32px rgba(99, 102, 241, 0.15), 0 2px 8px rgba(0, 0, 0, 0.05);
  background: linear-gradient(135deg, #ffffff 0%, #fafbff 100%);
  border: 1px solid rgba(99, 102, 241, 0.08);
}

.video-wrapper {
  flex: 1;
  position: relative;
  min-height: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f8fafc;
  overflow: hidden;
}

.video-player {
  height: 100%;
  width: auto;
  max-width: 100%;
  object-fit: contain;
  display: block;
  background: transparent;
}

/* 视频控制区域 */
.video-control-area {
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  border-top: 1px solid rgba(99, 102, 241, 0.1);
  flex-shrink: 0;
}

/* 进度条 */
.progress-bar-container {
  padding: 12px 16px 8px;
}

.time-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  font-size: 11px;
  color: #6b7280;
  font-family: 'SF Mono', 'Monaco', monospace;
}

.progress-track {
  height: 6px;
  background: linear-gradient(90deg, #e0e7ff 0%, #ede9fe 100%);
  border-radius: 3px;
  position: relative;
  cursor: pointer;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #6366f1 0%, #8b5cf6 50%, #a855f7 100%);
  border-radius: 3px;
  transition: width 0.1s;
}

.progress-handle {
  width: 14px;
  height: 14px;
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  border: 2px solid #fff;
  border-radius: 50%;
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
  box-shadow: 0 2px 8px rgba(99, 102, 241, 0.4);
  transition: left 0.1s;
}

/* 视频控制栏 */
.video-controls {
  height: 48px;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
  border-top: 1px solid rgba(99, 102, 241, 0.08);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 0 16px;
}

.control-item {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 10px;
  transition: all 0.2s;
  color: #64748b;
}

.control-item:hover {
  background: linear-gradient(135deg, #eef2ff 0%, #e0e7ff 100%);
  color: #6366f1;
}

.control-item.active {
  color: #6366f1;
  background: linear-gradient(135deg, #eef2ff 0%, #e0e7ff 100%);
}

.control-item.play-item {
  color: #6366f1;
}

.control-item.speed-item {
  width: auto;
  padding: 0 10px;
}

.speed-label {
  font-size: 13px;
  font-weight: 600;
  color: inherit;
}

.control-svg {
  width: 20px;
  height: 20px;
}

.control-divider {
  width: 1px;
  height: 20px;
  background: linear-gradient(180deg, transparent 0%, #cbd5e1 50%, transparent 100%);
  margin: 0 6px;
}

/* 结束讨论按钮 */
.end-discussion-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 16px;
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  border: 1px solid #f59e0b;
  border-radius: 20px;
  color: #b45309;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.end-discussion-btn:hover {
  background: linear-gradient(135deg, #fde68a 0%, #fcd34d 100%);
  box-shadow: 0 2px 8px rgba(245, 158, 11, 0.3);
}

.discussion-dot {
  width: 8px;
  height: 8px;
  background: #ef4444;
  border-radius: 50%;
  animation: blink-dot 1s infinite;
}

@keyframes blink-dot {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0.3; }
}

/* 互动区域：老师-对话-学员 布局 */
.interaction-area {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-shrink: 0;
  height: 140px;
  min-height: 140px;
  padding: 12px 16px;
  background: linear-gradient(135deg, #ffffff 0%, #fafbff 100%);
  border-radius: 20px;
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.08);
  position: relative;
  z-index: 10;
  overflow: visible;
}

/* 左侧讲师区域 */
.teacher-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
  transition: all 0.3s ease;
}

.teacher-section.is-speaking .avatar-ring {
  border-color: #10b981;
  box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.2);
}

/* 头像悬浮容器 */
.avatar-with-tooltip {
  position: relative;
}

.member-avatar-wrapper {
  position: relative;
}

/* 简介悬浮卡片 */
.profile-tooltip {
  position: absolute;
  width: 280px;
  background: linear-gradient(135deg, #1f2937 0%, #374151 100%);
  border-radius: 16px;
  padding: 16px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3), 0 0 0 1px rgba(255, 255, 255, 0.1);
  opacity: 0;
  visibility: hidden;
  transform: translateY(10px);
  transition: all 0.3s ease;
  z-index: 9999;
  pointer-events: none;
}

.avatar-with-tooltip:hover .profile-tooltip,
.member-avatar-wrapper:hover .profile-tooltip {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

/* 上方显示的卡片 */
.top-tooltip {
  bottom: calc(100% + 16px);
  left: 50%;
  transform: translateX(-50%) translateY(10px);
}

.avatar-with-tooltip:hover .top-tooltip,
.member-avatar-wrapper:hover .top-tooltip {
  transform: translateX(-50%) translateY(0);
}

/* 三角箭头指向下方 */
.top-tooltip::before {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 50%;
  transform: translateX(-50%) rotate(45deg);
  width: 16px;
  height: 16px;
  background: linear-gradient(135deg, #374151 0%, #1f2937 100%);
  border-right: 1px solid rgba(255, 255, 255, 0.1);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.tooltip-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.tooltip-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.tooltip-name {
  font-size: 16px;
  font-weight: 600;
  color: #fff;
}

.tooltip-badge {
  display: inline-block;
  font-size: 11px;
  padding: 2px 8px;
  border-radius: 10px;
  font-weight: 500;
  width: fit-content;
}

.tooltip-badge.teacher {
  background: linear-gradient(135deg, #10b981 0%, #059669 100%);
  color: #fff;
}

.tooltip-badge.student {
  background: linear-gradient(135deg, #8b5cf6 0%, #6d28d9 100%);
  color: #fff;
}

.tooltip-badge.assistant {
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  color: #fff;
}

.tooltip-desc {
  font-size: 13px;
  line-height: 1.6;
  color: #d1d5db;
  margin: 0;
}

.avatar-ring {
  width: 72px;
  height: 72px;
  border-radius: 50%;
  border: 3px solid #e5e7eb;
  padding: 3px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  background: #fff;
}

.avatar-ring.active {
  border-color: #10b981;
  box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.2), 0 0 20px rgba(16, 185, 129, 0.3);
  animation: pulse-ring 2s infinite;
}

@keyframes pulse-ring {
  0%, 100% { box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.2), 0 0 20px rgba(16, 185, 129, 0.3); }
  50% { box-shadow: 0 0 0 6px rgba(16, 185, 129, 0.3), 0 0 30px rgba(16, 185, 129, 0.4); }
}

.role-label {
  font-size: 12px;
  font-weight: 600;
  color: #374151;
  padding: 4px 12px;
  background: linear-gradient(135deg, #f0fdf4 0%, #dcfce7 100%);
  border-radius: 12px;
  border: 1px solid rgba(16, 185, 129, 0.2);
}

/* 中间对话气泡区域 */
.conversation-section {
  flex: 1;
  min-width: 0;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.conversation-bubble {
  flex: 1;
  background: linear-gradient(135deg, #f5f3ff 0%, #ede9fe 100%);
  border-radius: 16px;
  padding: 12px 16px;
  position: relative;
  border: 1px solid rgba(139, 92, 246, 0.15);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  min-height: 0;
}

.conversation-bubble::before {
  content: '';
  position: absolute;
  left: -8px;
  top: 20px;
  width: 16px;
  height: 16px;
  background: linear-gradient(135deg, #f5f3ff 0%, #ede9fe 100%);
  transform: rotate(45deg);
  border-left: 1px solid rgba(139, 92, 246, 0.15);
  border-bottom: 1px solid rgba(139, 92, 246, 0.15);
}

.bubble-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
  flex-shrink: 0;
}

.bubble-name {
  font-size: 13px;
  font-weight: 600;
  color: #6d28d9;
}

.speaking-indicator {
  display: flex;
  align-items: center;
  gap: 2px;
  margin-left: 4px;
}

.speaking-indicator i {
  width: 3px;
  height: 12px;
  background: linear-gradient(180deg, #8b5cf6 0%, #6d28d9 100%);
  border-radius: 2px;
  animation: sound-wave 0.8s ease-in-out infinite;
}

.speaking-indicator i:nth-child(1) { animation-delay: 0s; height: 8px; }
.speaking-indicator i:nth-child(2) { animation-delay: 0.2s; height: 14px; }
.speaking-indicator i:nth-child(3) { animation-delay: 0.4s; height: 10px; }

@keyframes sound-wave {
  0%, 100% { transform: scaleY(0.5); }
  50% { transform: scaleY(1); }
}

.bubble-content {
  flex: 1;
  overflow-y: auto;
  font-size: 14px;
  line-height: 1.7;
  color: #4c1d95;
  min-height: 0;
  scroll-behavior: smooth;
}

/* 自定义滚动条样式 */
.bubble-content::-webkit-scrollbar {
  width: 4px;
}

.bubble-content::-webkit-scrollbar-track {
  background: transparent;
}

.bubble-content::-webkit-scrollbar-thumb {
  background: rgba(139, 92, 246, 0.3);
  border-radius: 2px;
}

.bubble-content::-webkit-scrollbar-thumb:hover {
  background: rgba(139, 92, 246, 0.5);
}

.bubble-text {
  display: inline;
}

.typing-cursor {
  display: inline-block;
  color: #8b5cf6;
  animation: blink-cursor 1s infinite;
  margin-left: 2px;
}

@keyframes blink-cursor {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

/* 右侧学员区域 */
.student-section {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8px;
  flex-shrink: 0;
}

/* 在线成员（头像上方） */
.online-members-top {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 8px;
}

.member-avatar-top {
  border: 2px solid #fff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.2s;
}

.member-avatar-top:hover {
  transform: scale(1.1);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

/* 下方区域：横向排列 */
.student-bottom-area {
  display: flex;
  align-items: center;
  gap: 12px;
}

.input-area {
  display: flex;
  align-items: center;
  gap: 8px;
  background: #fff;
  border-radius: 24px;
  padding: 6px 6px 6px 16px;
  border: 2px solid rgba(139, 92, 246, 0.3);
  box-shadow: 0 2px 12px rgba(139, 92, 246, 0.15);
  transition: all 0.3s;
  min-width: 220px;
}

.input-area:focus-within {
  border-color: #8b5cf6;
  box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.15);
}

.interrupt-input {
  flex: 1;
  border: none;
  outline: none;
  font-size: 13px;
  color: #374151;
  background: transparent;
}

.interrupt-input::placeholder {
  color: #9ca3af;
}

.interrupt-input:disabled {
  opacity: 0.6;
}

.send-interrupt-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: linear-gradient(135deg, #8b5cf6 0%, #6d28d9 100%);
  border: none;
  color: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  flex-shrink: 0;
}

.send-interrupt-btn:hover:not(:disabled) {
  transform: scale(1.05);
  box-shadow: 0 4px 12px rgba(139, 92, 246, 0.4);
}

.send-interrupt-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.action-buttons {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.action-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: #f3f4f6;
  border: 1px solid #e5e7eb;
  color: #6b7280;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.action-btn:hover {
  background: linear-gradient(135deg, #eef2ff 0%, #e0e7ff 100%);
  color: #6366f1;
  border-color: rgba(99, 102, 241, 0.3);
}

.action-btn.active {
  background: linear-gradient(135deg, #8b5cf6 0%, #6d28d9 100%);
  color: #fff;
  border-color: transparent;
  box-shadow: 0 4px 12px rgba(139, 92, 246, 0.4);
}

.student-avatar-section {
  transition: all 0.3s ease;
}

.avatar-ring.student-ring {
  width: 68px;
  height: 68px;
  border: 3px solid #e5e7eb;
}

.avatar-ring.student-ring.active {
  border-color: #8b5cf6;
  box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.2), 0 0 20px rgba(139, 92, 246, 0.3);
  animation: pulse-ring-purple 2s infinite;
}

@keyframes pulse-ring-purple {
  0%, 100% { box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.2), 0 0 20px rgba(139, 92, 246, 0.3); }
  50% { box-shadow: 0 0 0 6px rgba(139, 92, 246, 0.3), 0 0 30px rgba(139, 92, 246, 0.4); }
}

.student-avatar-section.is-speaking .avatar-ring.student-ring {
  border-color: #8b5cf6;
  box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.2), 0 0 20px rgba(139, 92, 246, 0.3);
}

.section-header {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 8px;
  font-size: 12px;
  font-weight: 600;
  color: #374151;
}

.section-icon {
  color: #6366f1;
  font-size: 14px;
}

@keyframes pulse-dot {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(0.8); }
}

/* 字幕滚动区域 */
.subtitle-area {
  flex: 1;
  overflow-y: auto;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
  border-radius: 10px;
  padding: 8px 10px;
  border: 1px solid rgba(99, 102, 241, 0.1);
  min-height: 0;
}

.subtitle-content {
  font-size: 12px;
  color: #4b5563;
  line-height: 1.6;
}

.subtitle-text {
  color: #374151;
}

.typing-cursor {
  color: #6366f1;
  animation: blink 1s infinite;
  font-weight: 300;
  margin-left: 1px;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

.subtitle-area::-webkit-scrollbar {
  width: 3px;
}

.subtitle-area::-webkit-scrollbar-track {
  background: transparent;
}

.subtitle-area::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, #c7d2fe 0%, #a5b4fc 100%);
  border-radius: 2px;
}

/* 在线成员区域 */
.members-section {
  width: 200px;
  flex-shrink: 0;
  background: linear-gradient(135deg, #ffffff 0%, #fafbff 100%);
  border-radius: 16px;
  padding: 12px;
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.1), 0 1px 3px rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(99, 102, 241, 0.08);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.online-count {
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  color: #fff;
  font-size: 10px;
  padding: 2px 8px;
  border-radius: 10px;
  margin-left: auto;
  font-weight: 500;
}

.members-list {
  flex: 1;
  display: flex;
  gap: 10px;
  align-items: center;
  justify-content: center;
  overflow-x: auto;
  overflow-y: hidden;
  padding-top: 4px;
}

.member-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.avatar-wrapper {
  position: relative;
}

.member-badge {
  position: absolute;
  bottom: -2px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 8px;
  padding: 1px 4px;
  border-radius: 4px;
  white-space: nowrap;
  font-weight: 500;
}

.member-badge.assistant {
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  color: #fff;
}

.member-badge.student {
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  color: #fff;
}

.member-badge.is-me {
  background: linear-gradient(135deg, #f43f5e 0%, #e11d48 100%);
  color: #fff;
}

.member-name {
  font-size: 10px;
  color: #6b7280;
  text-align: center;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 40px;
}

.members-list::-webkit-scrollbar {
  height: 2px;
}

.members-list::-webkit-scrollbar-track {
  background: transparent;
}

.members-list::-webkit-scrollbar-thumb {
  background: linear-gradient(90deg, #c7d2fe 0%, #a5b4fc 100%);
  border-radius: 2px;
}

/* 右侧面板 */
.right-panel {
  width: 360px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
}

.tab-panel {
  flex: 1;
  background: linear-gradient(135deg, #ffffff 0%, #fafbff 100%);
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 8px 32px rgba(99, 102, 241, 0.12), 0 2px 8px rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(99, 102, 241, 0.08);
}

/* 选项卡头部 */
.tab-header {
  display: flex;
  border-bottom: 1px solid rgba(99, 102, 241, 0.1);
  flex-shrink: 0;
  background: linear-gradient(135deg, #fafbff 0%, #f5f7ff 100%);
}

.tab-item {
  flex: 1;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  cursor: pointer;
  font-size: 14px;
  color: #6b7280;
  transition: all 0.2s;
  position: relative;
  border-bottom: 2px solid transparent;
}

.tab-item:hover {
  color: #6366f1;
  background: linear-gradient(180deg, #eef2ff 0%, transparent 100%);
}

.tab-item.active {
  color: #6366f1;
  font-weight: 600;
  border-bottom-color: #6366f1;
  background: linear-gradient(180deg, #eef2ff 0%, #ffffff 100%);
}

.tab-item .el-icon {
  font-size: 16px;
}

.unread-badge {
  background: linear-gradient(135deg, #f43f5e 0%, #e11d48 100%);
  color: #fff;
  font-size: 10px;
  padding: 1px 6px;
  border-radius: 10px;
  margin-left: 4px;
  font-weight: 500;
}

/* 选项卡内容 */
.tab-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* 笔记内容 */
.notes-content {
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
}

.notes-scroll {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}

.note-item {
  background: linear-gradient(135deg, #ffffff 0%, #fafbff 100%);
  border-radius: 14px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 2px 12px rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(99, 102, 241, 0.08);
  transition: all 0.2s;
}

.note-item:hover {
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.12);
  transform: translateY(-1px);
}

.note-item:last-child {
  margin-bottom: 0;
}

.note-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.note-time-tag {
  display: flex;
  align-items: center;
  gap: 4px;
  background: linear-gradient(135deg, #eef2ff 0%, #e0e7ff 100%);
  color: #6366f1;
  padding: 4px 10px;
  border-radius: 8px;
  font-size: 12px;
  font-weight: 500;
}

.note-time-tag .el-icon {
  font-size: 12px;
}

.note-date {
  font-size: 11px;
  color: #9ca3af;
}

.note-title {
  font-size: 15px;
  font-weight: 600;
  color: #1f2937;
  margin: 0 0 10px 0;
  line-height: 1.4;
}

.note-body {
  font-size: 13px;
  color: #4b5563;
  line-height: 1.7;
}

.note-body :deep(p) {
  margin: 0 0 8px 0;
}

.note-body :deep(ul),
.note-body :deep(ol) {
  margin: 8px 0;
  padding-left: 20px;
}

.note-body :deep(li) {
  margin: 4px 0;
}

.note-body :deep(strong) {
  color: #6366f1;
}

.note-body :deep(.note-warning) {
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  border-left: 3px solid #f59e0b;
  padding: 8px 12px;
  border-radius: 6px;
  margin: 10px 0;
  font-size: 12px;
  color: #92400e;
}

.note-tags {
  display: flex;
  gap: 6px;
  margin-top: 12px;
  flex-wrap: wrap;
}

.note-tag {
  background: linear-gradient(135deg, #f0f5ff 0%, #e6edff 100%);
  color: #6366f1;
  font-size: 11px;
  padding: 3px 10px;
  border-radius: 12px;
  border: 1px solid rgba(99, 102, 241, 0.2);
  font-weight: 500;
}

/* 互动内容 */
.chat-content {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-height: 0;
  overflow: hidden;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
  min-height: 0;
}

.chat-message {
  display: flex;
  gap: 10px;
}

.chat-message.is-self {
  flex-direction: row-reverse;
}

.chat-message-content {
  max-width: 80%;
}

.chat-message.is-self .chat-message-content {
  text-align: right;
}

.chat-message-header {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 4px;
  flex-wrap: wrap;
}

.chat-message.is-self .chat-message-header {
  flex-direction: row-reverse;
}

.chat-user {
  font-size: 12px;
  color: #374151;
  font-weight: 600;
}

.role-tag {
  font-size: 10px;
  padding: 1px 6px;
  border-radius: 4px;
  font-weight: 500;
}

.role-tag.teacher {
  background: linear-gradient(135deg, #ecfdf5 0%, #d1fae5 100%);
  color: #059669;
}

.role-tag.assistant {
  background: linear-gradient(135deg, #eff6ff 0%, #dbeafe 100%);
  color: #2563eb;
}

.chat-time {
  font-size: 10px;
  color: #9ca3af;
}

.chat-text {
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  padding: 10px 14px;
  border-radius: 14px;
  font-size: 13px;
  color: #374151;
  line-height: 1.5;
  display: inline-block;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.chat-message.is-self .chat-text {
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  color: #fff;
  border-radius: 14px 14px 4px 14px;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.chat-message.is-teacher .chat-text {
  background: linear-gradient(135deg, #ecfdf5 0%, #d1fae5 100%);
  border-left: 3px solid #10b981;
  border-radius: 4px 14px 14px 14px;
  color: #065f46;
}

.chat-message.is-assistant .chat-text {
  background: linear-gradient(135deg, #eff6ff 0%, #dbeafe 100%);
  border-left: 3px solid #3b82f6;
  border-radius: 4px 14px 14px 14px;
  color: #1e40af;
}

.chat-input {
  padding: 12px;
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  border-top: 1px solid rgba(99, 102, 241, 0.1);
  display: flex;
  gap: 10px;
  flex-shrink: 0;
}

.input-field {
  flex: 1;
  height: 40px;
  padding: 0 16px;
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 20px;
  font-size: 13px;
  outline: none;
  transition: all 0.2s;
  background: #fff;
}

.input-field:focus {
  border-color: #6366f1;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.input-field::placeholder {
  color: #9ca3af;
}

.send-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  border: none;
  color: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  flex-shrink: 0;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.send-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(99, 102, 241, 0.4);
}

.send-btn .el-icon {
  font-size: 18px;
}

/* 滚动条样式 */
.chat-messages::-webkit-scrollbar,
.notes-scroll::-webkit-scrollbar {
  width: 4px;
}

.chat-messages::-webkit-scrollbar-track,
.notes-scroll::-webkit-scrollbar-track {
  background: transparent;
}

.chat-messages::-webkit-scrollbar-thumb,
.notes-scroll::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, #c7d2fe 0%, #a5b4fc 100%);
  border-radius: 2px;
}

.chat-messages::-webkit-scrollbar-thumb:hover,
.notes-scroll::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(180deg, #a5b4fc 0%, #818cf8 100%);
}

/* 右侧面板切换按钮 */
.panel-toggle-btn {
  position: absolute;
  right: 376px;
  top: 50%;
  transform: translateY(-50%);
  width: 32px;
  height: 60px;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.85) 0%, rgba(139, 92, 246, 0.85) 100%);
  backdrop-filter: blur(8px);
  border-radius: 10px 0 0 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-right: none;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.panel-toggle-btn:hover {
  width: 36px;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.95) 0%, rgba(139, 92, 246, 0.95) 100%);
  box-shadow: 0 6px 16px rgba(99, 102, 241, 0.4);
}

.panel-toggle-btn.panel-hidden {
  right: 16px;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.toggle-icon {
  width: 18px;
  height: 18px;
  color: #fff;
  transition: color 0.2s;
}

.panel-toggle-btn:hover .toggle-icon {
  color: #fff;
}

/* 抽屉动画 */
.slide-drawer-enter-active,
.slide-drawer-leave-active {
  transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.slide-drawer-enter-from,
.slide-drawer-leave-to {
  transform: translateX(100%);
  opacity: 0;
}

.slide-drawer-enter-to,
.slide-drawer-leave-from {
  transform: translateX(0);
  opacity: 1;
}

/* ============ Q&A 可折叠对话样式 ============ */
.qa-item {
  background: #fff;
  border-radius: 16px;
  margin-bottom: 12px;
  border: 1px solid rgba(99, 102, 241, 0.1);
  transition: all 0.3s ease;
  flex-shrink: 0;
}

.qa-item:last-child {
  margin-bottom: 0;
}

.qa-item.is-active {
  border-color: rgba(99, 102, 241, 0.3);
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.1);
}

.qa-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  cursor: pointer;
  background: linear-gradient(135deg, #fafbff 0%, #f5f7ff 100%);
  transition: background 0.2s;
}

.qa-header:hover {
  background: linear-gradient(135deg, #f0f3ff 0%, #eef1ff 100%);
}

.qa-header-left {
  display: flex;
  align-items: center;
  gap: 10px;
}

.qa-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #d1d5db;
  transition: all 0.3s;
}

.qa-dot.active {
  background: #6366f1;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.2);
}

.qa-badge {
  padding: 3px 10px;
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  color: #fff;
  border-radius: 10px;
  font-size: 11px;
  font-weight: 600;
}

.qa-title {
  font-size: 13px;
  color: #6b7280;
  font-weight: 500;
}

.qa-header-right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.qa-count {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: #9ca3af;
}

.qa-count svg {
  color: #10b981;
}

.qa-arrow {
  color: #9ca3af;
  transition: transform 0.3s ease;
}

.qa-arrow.rotated {
  transform: rotate(180deg);
}

/* Q&A 展开内容 */
.qa-body {
  padding: 0 16px 16px;
  border-top: 1px solid rgba(99, 102, 241, 0.08);
}

.qa-initiator {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 0;
  justify-content: flex-end;
}

.initiator-label {
  font-size: 12px;
  color: #8b5cf6;
  font-weight: 500;
}

.initiator-time {
  width: 32px;
  height: 32px;
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  color: #fff;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  font-weight: 600;
}

/* Q&A 消息 */
.qa-message {
  display: flex;
  gap: 12px;
  padding: 14px 0;
  border-bottom: 1px solid rgba(99, 102, 241, 0.06);
}

.qa-message:last-child {
  border-bottom: none;
}

.qa-message-content {
  flex: 1;
  min-width: 0;
}

.qa-message-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 6px;
}

.qa-message-user {
  font-size: 13px;
  font-weight: 600;
  color: #374151;
}

.qa-role-tag {
  padding: 2px 8px;
  border-radius: 8px;
  font-size: 10px;
  font-weight: 500;
}

.qa-role-tag.teacher {
  background: linear-gradient(135deg, #dcfce7 0%, #bbf7d0 100%);
  color: #15803d;
}

.qa-role-tag.assistant {
  background: linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%);
  color: #1d4ed8;
}

.qa-role-tag.self {
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  color: #92400e;
}

.qa-message-text {
  font-size: 14px;
  line-height: 1.7;
  color: #4b5563;
}

.qa-message.is-teacher .qa-message-text {
  background: linear-gradient(135deg, #f5f3ff 0%, #ede9fe 100%);
  padding: 12px 16px;
  border-radius: 12px;
  border: 1px solid rgba(139, 92, 246, 0.1);
}

/* 自己的消息右对齐 */
.qa-message.is-self {
  flex-direction: row-reverse;
}

.qa-message.is-self .qa-message-content {
  text-align: right;
}

.qa-message.is-self .qa-message-header {
  flex-direction: row-reverse;
}

.qa-message.is-self .qa-message-text {
  background: linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%);
  padding: 12px 16px;
  border-radius: 12px;
  border: 1px solid rgba(59, 130, 246, 0.1);
  text-align: left;
  display: inline-block;
}

/* 高亮标签 */
.highlight-tag {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 10px;
  border-radius: 12px;
  font-size: 11px;
  font-weight: 600;
  margin-right: 6px;
  margin-bottom: 4px;
}

.highlight-tag.spotlight {
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  color: #92400e;
  border: 1px solid rgba(251, 191, 36, 0.3);
}

.highlight-tag.laser {
  background: linear-gradient(135deg, #fee2e2 0%, #fecaca 100%);
  color: #dc2626;
  border: 1px solid rgba(239, 68, 68, 0.3);
}

.highlight-tag.shape {
  background: linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%);
  color: #2563eb;
  border: 1px solid rgba(59, 130, 246, 0.3);
}

.highlight-tag.open {
  background: linear-gradient(135deg, #d1fae5 0%, #a7f3d0 100%);
  color: #059669;
  border: 1px solid rgba(16, 185, 129, 0.3);
}

.highlight-tag.line {
  background: linear-gradient(135deg, #fce7f3 0%, #fbcfe8 100%);
  color: #db2777;
  border: 1px solid rgba(236, 72, 153, 0.3);
}

.typing-dot {
  color: #ef4444;
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

/* 已结束标记 */
.qa-ended {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 12px;
  color: #9ca3af;
  font-size: 12px;
}

.ended-icon {
  font-size: 14px;
}

/* Q&A 展开动画 - 简化版本 */
.qa-expand-enter-active,
.qa-expand-leave-active {
  transition: opacity 0.25s ease;
}

.qa-expand-enter-from,
.qa-expand-leave-to {
  opacity: 0;
}

.qa-expand-enter-to,
.qa-expand-leave-from {
  opacity: 1;
}

/* ============ 成员头像讨论弹窗样式 ============ */
.member-avatar-wrapper.is-discussing {
  z-index: 100;
}

/* 讨论时头像高亮（金黄色） */
.member-avatar-top.highlight-ring {
  box-shadow: 0 0 0 3px #fbbf24, 0 0 15px rgba(251, 191, 36, 0.5);
  border-radius: 50%;
  animation: pulse-highlight 1.5s infinite;
}

/* 被提问时头像高亮（紫色） */
.member-avatar-top.highlight-ring-question {
  box-shadow: 0 0 0 3px #6366f1, 0 0 15px rgba(99, 102, 241, 0.5);
  border-radius: 50%;
  animation: pulse-question 1.5s infinite;
}

@keyframes pulse-highlight {
  0%, 100% { box-shadow: 0 0 0 3px #fbbf24, 0 0 15px rgba(251, 191, 36, 0.5); }
  50% { box-shadow: 0 0 0 5px #fbbf24, 0 0 25px rgba(251, 191, 36, 0.7); }
}

@keyframes pulse-question {
  0%, 100% { box-shadow: 0 0 0 3px #6366f1, 0 0 15px rgba(99, 102, 241, 0.5); }
  50% { box-shadow: 0 0 0 5px #6366f1, 0 0 25px rgba(99, 102, 241, 0.7); }
}

.member-discussion-popup {
  position: absolute;
  bottom: calc(100% + 12px);
  left: 50%;
  transform: translateX(-50%);
  background: #fff;
  border-radius: 16px;
  padding: 16px;
  padding-bottom: 20px; /* 为底部进度条留出空间 */
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
  z-index: 1000;
  min-width: 280px;
  max-width: 320px;
  overflow: hidden;
}

/* 底部倒计时进度条 */
.member-discussion-popup::before {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  height: 4px;
  width: var(--countdown-progress, 100%);
  background: linear-gradient(90deg, #fbbf24 0%, #f59e0b 100%);
  border-radius: 0 2px 2px 0;
  transition: width 0.1s linear, background 0.3s ease;
  z-index: 10;
}

/* 底部进度条背景轨道 */
.member-discussion-popup::after {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 4px;
  background: #e5e7eb;
  z-index: 9;
}

/* 弹窗底部三角箭头 */
.member-discussion-popup .popup-arrow {
  position: absolute;
  bottom: -8px;
  left: 50%;
  transform: translateX(-50%) rotate(45deg);
  width: 16px;
  height: 16px;
  background: #fff;
  box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.05);
  z-index: -1;
}

/* ============ 讨论邀请弹窗样式 ============ */
.discussion-invite-popup {
  position: absolute;
  left: 50%;
  bottom: 160px;
  transform: translateX(-50%);
  background: #fff;
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15), 0 0 0 1px rgba(0, 0, 0, 0.05);
  z-index: 1000;
  min-width: 320px;
  max-width: 400px;
}

.popup-close {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 22px;
  height: 22px;
  border: none;
  background: #f3f4f6;
  border-radius: 50%;
  font-size: 14px;
  color: #6b7280;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  z-index: 2;
}

.popup-close:hover {
  background: #e5e7eb;
  color: #374151;
}

.popup-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
  position: relative;
  z-index: 1;
}

.popup-initiator {
  font-size: 13px;
  font-weight: 600;
  color: #374151;
}

.popup-tag {
  padding: 2px 8px;
  background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);
  color: #fff;
  border-radius: 8px;
  font-size: 10px;
  font-weight: 600;
}

/* 提问标签样式 */
.popup-tag.question-tag {
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
}

/* 老师提问弹窗特殊样式 */
.member-discussion-popup.teacher-popup::before {
  background: linear-gradient(90deg, #6366f1 0%, #8b5cf6 100%);
}

/* 提问弹窗（老师提问学员）样式 */
.question-popup::before {
  background: linear-gradient(90deg, #6366f1 0%, #8b5cf6 100%);
}

.question-popup .join-discussion-btn {
  background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.4);
}

.question-popup .join-discussion-btn:hover {
  box-shadow: 0 6px 16px rgba(99, 102, 241, 0.5);
}

/* 被提问时的头像高亮 */
.member-avatar.is-targeted {
  box-shadow: 0 0 0 3px #6366f1, 0 0 15px rgba(99, 102, 241, 0.5);
  border-radius: 50%;
  animation: pulse-asking 1.5s infinite;
}

@keyframes pulse-asking {
  0%, 100% { box-shadow: 0 0 0 3px #6366f1, 0 0 15px rgba(99, 102, 241, 0.5); }
  50% { box-shadow: 0 0 0 5px #6366f1, 0 0 25px rgba(99, 102, 241, 0.7); }
}

.popup-time {
  font-size: 11px;
  color: #9ca3af;
  margin-left: auto;
}

.popup-topic {
  font-size: 14px;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 12px;
  line-height: 1.5;
  position: relative;
  z-index: 1;
}

.popup-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  position: relative;
  z-index: 1;
}

.popup-participants {
  display: flex;
  align-items: center;
  position: relative;
  z-index: 1;
}

.join-discussion-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 10px 16px;
  background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);
  color: #fff;
  border: none;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  box-shadow: 0 4px 12px rgba(251, 191, 36, 0.4);
}

.join-discussion-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(251, 191, 36, 0.5);
}

.skip-discussion-btn {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f3f4f6;
  border: none;
  border-radius: 50%;
  color: #6b7280;
  cursor: pointer;
  transition: all 0.2s;
}

.skip-discussion-btn:hover {
  background: #e5e7eb;
  color: #374151;
}

.participant-avatar {
  border: 2px solid #fff;
  margin-left: -8px;
}

.participant-avatar:first-child {
  margin-left: 0;
}

/* 讨论弹窗动画 */
.discussion-popup-enter-active,
.discussion-popup-leave-active {
  transition: all 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.discussion-popup-enter-from {
  opacity: 0;
  transform: translateX(-50%) translateY(10px) scale(0.95);
}

.discussion-popup-leave-to {
  opacity: 0;
  transform: translateX(-50%) translateY(-10px) scale(0.95);
}

.discussion-popup-enter-to,
.discussion-popup-leave-from {
  opacity: 1;
  transform: translateX(-50%) translateY(0) scale(1);
}
</style>

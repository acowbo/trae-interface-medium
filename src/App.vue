<script setup>
import { ref, computed, onMounted } from 'vue'
import draggable from 'vuedraggable'

// 任务数据结构
const tasks = ref([])

// 模态框状态
const showAddModal = ref(false)
const showEditModal = ref(false)
const currentTask = ref(null)

// 表单数据
const form = ref({
  title: '',
  description: '',
  priority: 'medium'
})

// 从LocalStorage加载数据
const loadTasks = () => {
  const saved = localStorage.getItem('tasks')
  if (saved) {
    tasks.value = JSON.parse(saved)
  } else {
    // 初始化示例数据
    tasks.value = [
      {
        id: 1,
        title: '完成Vue项目',
        description: '使用Vue 3和TailwindCSS构建一个响应式网站',
        priority: 'high',
        createdAt: new Date().toISOString(),
        status: 'todo'
      },
      {
        id: 2,
        title: '学习TypeScript',
        description: '掌握TypeScript的基本语法和类型系统',
        priority: 'medium',
        createdAt: new Date().toISOString(),
        status: 'doing'
      },
      {
        id: 3,
        title: '提交代码',
        description: '将完成的项目代码提交到GitHub',
        priority: 'low',
        createdAt: new Date().toISOString(),
        status: 'done'
      }
    ]
  }
}

// 保存数据到LocalStorage
const saveTasks = () => {
  localStorage.setItem('tasks', JSON.stringify(tasks.value))
}

// 计算属性：按状态分组的任务
const groupedTasks = computed(() => {
  return {
    todo: tasks.value.filter(task => task.status === 'todo'),
    doing: tasks.value.filter(task => task.status === 'doing'),
    done: tasks.value.filter(task => task.status === 'done')
  }
})

// 获取优先级颜色
const getPriorityColor = (priority) => {
  const colors = {
    high: 'bg-red-100 border-red-300 text-red-800',
    medium: 'bg-yellow-100 border-yellow-300 text-yellow-800',
    low: 'bg-green-100 border-green-300 text-green-800'
  }
  return colors[priority] || colors.medium
}

// 格式化日期
const formatDate = (dateString) => {
  const date = new Date(dateString)
  return date.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}

// 添加任务
const addTask = () => {
  if (!form.value.title.trim()) return
  
  const newTask = {
    id: Date.now(),
    ...form.value,
    createdAt: new Date().toISOString(),
    status: 'todo'
  }
  
  tasks.value.push(newTask)
  saveTasks()
  resetForm()
  showAddModal.value = false
}

// 编辑任务
const editTask = (task) => {
  currentTask.value = task
  form.value = {...task}
  showEditModal.value = true
}

// 更新任务
const updateTask = () => {
  if (!form.value.title.trim()) return
  
  const index = tasks.value.findIndex(t => t.id === currentTask.value.id)
  if (index !== -1) {
    tasks.value[index] = {...form.value}
    saveTasks()
    resetForm()
    showEditModal.value = false
  }
}

// 删除任务
const deleteTask = (taskId) => {
  if (confirm('确定要删除这个任务吗？')) {
    tasks.value = tasks.value.filter(t => t.id !== taskId)
    saveTasks()
  }
}

// 拖拽结束事件
const onDragEnd = () => {
  saveTasks()
}

// 重置表单
const resetForm = () => {
  form.value = {
    title: '',
    description: '',
    priority: 'medium'
  }
  currentTask.value = null
}

// 组件挂载时加载数据
onMounted(() => {
  loadTasks()
})
</script>

<template>
  <div class="min-h-screen bg-gray-100 p-4 md:p-8">
    <div class="max-w-7xl mx-auto">
      <h1 class="text-2xl md:text-3xl font-bold text-gray-800 mb-6">任务管理看板</h1>
      
      <!-- 添加任务按钮 -->
      <button 
        @click="showAddModal = true"
        class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg mb-6 transition-colors"
      >
        + 添加新任务
      </button>
      
      <!-- 看板列 -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <!-- 待办列 -->
        <div class="bg-white rounded-lg shadow-md p-4">
          <h2 class="text-lg font-semibold text-gray-800 mb-4 flex items-center">
            <span class="w-3 h-3 bg-gray-400 rounded-full mr-2"></span>
            待办 ({{ groupedTasks.todo.length }})
          </h2>
          <draggable 
            v-model="groupedTasks.todo" 
            group="tasks" 
            @end="onDragEnd"
            :animation="200"
            ghost-class="ghost"
          >
            <template #item="{ element: task }">
              <div 
                class="bg-white border rounded-lg p-4 mb-3 shadow-sm hover:shadow-md transition-shadow cursor-move"
              >
                <div class="flex justify-between items-start mb-2">
                  <h3 class="font-semibold text-gray-800">{{ task.title }}</h3>
                  <span 
                    class="text-xs font-medium px-2 py-1 rounded-full border {{ getPriorityColor(task.priority) }}"
                  >
                    {{ task.priority === 'high' ? '高' : task.priority === 'medium' ? '中' : '低' }}
                  </span>
                </div>
                <p class="text-sm text-gray-600 mb-3">{{ task.description }}</p>
                <div class="text-xs text-gray-500 mb-3">
                  创建于: {{ formatDate(task.createdAt) }}
                </div>
                <div class="flex justify-end space-x-2">
                  <button 
                    @click="editTask(task)"
                    class="text-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 px-3 py-1 rounded transition-colors"
                  >
                    编辑
                  </button>
                  <button 
                    @click="deleteTask(task.id)"
                    class="text-sm bg-red-100 hover:bg-red-200 text-red-800 px-3 py-1 rounded transition-colors"
                  >
                    删除
                  </button>
                </div>
              </div>
            </template>
          </draggable>
        </div>
        
        <!-- 进行中列 -->
        <div class="bg-white rounded-lg shadow-md p-4">
          <h2 class="text-lg font-semibold text-gray-800 mb-4 flex items-center">
            <span class="w-3 h-3 bg-blue-400 rounded-full mr-2"></span>
            进行中 ({{ groupedTasks.doing.length }})
          </h2>
          <draggable 
            v-model="groupedTasks.doing" 
            group="tasks" 
            @end="onDragEnd"
            :animation="200"
            ghost-class="ghost"
          >
            <template #item="{ element: task }">
              <div 
                class="bg-white border rounded-lg p-4 mb-3 shadow-sm hover:shadow-md transition-shadow cursor-move"
              >
                <div class="flex justify-between items-start mb-2">
                  <h3 class="font-semibold text-gray-800">{{ task.title }}</h3>
                  <span 
                    class="text-xs font-medium px-2 py-1 rounded-full border {{ getPriorityColor(task.priority) }}"
                  >
                    {{ task.priority === 'high' ? '高' : task.priority === 'medium' ? '中' : '低' }}
                  </span>
                </div>
                <p class="text-sm text-gray-600 mb-3">{{ task.description }}</p>
                <div class="text-xs text-gray-500 mb-3">
                  创建于: {{ formatDate(task.createdAt) }}
                </div>
                <div class="flex justify-end space-x-2">
                  <button 
                    @click="editTask(task)"
                    class="text-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 px-3 py-1 rounded transition-colors"
                  >
                    编辑
                  </button>
                  <button 
                    @click="deleteTask(task.id)"
                    class="text-sm bg-red-100 hover:bg-red-200 text-red-800 px-3 py-1 rounded transition-colors"
                  >
                    删除
                  </button>
                </div>
              </div>
            </template>
          </draggable>
        </div>
        
        <!-- 已完成列 -->
        <div class="bg-white rounded-lg shadow-md p-4">
          <h2 class="text-lg font-semibold text-gray-800 mb-4 flex items-center">
            <span class="w-3 h-3 bg-green-400 rounded-full mr-2"></span>
            已完成 ({{ groupedTasks.done.length }})
          </h2>
          <draggable 
            v-model="groupedTasks.done" 
            group="tasks" 
            @end="onDragEnd"
            :animation="200"
            ghost-class="ghost"
          >
            <template #item="{ element: task }">
              <div 
                class="bg-white border rounded-lg p-4 mb-3 shadow-sm hover:shadow-md transition-shadow cursor-move"
              >
                <div class="flex justify-between items-start mb-2">
                  <h3 class="font-semibold text-gray-800 line-through">{{ task.title }}</h3>
                  <span 
                    class="text-xs font-medium px-2 py-1 rounded-full border {{ getPriorityColor(task.priority) }}"
                  >
                    {{ task.priority === 'high' ? '高' : task.priority === 'medium' ? '中' : '低' }}
                  </span>
                </div>
                <p class="text-sm text-gray-600 mb-3 line-through">{{ task.description }}</p>
                <div class="text-xs text-gray-500 mb-3">
                  创建于: {{ formatDate(task.createdAt) }}
                </div>
                <div class="flex justify-end space-x-2">
                  <button 
                    @click="editTask(task)"
                    class="text-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 px-3 py-1 rounded transition-colors"
                  >
                    编辑
                  </button>
                  <button 
                    @click="deleteTask(task.id)"
                    class="text-sm bg-red-100 hover:bg-red-200 text-red-800 px-3 py-1 rounded transition-colors"
                  >
                    删除
                  </button>
                </div>
              </div>
            </template>
          </draggable>
        </div>
      </div>
      
      <!-- 添加任务模态框 -->
      <div v-if="showAddModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white rounded-lg shadow-xl p-6 max-w-md w-full mx-4">
          <h2 class="text-xl font-bold text-gray-800 mb-4">添加新任务</h2>
          <form @submit.prevent="addTask">
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700 mb-1">标题</label>
              <input 
                v-model="form.title" 
                type="text" 
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="输入任务标题"
                required
              />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700 mb-1">描述</label>
              <textarea 
                v-model="form.description" 
                rows="3" 
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="输入任务描述"
              ></textarea>
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700 mb-1">优先级</label>
              <select 
                v-model="form.priority" 
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                <option value="high">高</option>
                <option value="medium">中</option>
                <option value="low">低</option>
              </select>
            </div>
            <div class="flex justify-end space-x-2">
              <button 
                @click="showAddModal = false; resetForm()"
                class="px-4 py-2 bg-gray-200 hover:bg-gray-300 text-gray-800 rounded-md transition-colors"
              >
                取消
              </button>
              <button 
                type="submit"
                class="px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-md transition-colors"
              >
                添加
              </button>
            </div>
          </form>
        </div>
      </div>
      
      <!-- 编辑任务模态框 -->
      <div v-if="showEditModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white rounded-lg shadow-xl p-6 max-w-md w-full mx-4">
          <h2 class="text-xl font-bold text-gray-800 mb-4">编辑任务</h2>
          <form @submit.prevent="updateTask">
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700 mb-1">标题</label>
              <input 
                v-model="form.title" 
                type="text" 
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="输入任务标题"
                required
              />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700 mb-1">描述</label>
              <textarea 
                v-model="form.description" 
                rows="3" 
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="输入任务描述"
              ></textarea>
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700 mb-1">优先级</label>
              <select 
                v-model="form.priority" 
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                <option value="high">高</option>
                <option value="medium">中</option>
                <option value="low">低</option>
              </select>
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700 mb-1">状态</label>
              <select 
                v-model="form.status" 
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                <option value="todo">待办</option>
                <option value="doing">进行中</option>
                <option value="done">已完成</option>
              </select>
            </div>
            <div class="flex justify-end space-x-2">
              <button 
                @click="showEditModal = false; resetForm()"
                class="px-4 py-2 bg-gray-200 hover:bg-gray-300 text-gray-800 rounded-md transition-colors"
              >
                取消
              </button>
              <button 
                type="submit"
                class="px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-md transition-colors"
              >
                保存
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ghost {
  opacity: 0.5;
  background-color: #e5e7eb;
  border: 2px dashed #9ca3af;
}
</style>

<template>
  <div class="min-h-screen flex items-center justify-center p-4 relative overflow-hidden bg-gray-100">
    
    <!-- Светлый градиентный фон -->
    <div class="absolute inset-0 bg-gradient-to-b from-blue-100/20 via-indigo-100/10 to-purple-100/10"></div>
    
    <!-- Источник света сверху (теперь мягкий) -->
    <div class="absolute top-0 left-1/2 transform -translate-x-1/2 w-[800px] h-[800px]">
      <div class="absolute inset-0 bg-gradient-to-b from-blue-200/30 via-transparent to-transparent rounded-full blur-3xl"></div>
      <div class="absolute top-0 left-1/2 transform -translate-x-1/2 w-96 h-96 bg-blue-100/20 rounded-full blur-2xl"></div>
    </div>
    
    <!-- Светлые акцентные сферы -->
    <div class="absolute top-1/4 left-1/4 w-64 h-64 bg-blue-200/20 rounded-full blur-2xl animate-pulse"></div>
    <div class="absolute bottom-1/3 right-1/4 w-48 h-48 bg-purple-200/20 rounded-full blur-2xl animate-pulse delay-1000"></div>
    <div class="absolute top-2/3 left-1/3 w-32 h-32 bg-cyan-200/20 rounded-full blur-2xl animate-pulse delay-500"></div>
    
    <!-- Главное стеклянное окно -->
    <div class="relative w-full max-w-md z-10">
      
      <!-- Стеклянное окно для светлого фона -->
      <div class="relative bg-gradient-to-b from-white/60 to-white/40 backdrop-blur-xl rounded-2xl border border-gray-300/30 shadow-2xl overflow-hidden">
        
        <!-- Градиентный свет сверху -->
        <div class="absolute top-0 left-0 right-0 h-1 bg-gradient-to-r from-transparent via-blue-300/40 to-transparent"></div>
        <div class="absolute top-0 left-1/2 transform -translate-x-1/2 w-48 h-1 bg-gradient-to-r from-transparent via-white/80 to-transparent blur-sm"></div>
        
        <!-- Тонкая светлая рамка по кругу -->
        <div class="absolute inset-0 rounded-2xl border border-white/40 pointer-events-none"></div>
        <div class="absolute inset-[1px] rounded-2xl border border-white/20 pointer-events-none"></div>
        
        <!-- Внутренняя тень для объема -->
        <div class="absolute inset-0 rounded-2xl shadow-inner shadow-gray-400/10"></div>
        
        <!-- Контент -->
        <div class="relative p-8">
          
          <!-- Заголовок -->
          <div class="text-center mb-8">
            <h1 class="text-3xl font-bold text-gray-800 mb-2">
              Добро пожаловать
            </h1>
            <p class="text-gray-600">
              <!-- Авторизация -->
               <br>
               <br>
            </p>
          </div>

          <!-- Поле Логин -->
          <div class="mb-6">
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Логин
            </label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 12a4 4 0 10-8 0 4 4 0 008 0zm0 0v1.5a2.5 2.5 0 005 0V12a9 9 0 10-9 9m4.5-1.206a8.959 8.959 0 01-4.5 1.207" />
                </svg>
              </div>
              <input
                v-model="login"
                type="text"
                placeholder="Введите ваш логин"
                class="pl-10 w-full px-4 py-3 bg-white/80 border border-gray-300/50 rounded-lg text-gray-800 placeholder-gray-500 focus:ring-2 focus:ring-blue-500/50 focus:border-blue-500/50 outline-none transition-all duration-300 backdrop-blur-sm"
              />
            </div>
          </div>

          <!-- Поле Пароль -->
          <div class="mb-8">
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Пароль
            </label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                </svg>
              </div>
              <input
                v-model="password"
                @keyup.enter="handleLogin"
                :type="showPassword ? 'text' : 'password'"
                placeholder="Введите ваш пароль"
                class="pl-10 pr-12 w-full px-4 py-3 bg-white/80 border border-gray-300/50 rounded-lg text-gray-800 placeholder-gray-500 focus:ring-2 focus:ring-blue-500/50 focus:border-blue-500/50 outline-none transition-all duration-300 backdrop-blur-sm"
              />
              <!-- Кнопка показать/скрыть пароль -->
              <button
                type="button"
                @click="showPassword = !showPassword"
                class="absolute inset-y-0 right-0 pr-3 flex items-center text-gray-500 hover:text-gray-700 transition-colors duration-200"
              >
                <svg v-if="showPassword" class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.878 9.878L6.59 6.59m7.532 7.532l3.29 3.29M3 3l3.59 3.59m0 0A9.953 9.953 0 0112 5c4.478 0 8.268 2.943 9.543 7a10.025 10.025 0 01-4.132 5.411m0 0L21 21" />
                </svg>
                <svg v-else class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                </svg>
              </button>
            </div>
          </div>

          <!-- Кнопка Войти -->
          <div class="mb-6">
            <button
              @click="handleLogin"
              :disabled="!login || !password"
              class="w-full py-3.5 px-4 bg-gradient-to-r from-blue-600 to-blue-700 hover:from-blue-700 hover:to-blue-800 text-white font-medium rounded-lg transition-all duration-300 transform hover:scale-[1.02] active:scale-[0.98] disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none shadow-lg hover:shadow-xl"
            >
              Войти
            </button>
          </div>

          <!-- Сообщение об ошибке -->
          <div v-if="errorMessage" class="mb-6 p-3 bg-red-100 border border-red-300 rounded-lg">
            <p class="text-red-700 text-sm text-center">{{ errorMessage }}</p>
          </div>

          <!-- Текст снизу -->
          <div class="mt-8 pt-6 border-t border-gray-300/30 text-center">
            <p class="text-gray-500 text-sm">
              Created by INDY
            </p>
          </div>
        </div>
      </div>
      
      <!-- Отражение/свечение под окном -->
      <div class="absolute -bottom-4 left-1/2 transform -translate-x-1/2 w-11/12 h-4 bg-blue-300/20 blur-lg rounded-full"></div>
    </div>
    
    <!-- Дополнительный глубокий фон -->
    <div class="absolute bottom-0 left-0 right-0 h-1/3 bg-gradient-to-t from-gray-300/20 to-transparent"></div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const login = ref('')
const password = ref('')
const showPassword = ref(false)
const errorMessage = ref('')

const handleLogin = () => {
  errorMessage.value = ''
  
  if (!login.value.trim()) {
    errorMessage.value = 'Пожалуйста, введите логин'
    return
  }
  
  if (!password.value) {
    errorMessage.value = 'Пожалуйста, введите пароль'
    return
  }
  
  console.log('Логин:', login.value)
  console.log('Пароль:', password.value)
  alert(`Добро пожаловать, ${login.value}!`)
}
</script>

<style scoped>
/* Анимация плавного появления */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Анимация мерцания пузырьков */
@keyframes float {
  0%, 100% {
    transform: translateY(0) translateX(0);
  }
  25% {
    transform: translateY(-10px) translateX(5px);
  }
  50% {
    transform: translateY(-5px) translateX(-5px);
  }
  75% {
    transform: translateY(-15px) translateX(3px);
  }
}

/* Применение анимаций */
.animate-pulse {
  animation: float 8s ease-in-out infinite;
}

.relative.z-10 {
  animation: fadeIn 0.8s ease-out;
}

/* Светлый градиент */
.bg-gray-100 {
  background: radial-gradient(ellipse at top, #f8fafc 0%, #9e9e9e 100%);
}

/* Стилизация скроллбара */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: rgba(0, 0, 0, 0.05);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb {
  background: rgba(0, 0, 0, 0.2);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(0, 0, 0, 0.3);
}

/* Анимация кнопки */
@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.9;
  }
}

button:not(:disabled):hover {
  animation: pulse 2s infinite;
}
</style>
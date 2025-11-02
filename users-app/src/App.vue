<script setup lang="ts">
// Імпортуємо ref для стану та computed для відфільтрованого списку
import { ref, computed } from 'vue'
// Імпортуємо наш компонент картки
import UserCard from './components/UserCard.vue'
// Імпортуємо інтерфейс User
import type { User } from './types/User'

// 1. Стан для фільтрації
// 'all' - показати всіх, 'male' - чоловіків, 'female' - жінок
const activeFilter = ref<'all' | 'male' | 'female'>('all')

// 2. Список з 10 юзерів
const allUsers = ref<User[]>([
  // Для фото використаємо сервіс-заглушку placehold.co
  {
    id: 1,
    firstName: 'Анна',
    lastName: 'Коваленко',
    gender: 'female',
    age: 28,
    position: 'Frontend Developer',
    photo: 'https://placehold.co/100x100/f5a6a6/333?text=AК',
    hobbies: ['Читання', 'Йога', 'Подорожі']
  },
  {
    id: 2,
    firstName: 'Максим',
    lastName: 'Петренко',
    gender: 'male',
    age: 32,
    position: 'Backend Developer',
    photo: 'https://placehold.co/100x100/a6cbf5/333?text=МП',
    hobbies: ['Футбол', 'Програмування']
  },
  {
    id: 3,
    firstName: 'Олена',
    lastName: 'Іванова',
    gender: 'female',
    age: 17, // (Вік < 18 для перевірки v-if)
    position: 'Intern',
    photo: 'https://placehold.co/100x100/f5e9a6/333?text=ОІ',
    hobbies: ['Малювання']
  },
  {
    id: 4,
    firstName: 'Сергій',
    lastName: 'Мельник',
    gender: 'male',
    age: 45,
    position: 'Project Manager',
    photo: 'https://placehold.co/100x100/a6f5b9/333?text=СМ',
    hobbies: ['Рибалка', 'Автомобілі']
  },
  {
    id: 5,
    firstName: 'Ірина',
    lastName: 'Шевченко',
    gender: 'female',
    age: 25,
    position: 'UI/UX Designer',
    photo: 'https://placehold.co/100x100/e9a6f5/333?text=ІШ',
    hobbies: ['Фотографія', 'Дизайн']
  },
  {
    id: 6,
    firstName: 'Олег',
    lastName: 'Василенко',
    gender: 'male',
    age: 29,
    position: 'Frontend Developer',
    photo: 'https://placehold.co/100x100/a6f5f5/333?text=ОВ',
    hobbies: ['Велоспорт', 'Ігри']
  },
  {
    id: 7,
    firstName: 'Юлія',
    lastName: 'Бойко',
    gender: 'female',
    age: 31,
    position: 'QA Engineer',
    photo: 'https://placehold.co/100x100/f5a6c4/333?text=ЮБ',
    hobbies: ['Танці', 'Кулінарія']
  },
  {
    id: 8,
    firstName: 'Володимир',
    lastName: 'Лисенко',
    gender: 'male',
    age: 16, // (Вік < 18)
    position: 'Student',
    photo: 'https://placehold.co/100x100/c4f5a6/333?text=ВЛ',
    hobbies: ['Скейтбординг']
  },
  {
    id: 9,
    firstName: 'Наталія',
    lastName: 'Романенко',
    gender: 'female',
    age: 38,
    position: 'Team Lead',
    photo: 'https://placehold.co/100x100/f5cda6/333?text=НР',
    hobbies: ['Шахи', 'Театр']
  },
  {
    id: 10,
    firstName: 'Андрій',
    lastName: 'Кравчук',
    gender: 'male',
    age: 40,
    position: 'DevOps',
    photo: 'https://placehold.co/100x100/a6b1f5/333?text=АК',
    hobbies: ['Походи', 'Музика']
  }
])

// 3. Обчислювана властивість (computed) для фільтрації списку
const filteredUsers = computed(() => {
  if (activeFilter.value === 'all') {
    return allUsers.value
  }
  return allUsers.value.filter((user) => user.gender === activeFilter.value)
})

// 4. Функція для зміни фільтра
const setFilter = (filter: 'all' | 'male' | 'female') => {
  activeFilter.value = filter
}
</script>

<template>
  <header>
    <h1>Список користувачів</h1>
    <div class="toolbar">
      <button @click="setFilter('all')" :class="{ active: activeFilter === 'all' }">
        Всі
      </button>
      <button @click="setFilter('male')" :class="{ active: activeFilter === 'male' }">
        Чоловіки (male)
      </button>
      <button @click="setFilter('female')" :class="{ active: activeFilter === 'female' }">
        Жінки (female)
      </button>
    </div>
  </header>

  <main>
    <div v-if="filteredUsers.length > 0" class="user-list">
      <UserCard v-for="user in filteredUsers" :key="user.id" :user="user" />
    </div>

    <div v-else class="empty-list">
      <p>Список юзерів пустий</p>
    </div>
  </main>
</template>

<style scoped>
/* 9. Стилі для App.vue */
header {
  text-align: center;
  padding: 20px;
  border-bottom: 2px solid #eee;
}

.toolbar {
  margin-top: 20px;
  display: flex;
  justify-content: center;
  gap: 10px;
}

.toolbar button {
  padding: 10px 20px;
  font-size: 16px;
  border: 1px solid #42b883;
  background-color: #fff;
  color: #42b883;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.toolbar button:hover {
  background-color: #f0f0f0;
}

/* Стиль для активної кнопки фільтра */
.toolbar button.active {
  background-color: #42b883;
  color: #fff;
}

/* Стилізуємо список (опціонально, можна використати grid) */
.user-list {
  display: grid;
  /* Адаптивна сітка: колонки по 400px, але не більше 100% ширини */
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 10px;
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.empty-list {
  text-align: center;
  margin-top: 50px;
  font-size: 1.2rem;
  color: #888;
}

/* Очищення глобальних стилів, які йдуть з проєктом (необов'язково) */
/* Можна також видалити вміст src/assets/main.css */
main {
  padding: 1rem;
}
</style>

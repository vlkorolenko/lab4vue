<script setup lang="ts">
// Імпортуємо defineProps для отримання даних та computed для динамічних класів
import { defineProps, computed } from 'vue'
// Імпортуємо наш новий тип
import type { User } from '@/types/User'

// 1. Отримуємо 'user' як prop. TypeScript перевірить, чи він відповідає інтерфейсу User
const props = defineProps<{
  user: User
}>()

// 2. Прив’язка стилів: створюємо обчислювану властивість для умовного фарбування
// Наприклад, 'молоді' (< 30) будуть зеленими, 'старші' (>= 30) - синіми
const cardAgeClass = computed(() => {
  return props.user.age < 30 ? 'user-card--young' : 'user-card--mature'
})
</script>

<template>
  <div class="user-card" :class="cardAgeClass">
    <img :src="props.user.photo" :alt="`${props.user.firstName} ${props.user.lastName}`" class="user-photo" />
    <div class="user-info">
      <h3>{{ props.user.firstName }} {{ props.user.lastName }}</h3>
      <p><strong>Посада:</strong> {{ props.user.position }}</p>
      <p><strong>Стать:</strong> {{ props.user.gender }}</p>

      <p v-if="props.user.age > 18">
        <strong>Вік:</strong> {{ props.user.age }}
      </p>
      <p v-else>
        <strong>Вік:</strong> (Приховано, менше 18)
      </p>

      <div class="hobbies" v-if="props.user.hobbies.length > 0">
        <strong>Хобі:</strong>
        <ul>
          <li v-for="hobby in props.user.hobbies" :key="hobby">
            {{ hobby }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 6. Додаємо стилі для картки користувача */
.user-card {
  border: 1px solid #ccc;
  border-radius: 12px;
  padding: 16px;
  margin: 10px;
  display: flex;
  align-items: center;
  gap: 20px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  background-color: #f9f9f9;
}

/* 7. Стилі для умовного фарбування */
.user-card--young {
  /* Зеленуватий відтінок для "молодих" */
  border-left: 10px solid #42b883;
}

.user-card--mature {
  /* Синюватий відтінок для "старших" */
  border-left: 10px solid #3474a4;
}

.user-photo {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid #eee;
}

.user-info h3 {
  margin: 0 0 10px;
  color: #333;
}

.user-info p {
  margin: 5px 0;
}

.hobbies {
  margin-top: 10px;
}

.hobbies ul {
  padding-left: 20px;
  margin: 5px 0 0;
}
</style>

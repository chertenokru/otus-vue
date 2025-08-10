<script setup lang="ts">
import { ref } from 'vue'

type User = {
  name: string
  email: string
  age: number
}
const userList = ref<User[]>([
  { name: 'Иванов', email: 'ivanov@mail.ru', age: 15 },
  { name: 'Петров', email: 'petrov@mail.ru', age: 25 },
  { name: 'Сидоров', email: 'sidorov@mail.ru', age: 35 },
])
const isShowAdvInfo = ref(false)
const isShowList = ref(true)
const selectColor = ref('#ff0000')
</script>

<template>
  <button class="right_button" @click="isShowList = !isShowList">
    {{ isShowList ? 'Скрыть список' : 'Показать список' }}
  </button>
  <div v-show="isShowList">
    <div class="options">
      <label for="isShowAdvInfo">Показать дополнительную информацию</label>
      <input id="isShowAdvInfo" type="checkbox" v-model="isShowAdvInfo" />
    </div>
    <div class="options">
      <label for="selectColor">Подсветка фамилии</label>
      <input id="selectColor" type="color" v-model="selectColor" />
    </div>
    <ul>
      <li v-for="user in userList" :key="user.name">
        <p class="name">
          {{ user.name }}
        </p>
        <p v-show="isShowAdvInfo">емайл: {{ user.email }} возраст: {{ user.age }}</p>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.right_button {
  display: block;
  margin-left: auto;
  margin-right: 20px;
}
.options {
  text-align: end;
  width: 100%;
}
div {
  padding: 16px;
}
ul {
  margin: 16px 0 0 0;
}
li {
  margin: 12px 0;
}
li p {
  margin: 4px 0;
}

.name:hover {
  color: v-bind(selectColor);
}
label {
  margin-right: 12px;
}
</style>

<script setup>
import { ref } from 'vue';
import TodoItem from './components/TodoItem.vue';
import Counter from './components/Counter.vue';

const todos = ref([
  { id: 1, text: 'Нажми крест и закрой' },
  { id: 2, text: 'Еще раз нажми и закрой'},
  { id: 3, text: 'Ты знаешь что делать' }
])

const removeTodo = (i) => {
  todos.value.splice(i, 1)
}

const totalCount = ref(0)
</script>

<template>

  <div class="todo-list-container">
    <p v-if="todos.length > 0" class="todo-list">
      <TodoItem 
        v-for="(todo, i) in todos" 
        :key="todo.id" 
        :text="todo.text" 
        @remove="removeTodo(i)" 
      />
    </p>
  </div>

  <div>
    <h2>счётчик</h2>
    <Counter 
      :count="totalCount" 
      @increment="totalCount++" 
      @decrement="totalCount--" 
    />
  </div>
</template>
<style scoped>

</style>

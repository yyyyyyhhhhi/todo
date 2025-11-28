<template>
  <div class="todo-container">
    <div class="header">
      <h1>本周待办事项</h1>
    </div>

    <div class="todo-list">
      <div 
        v-for="(todo, index) in todos" 
        :key="index" 
        class="todo-item"
      >
        <span class="todo-text">{{ todo.text }}</span>
        <button @click="deleteTodo(index)" class="delete-btn">删除</button>
      </div>
      
      <div v-if="todos.length === 0" class="empty-state">
        <p>暂无待办事项</p>
      </div>
    </div>
    
    <div class="input-section">
      <input 
        type="text" 
        v-model="newTodo" 
        @keyup.enter="addTodo"
        placeholder="请输入待办事项..."
        class="todo-input"
      >
      <button @click="addTodo" class="add-btn">添加</button>
    </div>
    
    
    <button @click="clearAll" class="clear-all" :disabled="todos.length === 0">
      清空所有
    </button>
  </div>
</template>

<script>
export default {
  name: 'TodoList',
  data() {
    return {
      newTodo: '',
      todos: []
    }
  },
  mounted() {
    // 从本地存储加载待办事项
    const savedTodos = localStorage.getItem('todos')
    if (savedTodos) {
      this.todos = JSON.parse(savedTodos)
    }
  },
  methods: {
    addTodo() {
      if (this.newTodo.trim() === '') {
        alert('请输入待办事项！')
        return
      }
      
      this.todos.push({
        text: this.newTodo.trim(),
        completed: false
      })
      
      this.newTodo = ''
      this.saveToLocalStorage()
    },
    
    deleteTodo(index) {
      this.todos.splice(index, 1)
      this.saveToLocalStorage()
    },
    
    clearAll() {
      if (this.todos.length === 0) {
        alert('没有可清空的待办事项！')
        return
      }
      
      if (confirm('确定要清空所有待办事项吗？')) {
        this.todos = []
        this.saveToLocalStorage()
      }
    },
    
    saveToLocalStorage() {
      localStorage.setItem('todos', JSON.stringify(this.todos))
    }
  }
}
</script>

<style scoped>
.todo-container {
  width: 100%;
  min-width: 600px;
  max-height:500px;
  background-color: #f9f9f9;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  border-radius:4px;
}

.header {
  background: linear-gradient(135deg, #f9f9f9 100%);
  color: #333;
  padding: 25px;
  text-align: center;
}

.input-section {
  padding: 20px;
  display: flex;
  border-radius:4px;
}


.todo-list {
  padding: 10px 20px;
  max-height: 400px;
  border-radius:4px;
  overflow-y: auto;
}

.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  margin: 10px 0;
  border-radius:4px;
  background-color: #ccc;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
  transition: transform 0.3s, opacity 0.3s;
}

.todo-item:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
}

.todo-text {
  font-size: 16px;
  color: #333;
}

.delete-btn {
  background-color: #ff4757;
  color: white;
  border: none;
  border-radius:4px;
  padding: 6px 12px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.delete-btn:hover {
  background-color: #ff3742;
}

.clear-all {
  display: block;
  width: 100px;
  margin: 20px auto;
  padding: 8px;
  border-radius:4px;
  background-color: #ff6b6b;
  color: white;
  border: none;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s, transform 0.2s;
}

.clear-all:hover:not(:disabled) {
  background-color: #ff5252;
  transform: translateY(-2px);
}

.clear-all:disabled {
  background-color: #888;
  cursor: not-allowed;
  transform: none;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #888;
}

.empty-state p {
  margin-top: 10px;
  font-size: 16px;
}

@media (max-width: 480px) {
  .header {
    padding: 20px;
  }
  
  .input-section {
    flex-direction: column;
  }
  
  .add-btn {
    margin: 10px 0 0 0;
    width: 100%;
  }
}
.todo-input {
  flex: 1;
  padding: 12px 15px;
  border: 1px solid #2575fc;
  font-size: 16px;
  outline: none;
  border-radius:4px;
  transition: border-color 0.3s;
}

.todo-input:focus {
  border-color: #2575fc;
}

.add-btn {
  background: linear-gradient(135deg, #2575fc);
  color: white;
  border: none;
  padding: 12px 20px;
  margin-left: 10px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 600;
  border-radius:4px;
  transition: transform 0.2s, box-shadow 0.2s;
}

.add-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(106, 17, 203, 0.3);
}

</style>
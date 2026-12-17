<script setup>
import { ref, computed, onMounted, onBeforeMount, onUnmounted, onBeforeUnmount, watch } from 'vue';

// declarative rendering
const number = ref(0);

// Attributes Bindings
const className = ref('my-class');
const type = ref('text');
const placeholder = ref('Enter text here');

// Form Bindings / two-way data binding
const name = ref('');

// Event Listener
const handleClick = () => {
    number.value++;
    name.value = 'Name updated!';
};

// Conditional Rendering
const isVisible = ref(false);

const toggleVisibility = () => {
    isVisible.value = !isVisible.value;
};

// List Rendering
const items = ref(['Item', 'Item', 'Item', 'Item']);

const todos = ref([
    { id: 1, title: 'Learn Vue.js', category: 'work', completed: true },
    { id: 2, title: 'Build a project', category: 'school', completed: true },
    { id: 3, title: 'Deploy the app', category: 'work', completed: false }
]);

// Computed Properties
const completedTodos = computed(() => {
    return todos.value.filter((todoItem) => todoItem.completed);
});

const handleAddItem = () => {
    items.value.push(name.value);
    name.value = '';
};

const handleRemove = (index) => {
    items.value.splice(index, 1);
};

watch(name, (newValue, oldValue) => {
    console.log(newValue);
});

</script>

<template>
    <input
        v-model="name"
        :class="className"
        :type="type"
        :placeholder="placeholder"
    />
    <br>
    <button @click="handleClick">Count: {{ number }}</button>

    <p v-if="isVisible" class="bg-blue-200">
        Visible
    </p>
    <br>
    <button @click="toggleVisibility">Toogle</button>
    <br>

    <ul>
        <li v-for="(todo, index) in todos" :key="index">
            <span>{{ todo.title }} - {{ todo.category }}</span>
            <button @click="handleRemove(index)">Remove</button>
        </li>
    </ul>
    <p>Completed Todos: {{ completedTodos.length }}</p>

    <button @click="handleAddItem">Add item</button>

</template>


<script setup>
import { ref} from 'vue';

</script>
<template>
    
</template>
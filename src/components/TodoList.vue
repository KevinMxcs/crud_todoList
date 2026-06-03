
<script setup lang="ts">

import { ref, computed, onMounted } from 'vue'
import type { Ref } from 'vue'
import ListItem from './ListItem.vue'


// Definimos un tipo para los items de la lista
type Item = {
  title: string
  checked?: boolean
}
//Funcion para manejar el almacenamiento en LocalStorage con los cambios aplicados
const updateItem = (item: Item): void => {
  const updatedItem = findItemInList(item)
  if (updatedItem) {
    toggleItemChecked(updatedItem)
    setToStorage(storageItems.value) // Guarda automáticamente los cambios en LocalStorage
  }
}

onMounted(() => {
  if (storageItems.value.length === 0) {
    // Lógica de inicialización
    const defaultItems: Item[] = [ ]
    storageItems.value = getFromStorage().length > 0 ? getFromStorage() : defaultItems
  }
})

//Elaboramos una función para alternar el estado de "checked" de un item
const findItemInList = (item: Item): Item | undefined => {
  return storageItems.value.find((itemInList: Item) => itemInList.title === item.title)
}

const toggleItemChecked = (item: Item): void => {
  item.checked = !item.checked 
}
//Propiedad que usa computed para ordenar y guardar los itemsen orden
const sortedList = computed(() => {
  return [...storageItems.value].sort((a, b) => (a.checked ? 1 : 0) - (b.checked ? 1 : 0))
})
//propiedad reactiva para almacenar los items de la lista, con tipado seguro de TypeScript
const storageItems: Ref<Item[]> = ref([])

//funciones que se usan para localStorage, para guardar y recuperar los items de la lista
const setToStorage = (items: Item[]): void => {
  localStorage.setItem('list-items', JSON.stringify(items))
}

const getFromStorage = (): Item[] => {
  const stored = localStorage.getItem('list-items')
  return stored ? JSON.parse(stored) : []
}

const initListItems = (): void => {
  if (storageItems.value?.length === 0) {
    const listItems: Item[] = [
      { title: 'Crear una app de lista de tareas', checked: true },
      { title: 'Aprender la Composition API en Vue 3', checked: false },
      { title: 'Dominar el tipado estricto con TypeScript', checked: false },
      { title: 'Instalar Vue DevTools para inspeccionar componentes', checked: false },
      { title: 'Publicar mi increíble proyecto', checked: false }
    ]
    setToStorage(listItems)
    storageItems.value = listItems
  }
}
</script>

<template>
<header >
    <h1 class="icon" aria-hidden="true">
    </h1>
    <p >
      Construyendo Aplicaciones Web Reales con Vue.js 3 & TypeScript
    </p>
  </header>

  <ul class="todo-list">
    <li v-for="(item, key) in sortedList" :key="key">
      <ListItem :is-checked="item.checked" @click.prevent="updateItem(item)">
        {{ item.title }}
      </ListItem>
    </li>
  </ul>
</template>
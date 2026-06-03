<script lang="ts" setup>
// Importamos los componentes hijos que hemos creado
import AppHeader from './components/AppHeader.vue'
import TodoList from './components/TodoList.vue'
</script>

<template>
  <div id="app">
    <AppHeader />
    
    <main>
      <TodoList />
    </main>
  </div>
</template>

<style>
/* Estilos globales (opcionales) */
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #f3f4f6; /* Un tono gris muy claro para el fondo de la app */
  color: #1f2937;
}
</style>
<script lang="ts" setup>

// Mantenemos el tipado estricto y seguro de TypeScript
withDefaults(
  defineProps<{
    isChecked?: boolean
  }>(),
  {
    isChecked: false
  }
)
</script>

<template>
  <label :class="{ 'is-checked': isChecked }">
    <input 
      type="checkbox" 
      :checked="isChecked" 
    />
    <span>
      <slot />
    </span>
  </label>
</template>

<style scoped>

label {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  margin: 6px 0;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  cursor: pointer;
  user-select: none;
  transition: all 0.2s ease;
}


label:hover {
  background-color: #f9fafb;
}

input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

span {
  font-size: 14px;
  font-weight: 500;
  color: #374151;
}


.is-checked {
  opacity: 0.6;                     /* Difumina el elemento */
  background-color: #f9fafb;        /* Cambia el fondo a un tono grisáceo */
  text-decoration: line-through;    /* Tacha el texto */
  color: #9ca3af;                   /* Aclara el color de la fuente */
}
</style>
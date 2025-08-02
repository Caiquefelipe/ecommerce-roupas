<script setup lang="ts">

defineProps({
  texto: {type: String, required: true},
  ativa: Boolean

  
})
</script>

<template>

<span class="tag" :class="{ativa:ativa}">
consy
  {{ texto }}
</span> 

</template>

<style scoped>

.tag.ativa{
  display: inline-block;
  border-radius: 0.5rem;
  min-width: 4.25rem;
  padding: 0.5rem;
  text-align: center;
    transition: 0.2s;

}

.tag.ativa {
color: var(--creme, #FFFAF3);
  background: var(--coral, #F0633C);
  font-weight: 700;
}

</style>
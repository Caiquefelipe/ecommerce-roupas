<script setup lang="ts">
  import { obterCategorias } from '@/http/index.ts';
  import type { ICategoria } from '@/interfaces/ICategoria';
  import { onMounted, ref } from 'vue';
  import CardCategoria from './CardCategoria.vue';

const categorias = ref<ICategoria[]>([]);

  onMounted(async () => {
    try {
      categorias.value = await obterCategorias()
    } catch (error) {
      console.error(error)
    }
  })
  
</script>

<template>
   <section class="selecionar-ingredientes">
      <h1 class="cabecalho titulo-ingredientes">Ingredientes</h1>  
      <p class="paragrafo-lg instrucoes">
            Selecione abaixo os ingredientes que deseja utilizar nesta receita.
      </p> 

      <ul class="categorias">
         <li v-for="categoria in categorias":key="categoria.nome">
            <CardCategoria :categoria="categoria"/>
         
         </li>
      </ul>
      <p class="paragrafo dica">
         Atenção: considere que voce tem em casa sal, pimenta e água.
      </p>
   </section>
   
</template>


<style scoped>
.selecionar-ingredientes {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.titulo-ingredientes {
  color: var(--verde-medio, #3D6D4A);
  display: block;
  margin-bottom: 1.5rem;
}

.instrucoes {
  margin-bottom: 2rem;
}

.categorias {
  margin-bottom: 1rem;
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.dica {
  align-self: flex-start;
  margin-bottom: 3.5rem;
}

@media only screen and (max-width: 767px) {
  .dica {
    margin-bottom: 2.5rem;
  }
}
</style>
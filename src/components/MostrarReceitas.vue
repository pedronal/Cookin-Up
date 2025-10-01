<script lang="ts">
import type IReceita from '@/interfaces/IReceita';
import type { PropType } from 'vue';
import BotaoPrincipal from './botaoPrincipal.vue';
import { obterReceitas } from '@/http/index';
import CardReceita from './CardReceita.vue';

export default {
    data() {
        return {
            receitas: [] as IReceita[],
            todasReceitas: [] as IReceita[]
        }
    },
    async created() {
        this.todasReceitas = await obterReceitas()

        this.receitas = this.todasReceitas.filter(receita => 
            receita.ingredientes.every((ingrediente: string) => 
                this.ingredientes.includes(ingrediente)
            )
        );
    },
    props: {
        ingredientes: { type: Array as PropType<string[]>, required: true}
    },
    components: { BotaoPrincipal, CardReceita },
    emits: ['editarLista']
}
</script>

<template>
    <section class="mostrar-receitas">
        <h1 class="cabecalho titulo-receitas">Receitas</h1>
        
        <p class="paragrafos resultados">Resultados encontrados: {{ receitas.length }}</p>
        
        <div v-if="receitas.length" class="receitas-wrapper">
            <p class="paragrafo-lg instrucoes">Veja as opções de receitas que encontramos com os ingredientes que você tem por aí!</p>

            <ul class="receitas">
                <li v-for="receita in receitas" :key="receita.nome">
                    <CardReceita 
                    :receita="receita" 
                    />
                </li>
            </ul>
        </div>

        <div v-else class="sem-resultados">
            <p class="paragrafo-lg receitas-nao-encontradas__info">Ops, não encontramos resultados para sua combinação. Vamos tentar de novo?</p>
            <img src="../assets/images/sem-receitas.png" alt="" class="imagens">
        </div>

        <BotaoPrincipal texto="Editar lista" @click="$emit('editarLista')"/>
    </section>
</template>

<style scoped>
.mostrar-receitas {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.titulo-receitas {
  color: var(--verde-medio, #3D6D4A);
  margin-bottom: 1.5rem;
}

.resultados {
  color: var(--verde-medio, #3D6D4A);
  margin-bottom: 0.5rem;
}

.receitas-wrapper {
  margin-bottom: 3.5rem;
}

.informacoes {
  margin-bottom: 2rem;
}

.receitas {
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.sem-resultados {
  margin-bottom: 2rem;
}

.receitas-nao-encontradas__info {
  margin-bottom: 0.5rem;
}

@media only screen and (max-width: 767px) {
  .receitas-wrapper {
    margin-bottom: 2rem;
  }
}
</style>

const receitasEncontradas = todasReceitas.filter(receita => 
        ingredientes.every(ingrediente => 
            receita.ingredientes.includes(ingrediente)
        )
    );
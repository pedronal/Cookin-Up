<script lang="ts">
</script>

<template>
    <footer class="rodape">
        <p class="paragrafo-sm">Desenvolvido por Pedro | 2025 - Projeto fictício sem fins comerciais.</p>
    </footer>
</template>

<style scoped>  
.rodape {
    padding: 1.5rem 7.5rem;
    background: var(--verde-escuro);

    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

@media only screen and (max-width: 1300px) {
  .rodape {
    padding: 1.5rem 3.75rem;
  }
}

@media only screen and (max-width: 767px) {
  .rodape {
    padding: 1.5rem;
  }
}
</style>
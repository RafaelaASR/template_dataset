<script setup>
import { ref } from 'vue'
import Input from './Input.vue'
import Results from './Results.vue'

const resultado = ref(null)
const isLoading = ref(false)
const info = ref(false)
const sidebarAberta = ref(true)
</script>

<template>
    <div class="analyzer-content d-flex w-100">
        <div class="painel-input" :class="{ fechado: !sidebarAberta }">
            <Input
                v-model:aberto="sidebarAberta"
                @update:result="resultado = $event"
                @update:loading="isLoading = $event"
            />
        </div>

        <div class="painel-results">
            <div class="barra-topo">
                <VBtn
                    variant="text"
                    size="small"
                    class="btn-sobre"
                    aria-label="Sobre o projeto"
                    title="Sobre o projeto"
                    @click="info = true"
                >
                    <VIcon size="22">mdi-information-outline</VIcon>
                </VBtn>
            </div>

            <div class="area-results">
                <Results
                    :resultado="resultado"
                    :is-loading="isLoading"
                    @update:loading="isLoading = $event"
                />
            </div>
        </div>

        <VDialog v-model="info" max-width="720">
            <VCard class="modal">
                <header class="modal-topo">
                    <span class="modal-nome">Sobre o projeto</span>
                </header>

                <div class="modal-corpo">
                   <h4>Trabalho acadêmico desenvolvido por alunos do 8º semestre de Sistemas de Informação da Universidade de Taubaté (UNITAU), em 2026, na disciplina de Mineração de dados, sob orientação do Prof. Dr. Luis Fernando de Almeida.</h4><br>
                    <p class="modal-intro">
                        <strong>Gerenciamento e desenvolvimento da interface:</strong> Rafaela de Abreu da Silva Rego
                    </p>
                    <div class="modal-destaque">  
                        <div class="tabela-scroll">
                            <table class="equipe">
                                <thead>
                                <tr><th>Algoritmo</th><th>Responsável</th></tr>
                                </thead>
                                <tbody>
                                <tr><td>Gradient Boosting</td><td>Rafaela de Abreu da Silva Rego</td></tr>
                                <tr><td>Random Forest</td><td>Bruno do Prado Correia da Silva</td></tr>
                                <tr><td>Kernel Ridge</td><td>Camila David Ribeiro</td></tr>
                                <tr><td>Ridge</td><td>Caio Henrique da Silva Santos</td></tr>
                                <tr><td>Lasso</td><td>Enzo Bitencourt Pedrosa</td></tr>
                                <tr><td>AdaBoost</td><td>Felipe da Silva Machado</td></tr>
                                <tr><td>Elastic Net </td><td>Felipe Vieira Monteiro</td></tr>
                                <tr><td>SVR</td><td>Filipe Zuim Rezende da Silva</td></tr>
                                <tr><td>Bagging</td><td>João Pedro Rocha Gomes</td></tr>
                                <tr><td>Extra Trees</td><td>Leonardo Yan Corrêa Cordeiro</td></tr>
                                <tr><td>Hist Gradient Boosting</td><td>Maria Renatha Nunes dos Santos</td></tr>
                                <tr><td>KNN</td><td>Paulo Vilalta Neto</td></tr>
                                <tr><td>Decision Tree</td><td>Pedro Ernesto Oliveira Pontes Nunes</td></tr>
                                <tr><td>Huber Regressor</td><td>Pedro Henrique Santos Silva</td></tr>
                                <tr><td>Regressão Linear</td><td>Pedro Nelson de Souza Altelino</td></tr>
                                <tr><td>Bayesian Ridge </td><td>Sávio Jenner Vianna Silva Renno</td></tr>
                                <tr><td>SGD Regressor </td><td>Vinícius de Oliveira Patricio Leite</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <div class="modal-lista">
                        <article v-for="item in itens" :key="item.titulo" class="item">
                            <div class="item-topo">
                                <span class="item-titulo">{{ item.titulo }}</span>
                                <span class="item-tag">{{ item.tag }}</span>
                            </div>
                            <p>{{ item.descricao }}</p>
                        </article>
                    </div>
                </div>

                <footer class="modal-rodape">
                    <VBtn variant="flat" color="#E0E0E0" height="46" @click="info = false">
                        Fechar
                    </VBtn>
                </footer>
            </VCard>
        </VDialog>
    </div>
</template>

<style scoped>
.analyzer-content {
    height: 100vh;
    overflow: hidden;
}

.painel-input {
    flex: 0 0 300px;
    min-width: 0;
    padding: 20px 12px;
    overflow-x: hidden;
    overflow-y: auto;
    scrollbar-gutter: stable;
    scrollbar-width: none;
    transition: flex-basis 0.2s ease;
}

.painel-input::-webkit-scrollbar {
    display: none;
}

.painel-input.fechado {
    flex-basis: 61px;
    overflow-y: hidden;
}

.painel-results {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
}

.barra-topo {
    display: flex;
    justify-content: flex-end;
    padding: 12px 16px;
}

.area-results {
    flex: 1;
    min-height: 0;
    overflow: auto;
}

.btn-sobre {
    color: #ffffff;
}

.btn-sobre:hover {
    background-color: #BB52F72A;
}

.btn-sobre :deep(.v-btn__prepend) {
    margin-inline-end: 12px;
}

.modal {
    --destaque: #3FA9A6;
    background: #fff;
    color: #0A0F29;
    border-radius: 16px !important;
}

.modal-topo,
.modal-rodape {
    display: flex;
    align-items: center;
    padding: 22px 17px;
}

.modal-topo {
    justify-content: space-between;
    border-bottom: 1px solid #E8E8E8;
}

.modal-rodape {
    justify-content: flex-end;
    border-top: 1px solid #E8E8E8;
}

.modal-nome {
    font-size: 1.15rem;
    font-weight: 700;
}

.modal-selo {
    padding: 6px 16px;
    border: 1px solid #BFE6D6;
    border-radius: 999px;
    background: #EAF8F2;
    color: #1B8A6B;
    font-size: 0.9rem;
    font-weight: 700;
}

.modal-corpo {
    padding: 21px;
    overflow: hidden;       /* o corpo do modal não rola */
}

.modal-destaque {
    display: flex;
    justify-content: center;
    margin-top: 24px;
}

.tabela-scroll {
    width: 100%;
    max-height: 40vh;
    overflow-y: auto;
}

.equipe th {
    position: sticky;       /* cabeçalho fixo durante a rolagem */
    top: 0;
    z-index: 1;
    color: #0A0F29;
    background: #F5F7FA;
}

.equipe {
    width: 100%;
    border-collapse: collapse;
}

.equipe th,
.equipe td {
    width: 50%;
    padding: 8px 16px;
    text-align: center;
    border-bottom: 1px solid #E8E8E8;
}

.equipe th {
    color: #0A0F29;
    background: #F5F7FA;
}

.modal-destaque {
    margin-top: 24px;
}

.modal-icone {
    display: grid;
    place-items: center;
    flex-shrink: 0;
    width: 58px;
    height: 58px;
    border-radius: 50%;
    background: #EAF8F2;
    color: var(--destaque);
}

.modal-destaque h2 {
    font-size: 1.75rem;
    line-height: 1.3;
}

.modal-destaque p {
    color: #5F749C;
}

.modal-lista {
    display: flex;
    flex-direction: column;
    gap: 16px;
    max-height: 200px;
    overflow-y: auto;
    padding-right: 12px;
}

.item {
    flex-shrink: 0;
    padding: 16px;
    border: 1px solid var(--destaque);
    border-left-width: 5px;
    border-radius: 6px;
}

.item-topo {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 10px;
}

.item-titulo {
    color: var(--destaque);
    font-size: 1.1rem;
}

.item-tag {
    padding: 3px 12px;
    border-radius: 999px;
    background: #E8F4F4;
    color: var(--destaque);
    font-size: 0.8rem;
}

.item p {
    color: #666;
}
</style>
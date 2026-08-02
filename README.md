# Analise_Algoritmos_Union_Find

Implementação e análise da estrutura de dados **Union‑Find (Disjoint Set)** em Java, com foco em complexidade e desempenho.

## Objetivo

Compreender diferentes implementações de Union‑Find e comparar a sua complexidade temporal e desempenho prático.

## Funcionalidades

- Implementações de:
  - Quick‑Find
  - Quick‑Union
  - Weighted Quick‑Union (com ou sem path compression, se aplicável)
- Operações básicas:
  - `union(p, q)` – junta dois conjuntos
  - `connected(p, q)` – verifica se dois elementos estão no mesmo conjunto
- Testes simples para comparar o número de operações e tempo de execução entre implementações

## Tecnologias

- Linguagem: Java
- Ferramentas: IntelliJ IDEA (ou outra IDE Java), Git, GitHub

## Como executar

1. Garante que tens o **Java 17** (ou versão compatível) instalado.
2. Clona o repositório:
   ```bash
   git clone https://github.com/Martim-Lopes/Analise_Algoritmos_Union_Find.git
   cd Analise_Algoritmos_Union_Find
   ```
3. Abre o projeto na tua IDE ou compila via terminal:
   ```bash
   javac src/...  # ajusta ao teu package/estrutura
   java ...       # classe principal
   ```
4. Executa os testes ou a classe `main` para ver comparações entre as diferentes implementações.

## O que aprendi

- Como a estrutura Union‑Find funciona internamente
- Impacto de otimizações (peso, path compression) na complexidade
- Prática de Java, Git e organização de projetos de algoritmos

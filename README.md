# PokéCards TCG

Site de cartas colecionáveis de Pokémon feito para o Projeto Integrador. Ele puxa os dados da PokéAPI e divide os Pokémon em 4 páginas: Fogo, Água, Terra e Planta.

## Requisitos

### Requisitos Funcionais (RF)
* **RF01:** Mostrar pelo menos 6 cartas de Pokémon em cada página de elemento usando a PokéAPI.
* **RF02:** Ter um menu no topo igual em todas as 6 páginas.
* **RF03:** Mostrar na carta: número (`#ID`), nome, foto, tipos, altura, peso e vida (`HP`).
* **RF04:** Mostrar "Carregando..." enquanto busca os dados.
* **RF05:** Mostrar uma mensagem de erro se a API falhar ou ficar sem internet.
* **RF06:** Ter uma página (`equipe.html`) com foto, nome, função e link do GitHub do desenvolvedor.

### Requisitos Não Funcionais (RNF)
* **RNF01:** Ser responsivo: 3 cartas por linha no PC, 2 no Tablet e 1 no Celular.
* **RNF02:** Usar tags semânticas do HTML5 (`<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`).
* **RNF03:** Buscar os 6 Pokémon ao mesmo tempo usando `Promise.all()`.
* **RNF04:** Cada página de elemento deve ter uma cor diferente.
* **RNF05:** Subir o código no GitHub usando branches e Pull Requests, sem mexer direto na `main`.

### Regras de Negócio (RN)
* **RN01:** Dividir altura e peso por 10 para mostrar em metros (m) e quilos (kg).
* **RN02:** Mostrar o nome dos Pokémon em letras MAIÚSCULAS.
* **RN03:** Pegar só os 6 primeiros Pokémon de cada elemento (`.slice(0, 6)`).
* **RN04:** Usar a imagem oficial (`official-artwork`) na carta.

## Como é a Página Inicial (`index.html`)

* **Topo:** Logo do site e menu com links para Início, Fogo, Água, Terra, Planta e Equipe.
* **Meio:** Texto explicando o site, botões para ir às páginas dos elementos e um resumo sobre a PokéAPI e as tecnologias usadas (HTML, CSS e JS).
* **Rodapé:** Nome do curso e créditos da PokéAPI.

## Equipe e Cronograma (Projeto Individual)

Projeto desenvolvido de forma individual, assumindo todas as etapas de planejamento, desenvolvimento e testes:

| Integrante | Papéis Assumidos | O que foi feito | Horas |
| :--- | :--- | :--- | :---: |
| Stéfan | Líder / PO / Documentador | Configuração do GitHub, Kanban, requisitos no README e Wireframe. | 6h |
| Stéfan | Dev Frontend (HTML/CSS) | Estrutura das 6 páginas, menu, responsividade e visual das cartas TCG. | 8h |
| Stéfan | Dev JavaScript & QA | Integração com a PokéAPI (`api.js`), testes no celular/PC e simulação de erros. | 6h |

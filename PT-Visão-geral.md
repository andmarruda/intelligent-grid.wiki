# Documentação do Intelligent Grid


O Intelligent Grid é uma grade de dados no estilo Excel para o navegador, escrita em TypeScript e apoiada no
[SorlaDB](https://sorladb.dev.br). As linhas ficam em uma coleção do SorlaDB, os filtros são compilados
para a linguagem de consulta do Sorla e um motor de fórmulas adiciona os cálculos do Excel por cima.

## Guias

| Página | O que aborda |
|---|---|
| [Primeiros passos](PT-Primeiros-passos) | Instalação, ES module / CommonJS / bundle para navegador, configuração do SorlaDB, a primeira grade |
| [React, Vue, Svelte e Angular](PT-React-Vue-Svelte-e-Angular) | Componentes prontos para cada framework, como mapeiam props, eventos e a instância |
| [Opções da grade](PT-Opções-da-grade) | Todas as opções do construtor |
| [Colunas](PT-Colunas) | Esquema de colunas, tipos, formatos, renderização, colunas ocultas |
| [Ordenação e filtros](PT-Ordenação-e-filtros) | Ordenação por várias colunas, menu AutoFiltro, modelo de filtros, busca |
| [Filtro avançado](PT-Filtro-avançado-construtor-de-consultas) | Construtor de consultas visual: AND / OR / NOT aninhados, JSON do find() do SorlaDB |
| [Edição e validação](PT-Edição-e-validação) | Editores, parsing, validação, hooks de alteração, teclado, área de transferência, editores personalizados |
| [Seleção](PT-Seleção) | Seleção de uma ou várias linhas, checkboxes, ações em massa |
| [Recursos de planilha](PT-Recursos-de-planilha) | Intervalos de células, alça de preenchimento, desfazer / refazer, localizar / substituir / ir para, comentários, remoção de duplicatas, atalhos |
| [Agrupamento e subtotais](PT-Agrupamento-e-subtotais) | Agrupar linhas por campos, recolher, subtotais por coluna |
| [Importação](PT-Importação) | Arquivos CSV, TSV e XLSX para dentro da grade |
| [Virtualização](PT-Virtualização-colunas-fixas-e-texto-com-quebra-de-linha) | Grandes volumes de dados, colunas fixas (congeladas), quebra de texto, altura das linhas |
| [Barra de navegação (navbar) e barra de status](PT-Barra-de-navegação-navbar-e-barra-de-status) | Botões embutidos, chips de filtro, itens personalizados |
| [Modo append (scroll infinito)](PT-Modo-append-scroll-infinito) | Carregando páginas de uma API via fetch ou WebSocket, consultas no servidor vs. locais |
| [Dados do servidor](PT-Dados-do-servidor) | Carregamento em blocos via Server-Sent Events, linhas enviadas pelo servidor |
| [Exportação](PT-Exportação) | CSV e XLSX, opções, fórmulas no Excel |
| [Rastreamento de alterações](PT-Rastreamento-de-alterações) | Linhas inseridas/atualizadas/excluídas, histórico, JSON para formulários, aceitar/rejeitar |
| [Fórmulas](PT-Fórmulas) | Linguagem de fórmulas, colunas calculadas, fórmulas de célula, rodapés, formatação condicional (barras de dados, escalas de cor, conjuntos de ícones), sparklines, funções personalizadas |
| [Referência de funções](PT-Referência-de-funções) | Todas as 137 funções com suas assinaturas |
| [Formatos de número](PT-Formatos-numéricos) | Códigos de formato do Excel para exibição, `TEXT()` e XLSX |
| [Eventos](PT-Eventos) | Todos os eventos, seus detalhes e quais podem ser cancelados |
| [Referência da API](PT-Referência-da-API) | Todos os métodos públicos |
| [Temas](PT-Temas) | Variáveis CSS, modo escuro, classes de estado |
| [Internacionalização](PT-Internacionalização) | Localidades, parsing de entrada, rótulos |
| [TypeScript](PT-TypeScript) | Tipos exportados e uso tipado |

## Projeto

| Página | O que aborda |
|---|---|
| [Arquitetura](PT-Arquitetura) | Organização dos módulos e como a grade usa o SorlaDB |
| [Status do SorlaDB](PT-Status-do-SorlaDB) | Problemas do SorlaDB corrigidos para a grade (1.1–1.5) e os itens em aberto |
| [Desenvolvimento](PT-Desenvolvimento) | Scripts, saída do build, lint, hooks do husky, testes, publicação de versões |
| [Benchmarks](PT-Benchmarks) | Tempos de 10 000 a 1 000 000 de linhas, tamanho do bundle |

Exemplos executáveis estão em [`examples/`](https://andmarruda.github.io/intelligent-grid/examples/index.html) (`npm run demo`).

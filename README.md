# Sistema de Controle de Itens

Aplicacao web responsiva para gerenciamento de almoxarifado, estoque e movimentacoes de itens em uma unidade ou empresa. O projeto combina uma interface de prototipo funcional com persistencia local no navegador.

## Para que serve

- controlar ferramentas e equipamentos emprestados;
- registrar retiradas e devolucoes;
- identificar itens atrasados ou danificados;
- controlar a quantidade de consumiveis;
- configurar estoque minimo, prioridade e datas de compra;
- manter historico de entradas, saidas e devolucoes;
- registrar a entrega de recibos, ordens de servico e relatorios.

**Categoria:** sistema de gestao de almoxarifado e estoque.

**Tipo:** prototipo front-end funcional, com dados iniciados no navegador e armazenamento em `localStorage`.

**Publico-alvo:** operadores de almoxarifado, manutencao, obras, producao e administracao.

## Funcionalidades

### Painel

Mostra o resumo da operacao: itens em uso, devolucoes atrasadas e consumiveis com estoque baixo. Tambem apresenta os itens pendentes de devolucao e as movimentacoes mais recentes.

### Nova retirada

Permite buscar um item, selecionar a pessoa que o retirou, definir quantidade para consumiveis e informar prazo e finalidade. Itens retornaveis podem ser registrados com data limite ou sem prazo.

### Devolucao

Permite selecionar o item em uso, informar a condicao na devolucao, registrar observacoes e identificar quem recebeu o item. Uma devolucao marcada como danificada coloca o equipamento em manutencao.

### Entrada de estoque

Repõe consumiveis existentes ou cadastra novos itens. Cada item pode ser:

- **retornavel:** deve ser retirado e devolvido, como ferramentas e maquinas;
- **consumivel:** possui quantidade em estoque e recebe baixa nas retiradas.

### Itens

Lista todo o cadastro com codigo, SS, patrimonio, categoria, local, tipo, quantidade e situacao. Permite buscar, filtrar, editar, remover e liberar equipamentos que estavam em manutencao.

### Historico

Exibe entradas, retiradas e devolucoes em ordem cronologica. Os registros podem ser filtrados, selecionados, removidos temporariamente e restaurados por um periodo curto.

### Entrega de relatorios

Registra o que foi entregue, para quem, em que data e com quais observacoes. Os tipos incluem recibo de abastecimento, ordem de servico e relatorio de preventiva.

### Configuracoes de estoque

Define estoque minimo para consumiveis, prioridade de reposicao e data prevista para compra. O sistema destaca itens abaixo do minimo e compras atrasadas.

### Importar itens

Permite carregar arquivos PDF, Excel (`.xls`/`.xlsx`) ou CSV e enviar os itens encontrados para uma previa antes do cadastro.

- No Excel/CSV, os nomes de coluna aceitos incluem `Nome`, `PAT`, `Quantidade`, `Tipo`, `Categoria` e `Local`.
- No PDF, use campos no formato `Nome: Luva branca | PAT: 20801 | Quantidade: 10 | Tipo: consumivel`.
- O formato enviado em PDFs pode conter todos os campos por linha:
  `Nome: Item | PAT: 20801 | Quantidade: 10 | Tipo: consumivel | Categoria: EPI | Local: conteiner`.
- Quantidades podem incluir unidade, por exemplo `2 pacotes`.
- Uma PAT vazia ou igual a `00` e exibida como sem patrimonio.
- Sem campo `Tipo`, itens sem PAT sao classificados como consumiveis e itens com PAT como reutilizaveis.
- O campo `Tipo` pode substituir essa classificacao.
- PATs e nomes reutilizaveis ja existentes sao sinalizados na previa e nao sao cadastrados novamente.

## Estrutura do projeto

```text
.
├── index.html        # Pagina principal pronta para navegadores e GitHub Pages
├── Main.dc.html      # Original da tela exportada pelo Design Component
├── support.js        # Estado, regras de negocio e persistencia local
├── vendor/
│   ├── react.js      # React usado pela interface
│   └── react-dom.js  # Renderizacao React no navegador
└── README.md         # Documentacao do projeto
```

## Como funciona

1. `index.html` carrega React, React DOM e `support.js`.
2. `support.js` inicializa os dados de exemplo e restaura os dados salvo no navegador.
3. Cada retirada ou entrada atualiza o estado do item e gera um registro no historico.
4. A devolucao encerra o uso do item e pode mudar sua situacao para manutencao.
5. Os dados sao gravados em `localStorage` pela chave `sistema-controle:state:v1`.

Como os dados ficam no navegador, limpar os dados do site remove cadastros e movimentacoes criados pelo usuario.

## Executar localmente

Sirva a pasta por HTTP, pois alguns navegadores bloqueiam os scripts quando o arquivo é aberto diretamente:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000/`.

## Publicar no GitHub Pages

1. Envie os arquivos deste projeto para um repositorio no GitHub.
2. Abra **Settings > Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch principal e a pasta `/ (root)`.
5. Salve e aguarde a pagina ficar disponivel no endereco indicado pelo GitHub.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- React
- localStorage

## Observacoes

Este projeto representa um prototipo funcional. Para uso em producao serao necessarios backend, banco de dados, autenticacao, permissoes por usuario e backup centralizado.

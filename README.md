![Thiago Cajá, Spec-Driven Guide: você conduz, a agente escreve. A Cadija, agente secreta, pilota um kart, passa por BRIEF e MAKE e chega ao END](docs/assets/img/thiagocajadev-github-header-banner-v9-pt.png)

# Seja bem-vindo(a) <img src="https://user-images.githubusercontent.com/74038190/213844263-a8897a51-32f4-4b3b-b5c2-e1528b89f6f3.png" width="50px" alt="Hand Wave" />

[**🇺🇸 English Version**](docs/md/en/README.en.md)

Olá **Dev**, **Tech Recruiter** e **entusiasta do código**!

Sou o **Thiago Cajá**. Comecei na Tecnologia em **2007**, no suporte técnico e na administração de servidores. Foi criando scripts `.bat` para automatizar tarefas repetitivas que entendi o valor de ganhar tempo. Desde então, busco a melhoria contínua.

Programei em Java, VB e PHP até me firmar no ecossistema **.NET (C#)**. Liderar um time de **Helpdesk** me ensinou uma lição que levo até hoje: raramente a culpa é só do computador ou do sistema. Software é uma ferramenta para aliviar dores de pessoas reais.

Hoje trabalho com **.NET**, **React**, **Docker** e **Postgres**, lado a lado com agentes de IA (**Claude Code**, **Codex**, **Hermes**). Eu aprovo a especificação e o agente escreve o código. A segurança vem sempre em primeiro lugar.

Não me limito a uma linguagem ou tecnologia. Com bons fundamentos, escolho a opção mais confiável para cada caso, e sigo estudando novidades, como **Rust**.

Nunca vou saber todas as respostas, mas sei pesquisar e encontrar alternativas. Meu propósito é **Resolver Problemas**.

> [!IMPORTANT]
> **"Evite o complexo, prefira o simples e sofisticado"**

[![Status](https://img.shields.io/badge/Status-Trabalhando-blue?style=for-the-badge&logo=github)](mailto:contato@thiagocaja.dev)

<details>
<summary><b>💼 Conheça meu trabalho</b></summary>

### Projetos de portfólio

Confira como desenvolvo aplicações completas, aplicando **checklists de segurança e compliance**:

- [Spec-Driven Guide](https://specdrivenguide.org) → Meu projeto principal, open source no npm. É o método que uso com agentes de IA: especificação aprovada antes do código.

- [Frontend Showcase](https://fs.thiagocaja.dev) → Telas modernas, limpas e responsivas, buscando a melhor experiência para o usuário.

- [Backend Showcase](https://bs.thiagocaja.dev) → Melhores práticas em APIs, servindo dados de forma segura para o frontend e mobile.

- [Banda Rastros Apagados](https://bandarastrosapagados.com.br) → Projeto musical autoral, com letras próprias e músicas produzidas com IA.

- [Cola na eleição](https://colanaeleicao.com.br) → Simula votação e gera colinha eleitoral com dados reais do TSE.

- [Meu time joga](https://meutimejoga.org) → Chat IA especialista em futebol, além de dados e estatísticas de clubes e seleções.

- [Code Style](https://thiagocajadev.github.io/code-style) → Meu estilo de escrever e manter códigos.

- [Thiago Cajá Desenvolvedor](https://thiagocaja.dev) → Site pessoal, apresentando meu portfólio e blog.

---

</details>

<details>
<summary><b> 📖 Um pouco mais sobre mim</b></summary>

### Meus valores

Valores que guiam minha jornada: **Humildade**, **Trabalho**, **Sinceridade** e **Dedicação**.
<br>

Essa aqui é a minha "rede social" favorita de longe! Mais códigos e menos papo furado 😄.
<br>

Meu propósito de vida é ajudar. Percorro esse caminho via TI, consertando e construindo coisas.
<br>

> **"Em tempos de IA, pratique a IE (Inteligência Emocional)."**
>
> A Inteligência Artificial é uma ferramenta incrível e te amplifica, mas as decisões devem ser tomadas com base em dados e não achismos.

Ultimamente faço um `dump` de pensamentos, escrevendo no meu [blog](https://thiagocaja.dev).

---

</details>

<details>
<summary><b> 🎨 Pensamento de Design UI/UX</b></summary>

### Arquitetura visual

> "Desenhe a solução. Tem que ser fácil de usar."

Antes de qualquer linha de código, penso na interface com **empatia técnica**: foco em produtividade para quem desenvolve o frontend e usabilidade real para quem usa o produto.

Uso o **Design Thinking** para definir o que importa. Mantenho o escopo sob uma hierarquia clara e funcional:

| Categoria       | Tokens e elementos                                                          |
| :-------------- | :-------------------------------------------------------------------------- |
| **Fundamentos** | Mobile/Desktop first · Cores · Tipografia · Espaçamentos · Sombras · Bordas |
| **Assets**      | Ícones · Imagens · Vídeos · Áudio · Documentos                              |
| **Interface**   | Links · Botões · Formulários · Tabelas · Gráficos · Mapas                   |

### Sistema de temas (Light & Dark)

A alternância de temas exige controle rigoroso de contraste para evitar fadiga visual. Aplico o conceito de <b>superfície + luminância</b> para garantir profundidade.

> Cada elemento vive em uma profundidade. Componentes que ficam "dentro" de outros sobem de nível e ganham mais <b>luminância</b> (brilho percebido), preservando a cor base. Isso mantém a naturalidade tanto no modo claro quanto no escuro.

<img src="docs/assets/img/theme-light-dark.gif" alt="Exemplo de temas claro e escuro" />

### Estilização

O cuidado com os detalhes define a retenção. Uso Tailwind CSS, Shadcn UI e Lucide para criar interfaces que pareçam atuais e profissionais. Estética atualizada aumenta a adoção do sistema.

- Fluxos que guiam o usuário de forma intuitiva até o objetivo.
- Equilíbrio entre densidade visual e respiro (whitespace).
- Grid e espaçamentos padronizados.
- Divisão lógica de conteúdo (steps, tabs, modais).

### Anti-padrões (UI/UX)

Experiência ruim é custo de suporte e churn. Alguns pontos que trato como red flags:

- <b>Excesso de informação</b>: Telas sobrecarregadas que confundem o foco.
- <b>Tabelas densas</b>: Listas longas sem paginação, filtros ou busca.
- <b>Poluição visual</b>: Cores vibrantes em excesso ou falta de contraste.
- <b>Animações decorativas</b>: Movimentos que não comunicam estado ou feedback.
- <b>Rigidez</b>: Uso de pixels fixos onde o layout deveria ser fluido.
- <b>Viés de plataforma</b>: Projetar pensando apenas em um ecossistema (Apple/Android).

Esses são alguns dos detalhes com que me importo, mantidos curtos para a seção seguir legível. Se quiser falar de código, siga para o próximo tópico.

---

</details>

<details>
<summary><b> 👨🏻‍💻 Vamos falar de código</b></summary>

### Código narrativo

> "Código bom é aquele que conta a história de forma linear."

Tem que seguir a narrativa, mostrando passo a passo o que está acontecendo. Aplicações são feitas para resolver problemas, então o código deve refletir isso.

Programar é a última etapa. Primeiro, é definido o processo. Depois o planejamento e quais as tarefas a serem executadas, reduzindo a chance de falhas.

> **"Alinhamento de processo é fundamental para o sucesso do projeto."**

`PROCESSO` → `PLANEJAMENTO` → `TAREFAS` → `PROGRAMAÇÃO` → `TESTES` → `ENTREGA`

Se estou atuando em um projeto, preciso pensar em como ele será executado, mantido e evoluído. O próximo desenvolvedor que for atuar deve entender o código sem dificuldade e contar com uma documentação que esclarece as decisões técnicas. Os melhores profissionais são os que **geram valor para o negócio e pessoas**.
<br>

```js
// ✅ Código Narrativo
// Orquestrador no topo, detalhes abaixo (Step-down Rule), densidade visual e nomes expressivos.

// Exemplo simplificado. O código conta a história, sem precisar de comentários.

await realizaVenda(123);

async function realizaVenda(codigoDoPedido) {
  const detalhesDoPedido = buscaPedido(codigoDoPedido);
  if (pedidoInvalido(detalhesDoPedido)) return;

  const notaFiscalEmitida = emiteNotaFiscal(detalhesDoPedido);
  return notaFiscalEmitida;
}

// Detalhes das funções sempre abaixo do fluxo principal

function buscaPedido(codigoDoPedido) {
  const detalhesDoPedido = bancoDeDados.procuraPorCodigo(codigoDoPedido);
  return detalhesDoPedido;
}

function pedidoInvalido(detalhesDoPedido) {
  if (detalhesDoPedido === null || detalhesDoPedido.itens.length === 0)
    return true;

  if (detalhesDoPedido.cliente.inadimplente)
    return notificaInadimplencia(detalhesDoPedido);

  return false;
}

function emiteNotaFiscal(detalhesDoPedido) {
  aplicaDescontos(detalhesDoPedido);

  const notaFiscal = salvaPedido(detalhesDoPedido);
  return notaFiscal;
}
```

O foco do código acima não é aplicação em si, mas sim demonstrar o código narrativo. Vou falar no próximo tópico sobre **anti-padrões** e **padrões** que procuro aplicar nos projetos.

> 👨🏻‍💻 Reuni minhas melhores práticas de estilização de códigos em um repositório dedicado. Caso queira conhecer, acesse [code-style](https://github.com/thiagocajadev/code-style)

---

</details>

<details>
<summary><b>⚠️ Anti-Padrões e Padrões</b></summary>

### Anti-padrões: evite problemas conhecidos

**Anti-padrões** são soluções que parecem razoáveis na hora de escrever e criam trabalho depois, na hora de ler, mudar ou confiar no que está lá. Muitos nascem das limitações de solução e ferramentas de cada época, e quando o mesmo problema reaparece em times e linguagens diferentes, alguém dá um nome a ele.

Abaixo um exemplo do espaguete, seguido das trocas que faço para resolver cada ponto.

```js
// ❌ Versão espaguete do exemplo anterior, com o código todo misturado e sem conceitos.

realizaVenda(123);

function realizaVenda(x) {
  let resultado;
  // nomes ruins
  let p = buscaPedido(x);

  if (p != null) {
    if (p.itens && p.itens.length > 0) {
      if (!p.c.inadimplente) {
        // começa a fazer um monte de coisa no meio
        if (p.total > 100) {
          p.desconto = 10;
        } else {
          p.desconto = 0;
        }

        apply(p);

        function apply(p) {
          if (p.desconto) {
            p.total = p.total - p.desconto;
          }
        }

        let salvo = salvaPedido(p);

        if (salvo) {
          resultado = salvo;

          // lógica aleatória no meio
          if (Math.random() > 0.5) {
            console.log("Log qualquer");
          } else {
            console.warn("Outro log");
          }
        } else {
          resultado = null;
        }
      } else {
        // mais lógica aninhada com função no meio
        notify(detalhesDoPedido);
        resultado = false;

        // nomes ruins e mistura do português com inglês
        function notify(p) {
          console.log("cliente inadimplente", p?.cliente?.nome);
          return true;
        }
      }
    } else {
      resultado = undefined;
    }
  } else {
    resultado = null;
  }

  // código morto/confuso
  if (false) {
    console.log("nunca executa");
  }

  return resultado;

  function salva(p) {
    if (!p) return;
    if (p.total < 0) return null;
    return { ...p, salvo: true };
  }
}
```

### 🚫 Anti-padrões do exemplo, por categoria

No exemplo acima, pra chegar na regra de desconto você desce quatro níveis de `if`. Pra saber o que a função devolve, rastreia as cinco atribuições de `resultado`. A função `salva` no rodapé ninguém chama, e o `Math.random()` troca o log a cada execução. Abaixo, cada linha liga o que está nesse código ao que uso no lugar.

#### Nomes e legibilidade

| No exemplo acima                                             | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| `x`, `p`, `c`, `apply`: uma letra não diz o que guarda       | `codigoDoPedido`, `detalhesDoPedido`: o nome carrega a intenção |
| `realizaVenda` e `notify` no mesmo arquivo: português e inglês misturados | Um idioma do início ao fim                                 |
| O nome não explica, então sobra um comentário pra explicar   | Nome expressivo, e o comentário some por não ter mais função |

#### Controle de fluxo

| No exemplo acima                                             | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| Três `if` aninhados escondem a regra no quarto nível         | Cláusula de proteção na entrada, com o sucesso no primeiro nível |
| `p != null` compara com coerção, tratando `null` e `undefined` como iguais | `pedido?.itens ?? []` normaliza o ausente, sem comparação frágil com `null` |
| A decisão da venda repartida entre blocos distantes          | Uma guarda por decisão, na ordem em que acontecem          |

#### Retorno e contrato

| No exemplo acima                                             | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| Devolve `null`, `undefined`, `false` ou objeto, conforme o caminho | Um formato só, igual em todos os caminhos                  |
| Quem chama testa nulo passo a passo pra deduzir o que houve   | Um `Result` com `status` e `motivo` já responde            |
| `false` não conta por que a venda não saiu                   | O motivo acompanha o desfecho: `CLIENTE_INADIMPLENTE`      |

#### Estrutura e design

| No exemplo acima                                             | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| Uma função busca, valida, calcula desconto, grava e loga     | Uma responsabilidade por função, um nível de abstração por vez |
| Regra, persistência e log no mesmo bloco                     | Domínio separado da gravação e do efeito colateral         |
| `apply`, `notify`, `salva` soltas no meio do fluxo           | Auxiliares logo abaixo de quem chama, na ordem de uso      |
| `salva` sem chamador e `if (false)` inalcançável             | Apago no commit em que encontro. O git guarda o histórico. |

#### Estado e mutabilidade

| No exemplo acima                                             | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| `let resultado` reatribuído em cinco pontos                  | `const` por padrão: um valor, atribuído uma vez            |
| `p.total` e `p.desconto` alterados num `p` que veio de fora  | A função devolve o pedido com desconto, sem mexer no original |
| `p.c.inadimplente`: pra saber o que é `c`, abro `buscaPedido` | `detalhesDoPedido.cliente.inadimplente` se lê sem sair do arquivo |

#### Efeitos colaterais e previsibilidade

| No exemplo acima                                             | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| `console.log` e `console.warn` no meio do cálculo            | Efeito com nome e lugar próprios: `notificaInadimplencia`  |
| `Math.random()` decide o log: mesma venda, saídas diferentes | Regra determinística: mesma entrada, mesma saída           |
| Testar exige rodar o que a função grava e imprime            | Cálculo isolado do efeito, e o teste chama só o cálculo    |

### 🚫 Outros anti-patterns comuns

Fora do espaguete, estes aparecem com frequência. Cada um, sozinho, parece inofensivo, e é por isso que passam na revisão.

#### Modelagem e contrato de dados

| O padrão ruim                                               | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| `true`/`false` puro como resposta de uma operação de negócio | `Result` estruturado: o desfecho mais o motivo             |
| Tipos de retorno diferentes na mesma função                 | Um formato só                                              |
| Objeto de resultado com campos vazios pra manter a forma (`meta: {}`, `data: {}`) | Só os campos que aquele desfecho preenche                  |
| `Result` carregando `statusCode` de HTTP                    | A regra devolve o desfecho, e a borda traduz em status HTTP |
| Retorno de objeto anônimo, montado diferente em cada chamada | Um formato nomeado, igual em todas                         |

#### UI fazendo o que não é dela

| O padrão ruim                                               | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| `fetch` escrito dentro do componente                        | A chamada fica em um `apiClient`, o ponto único que conversa com o servidor |
| Chamadas à API espalhadas, cada uma com sua configuração    | Um `apiClient` só, com URL base, cabeçalhos e tratamento de erro |
| Regra de negócio dentro de `useEffect`                      | A regra fica no servidor ou em módulo próprio. O componente exibe. |
| Dados brutos chegando na tela e sendo transformados ali     | Os dados chegam no formato que a tela desenha              |
| `try/catch` repetido em toda tela                           | Erro tratado na borda, uma vez                            |
| Várias fontes de verdade pro mesmo dado no state            | Uma fonte de verdade, e o resto deriva dela               |

#### Design de código

| O padrão ruim                                               | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| Nomes genéricos: `handle`, `process`, `manage`              | Verbo que diz o que a função faz: `calculaTotal`, `emiteNotaFiscal` |
| Função com mais de uma responsabilidade clara               | Uma responsabilidade por função, e o nome cabe sem “e” no meio |
| A mesma estrutura duplicada entre camadas                   | Regra de três: extraia na terceira ocorrência, não na primeira |
| Cache misturado com a regra de negócio                      | Cache na borda, em volta da regra. A regra é escrita sem citar o cache. |
| Abstração criada pra um caso que ainda não existe           | Escreva quando o segundo caso chegar                      |

#### Fluxo e controle

| O padrão ruim                                               | O que uso no lugar                                         |
| :---------------------------------------------------------- | :--------------------------------------------------------- |
| Exception como fluxo normal, por exemplo lançar erro pra sinalizar “não encontrei” | `null` explícito ou `Result`. Exception fica pro que é erro de verdade. |
| Aninhamento onde caberia um retorno antecipado              | Cláusula de proteção na entrada                           |
| Código morto e trechos inalcançáveis                        | Apague                                                    |

---

### ✅ O mesmo código, reescrito

As escolhas são as da coluna da direita: orquestrador no topo, auxiliares pequenas extraídas logo abaixo na ordem de chamada (regra do degrau, Step-down Rule), densidade visual e nomes que dizem a intenção.

```js
// ✅ Código narrativo
// Orquestrador no topo, auxiliares extraídas abaixo na ordem de chamada
// (Step-down Rule), densidade visual e nomes expressivos.

const VENDA_APROVADA = "APROVADA";
const VENDA_RECUSADA = "RECUSADA";

const venda = await realizaVenda(123);

async function realizaVenda(codigoDoPedido) {
  const detalhesDoPedido = await buscaPedido(codigoDoPedido);

  if (!temItensParaFaturar(detalhesDoPedido)) {
    const vendaSemItens = recusaVenda("PEDIDO_SEM_ITENS");
    return vendaSemItens;
  }

  if (detalhesDoPedido.cliente.inadimplente) {
    notificaInadimplencia(detalhesDoPedido);

    const vendaBloqueada = recusaVenda("CLIENTE_INADIMPLENTE");
    return vendaBloqueada;
  }

  const notaFiscal = await emiteNotaFiscal(detalhesDoPedido);
  const vendaConcluida = aprovaVenda(notaFiscal);
  return vendaConcluida;
}

async function buscaPedido(codigoDoPedido) {
  const detalhesDoPedido = await bancoDeDados.procuraPorCodigo(codigoDoPedido);
  return detalhesDoPedido;
}

function temItensParaFaturar(pedido) {
  const itens = pedido?.itens ?? [];
  const temAlgumItem = itens.length > 0;

  return temAlgumItem;
}

function recusaVenda(motivo) {
  const venda = { status: VENDA_RECUSADA, motivo, notaFiscal: null };
  return venda;
}

async function emiteNotaFiscal(pedido) {
  const pedidoComDesconto = aplicaDescontos(pedido);
  const notaFiscal = await salvaPedido(pedidoComDesconto);

  return notaFiscal;
}

function aprovaVenda(notaFiscal) {
  const venda = { status: VENDA_APROVADA, motivo: null, notaFiscal };
  return venda;
}
```

O fluxo principal são quatro passos, lidos de cima pra baixo:

1. busca o pedido,
2. recusa se não tem item,
3. recusa se o cliente está inadimplente,
4. fatura.

Cada `return` tem uma `const` nomeada logo acima, então o nome diz qual dos três desfechos é aquele.

A negação no `if` inverte a lógica de propósito. `temItensParaFaturar` é nomeada no positivo (pergunta se o pedido tem item), e a checagem é feita com `if (!temItensParaFaturar(...))`: se não tem item, recusa e sai. Tratar o caso inválido primeiro e retornar ali deixa o caminho de sucesso sem indentação, no nível de base. É um padrão comum de guarda, e a linha se lê como frase: se não tem item para faturar, recusa a venda.

O contrato agora é um só. Nos três caminhos, a função devolve um objeto com `status`, `motivo` e `notaFiscal`. Quem chama lê `venda.status` e sabe o que aconteceu, e no caso da recusa o `motivo` diz qual regra barrou a venda. As auxiliares ficam logo abaixo do orquestrador, no nível do módulo e na ordem em que são chamadas. Extraídas assim, cada uma cresce e ganha teste próprio quando o fluxo aumentar. `aplicaDescontos` devolve o pedido com desconto em vez de alterar o que recebeu, então nenhuma função altera objeto que veio de fora.

O `async` fica só nas funções que esperam I/O (acesso a dados fora do programa, como banco e disco). `buscaPedido` lê o banco e `emiteNotaFiscal` grava a nota fiscal; as duas devolvem promessa, então o orquestrador usa `await` nelas. As que só calculam em memória (`temItensParaFaturar`, `recusaVenda`, `aprovaVenda`) ficam síncronas. Marcar tudo de `async` por hábito apaga a pista de quais funções esperam.

Seguir sopa de letrinhas como DDD, TDD, SOLID e YAGNI ajuda, mas não é o ponto de partida. O ponto de partida é escrever código que a próxima pessoa consiga ler. As siglas dão nome próprio a hábitos que você já vai estar praticando quando chegar nelas.

> 👨🏻‍💻 O passo a passo completo, com os conceitos e a versão em inglês, está em [Anti-Patterns: evite problemas conhecidos](https://thiagocaja.dev/blog/anti-patterns-evite-problemas-conhecidos/).

Bom, é isso! Agora com uma visão maior e com o foco em gestão de projetos e pessoas, vamos falar de governança no próximo tópico.

---

</details>

<details>
<summary><b>🏛️ Governança</b></summary>

### Governança Técnica

Governar significa ter o controle sobre o projeto e garantir seu ciclo de vida. Ferramentas como indicadores e monitoramento embasam a tomada de decisões, direcionando as ações ideais no momento adequado.

Se eu tenho a visão de que algo começou a degradar e precisa de mais recursos, consigo ajustar antes que haja impacto.

Pra ter governança, aplicamos leis. As leis que considero fundamentais e procuro aplicar:

<p align="left"><img src="https://img.shields.io/badge/%F0%9F%94%92_Blindagem-Bloqueio_por_Padrão-9c4a3f?style=for-the-badge" alt="Blindagem - Bloqueio por padrão" /> <img src="https://img.shields.io/badge/%F0%9F%9A%A6_Resiliência-Falha_como_Valor-4a6b8c?style=for-the-badge" alt="Resiliência - Falha como valor" /> <img src="https://img.shields.io/badge/%F0%9F%93%96_Narrativa-Código_Documentativo-5b8c6a?style=for-the-badge" alt="Narrativa - Código Documentativo" /> <img src="https://img.shields.io/badge/%F0%9F%92%8E_Excelência_Visual-Design_como_Código-6d5d83?style=for-the-badge" alt="Excelência Visual - Design como Código" /></p>

| Lei                   | Comentário Estratégico                                                          |
| :-------------------- | :------------------------------------------------------------------------------ |
| **Blindagem**         | **Segurança Profunda**: Blindagem de dados e postura _Bloqueio por Padrão_.     |
| **Resiliência**       | **Gestão de Falhas**: Centraliza e padroniza o tratamento de erros.             |
| **Narrativa**         | **Código Documentativo**: O processo codificado de forma linear, passo a passo. |
| **Excelência Visual** | **Design Intuitivo**: Interfaces bonitas e fáceis de usar.                      |

**Aprofundando em filosofia, convicções e normas (RFC/ISO) que embasam a tomada de decisão**: [Detalhes de Governança](docs/md/pt-br/GOVERNANCA-DETALHES.md)

Com entendimento de governança, seguimos para o gerenciamento do **Ciclo de Vida do Desenvolvimento de Software (SDLC)**.

### Ciclo de vida do Desenvolvimento de Software - SDLC

Para um desenvolvimento saudável, precisamos distinguir dois momentos:

**Projeto: O Nascimento**
É o esforço com início, meio e fim. O foco é transformar uma ideia em um produto funcional. Um bom projeto já nasce prevendo a sustentação, evitando que a pressa de hoje vire o débito técnico e o custo excessivo de amanhã.

**Processo: A Vida Continua**
É o fluxo cíclico e permanente. Enquanto o projeto entrega a solução, o processo garante que o produto continue evoluindo e gerando valor. É a rotina que mantém o software atualizado, seguro e eficiente para o investidor e para o usuário.

Abaixo listo 8 passos que considero fundamentais para um desenvolvimento saudável:

`FUNDAÇÃO` → `SEGURANÇA` → `INTEGRAÇÃO CONTÍNUA` → `CONTROLE DE ACESSO` → `TELA DO APLICATIVO` → `DOMÍNIO` → `PRODUÇÃO` → `OPERAÇÕES`

**Explicando em detalhes cada passo**: [Esteira de Ciclo de Vida](docs/md/pt-br/SDLC-DETALHES.md)

Para cada etapa desse ciclo, o ideal é definir uma metodologia como guia. Abaixo falo sobre a escolha do **Desenvolvimento Guiado por Especificação (SDD)**.

### Desenvolvimento Guiado por Especificação - SDD

> **"A especificação guia o código, não o contrário."**

Agora com uma visão de processos, nada melhor do que definir a metodologia de trabalho. Vejo que o mercado se move para o fluxo de trabalho voltado a **IA Nativa.** O **SDD** - Desenvolvimento Guiado por Especificação, é um caminho promissor pro Desenvolvedor atuar em parceria com Agentes de IA. Abaixo as principais fases dessa abordagem:

**Esteira com 5 Fases**:
`ESPECIFICAÇÃO` → `PLANEJAMENTO` → `PROGRAMAÇÃO` → `TESTES` → `ENTREGA`

- **Explicando em detalhes cada fase e como aplicar**: [Detalhes do SDD](docs/md/pt-br/SDD-DETALHES.md)
- **Um exemplo de Especificação**: [Exemplo de Especificação](docs/md/pt-br/SPEC-EXEMPLO.md)

O Spec-Driven trabalha junto com o **Harness**, o programa que conecta o modelo de IA ao projeto, como Claude Code, Codex e Hermes. A especificação diz o que construir, e o harness executa. O bom desenvolvedor acompanha a evolução de metodologias e complementos. Sempre penso em adicionar ao meu fluxo de trabalho melhorias, multiplicando com outros Devs.

---

</details>

<details>
<summary><b>💻 Minha Stack</b></summary>

### Linguagens

![C#](https://img.shields.io/badge/C%23-68217A?style=for-the-badge&logo=dotnet&logoColor=white)
![VB.NET](https://img.shields.io/badge/VB.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Backend

![.NET](https://img.shields.io/badge/.NET-7e2bb3?style=for-the-badge&logo=dotnet&logoColor=white)
![Minimal APIs](https://img.shields.io/badge/Minimal_APIs-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Dapper](https://img.shields.io/badge/Dapper-4B32C3?style=for-the-badge&logo=dotnet&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=for-the-badge&logo=hono&logoColor=white)

### Frontend

![Blazor](https://img.shields.io/badge/Blazor-5C2D91?style=for-the-badge&logo=blazor&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Bulma](https://img.shields.io/badge/Bulma-00D1B2?style=for-the-badge&logo=bulma&logoColor=white)

### Banco de dados

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PGVsbGlwc2UgY3g9IjEyIiBjeT0iNSIgcng9IjgiIHJ5PSIzIi8+PHBhdGggZD0iTTQgOC41djNjMCAxLjcgMy42IDMgOCAzczgtMS4zIDgtM3YtM2MtMS42IDEuMi00LjYgMS44LTggMS44UzUuNiA5LjcgNCA4LjV6Ii8+PHBhdGggZD0iTTQgMTV2M2MwIDEuNyAzLjYgMyA4IDNzOC0xLjMgOC0zdi0zYy0xLjYgMS4yLTQuNiAxLjgtOCAxLjhTNS42IDE2LjIgNCAxNXoiLz48L3N2Zz4=)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PGVsbGlwc2UgY3g9IjEyIiBjeT0iNSIgcng9IjgiIHJ5PSIzIi8+PHBhdGggZD0iTTQgOC41djNjMCAxLjcgMy42IDMgOCAzczgtMS4zIDgtM3YtM2MtMS42IDEuMi00LjYgMS44LTggMS44UzUuNiA5LjcgNCA4LjV6Ii8+PHBhdGggZD0iTTQgMTV2M2MwIDEuNyAzLjYgMyA4IDNzOC0xLjMgOC0zdi0zYy0xLjYgMS4yLTQuNiAxLjgtOCAxLjhTNS42IDE2LjIgNCAxNXoiLz48L3N2Zz4=)
![Firebird](https://img.shields.io/badge/Firebird-E4610F?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PGVsbGlwc2UgY3g9IjEyIiBjeT0iNSIgcng9IjgiIHJ5PSIzIi8+PHBhdGggZD0iTTQgOC41djNjMCAxLjcgMy42IDMgOCAzczgtMS4zIDgtM3YtM2MtMS42IDEuMi00LjYgMS44LTggMS44UzUuNiA5LjcgNCA4LjV6Ii8+PHBhdGggZD0iTTQgMTV2M2MwIDEuNyAzLjYgMyA4IDNzOC0xLjMgOC0zdi0zYy0xLjYgMS4yLTQuNiAxLjgtOCAxLjhTNS42IDE2LjIgNCAxNXoiLz48L3N2Zz4=)

### Cloud & containers

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTE5LjM1IDEwLjA0QTcuNDkgNy40OSAwIDAgMCAxMiA0QzkuMTEgNCA2LjYgNS42NCA1LjM1IDguMDRBNS45OTQgNS45OTQgMCAwIDAgMCAxNGMwIDMuMzEgMi42OSA2IDYgNmgxM2MyLjc2IDAgNS0yLjI0IDUtNSAwLTIuNjQtMi4wNS00Ljc4LTQuNjUtNC45NnoiLz48L3N2Zz4=)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTE5LjM1IDEwLjA0QTcuNDkgNy40OSAwIDAgMCAxMiA0QzkuMTEgNCA2LjYgNS42NCA1LjM1IDguMDRBNS45OTQgNS45OTQgMCAwIDAgMCAxNGMwIDMuMzEgMi42OSA2IDYgNmgxM2MyLjc2IDAgNS0yLjI0IDUtNSAwLTIuNjQtMi4wNS00Ljc4LTQuNjUtNC45NnoiLz48L3N2Zz4=)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### Segurança

![OWASP](https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-D63AFF?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![JOSE](https://img.shields.io/badge/JOSE-6C3483?style=for-the-badge&logo=letsencrypt&logoColor=white)
![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-2F7BBF?style=for-the-badge&logo=auth0&logoColor=white)
![OpenID Connect](https://img.shields.io/badge/OpenID_Connect-F78C40?style=for-the-badge&logo=openid&logoColor=white)
![HTTPS/TLS](https://img.shields.io/badge/HTTPS%2FTLS-006400?style=for-the-badge&logo=letsencrypt&logoColor=white)

### Qualidade de código

![EditorConfig](https://img.shields.io/badge/EditorConfig-E0EFEF?style=for-the-badge&logo=editorconfig&logoColor=black)
![dotnet format](https://img.shields.io/badge/dotnet_format-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=for-the-badge&logo=biome&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)

### Princípios

![Clean Code](https://img.shields.io/badge/Clean_Code-051937?style=for-the-badge&logo=readthedocs&logoColor=61DAFB)
![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-072a52?style=for-the-badge&logo=readthedocs&logoColor=61DAFB)
![KISS](https://img.shields.io/badge/KISS-2a7fa8?style=for-the-badge&logo=readthedocs&logoColor=white)
![YAGNI](https://img.shields.io/badge/YAGNI-1e6c92?style=for-the-badge&logo=readthedocs&logoColor=white)
![DRY](https://img.shields.io/badge/DRY-00587a?style=for-the-badge&logo=readthedocs&logoColor=white)
![SOLID](https://img.shields.io/badge/SOLID-008793?style=for-the-badge&logo=codefactor&logoColor=white)
![SRP](https://img.shields.io/badge/SRP-Single_Responsibility-007782?style=for-the-badge&logo=codefactor&logoColor=white)
![OCP](https://img.shields.io/badge/OCP-Open_Closed-006972?style=for-the-badge&logo=codefactor&logoColor=white)
![LSP](https://img.shields.io/badge/LSP-Liskov_Substitution-005c64?style=for-the-badge&logo=codefactor&logoColor=white)
![ISP](https://img.shields.io/badge/ISP-Interface_Segregation-004f56?style=for-the-badge&logo=codefactor&logoColor=white)
![DIP](https://img.shields.io/badge/DIP-Dependency_Inversion-004349?style=for-the-badge&logo=codefactor&logoColor=white)

### Padrões

![Result Pattern](https://img.shields.io/badge/Result_Pattern-e94560?style=for-the-badge&logo=codefactor&logoColor=white)
![Strategy](https://img.shields.io/badge/Strategy-d13c56?style=for-the-badge&logo=codefactor&logoColor=white)
![Repository](https://img.shields.io/badge/Repository-b8344c?style=for-the-badge&logo=codefactor&logoColor=white)
![Unit of Work](https://img.shields.io/badge/Unit_of_Work-a02c41?style=for-the-badge&logo=codefactor&logoColor=white)
![Specification](https://img.shields.io/badge/Specification-872537?style=for-the-badge&logo=codefactor&logoColor=white)
![CQRS](https://img.shields.io/badge/CQRS-6f1d2d?style=for-the-badge&logo=codefactor&logoColor=white)

### Processos

![SDD](https://img.shields.io/badge/SDD-7952B3?style=for-the-badge&logo=readthedocs&logoColor=white)
![BPM](https://img.shields.io/badge/BPM-1B5E20?style=for-the-badge&logo=diagramsdotnet&logoColor=white)
![DDD](https://img.shields.io/badge/DDD-f5a623?style=for-the-badge&logo=diagramsdotnet&logoColor=black)
![BDD](https://img.shields.io/badge/BDD-4CAF50?style=for-the-badge&logo=cucumber&logoColor=white)
![TDD](https://img.shields.io/badge/TDD-E34F26?style=for-the-badge&logo=testinglibrary&logoColor=white)
![Conventional Commits](https://img.shields.io/badge/Conventional_Commits-FE5196?style=for-the-badge&logo=conventionalcommits&logoColor=white)
![Semantic Versioning](https://img.shields.io/badge/SemVer-3F4551?style=for-the-badge&logo=semver&logoColor=white)
![RFC](https://img.shields.io/badge/RFC-424242?style=for-the-badge&logo=readthedocs&logoColor=white)

---

</details>

<details>
<summary><b>🤖 IA & Ferramentas</b></summary>

### Agentes de IA (Harness)

[![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://anthropic.com/claude)
[![Codex](https://img.shields.io/badge/Codex-10a37f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0ibTEyIDIgMi40IDYuNkwyMSAxMWwtNi42IDIuNEwxMiAyMGwtMi40LTYuNkwzIDExbDYuNi0yLjR6Ii8+PC9zdmc+)](https://github.com/openai/codex)
[![Hermes](https://img.shields.io/badge/Hermes-F2F2F2?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAEE0lEQVR42r1XwbWqSBC9vPP3tBE0RmBn0BgBGIFmAC8CzEB/BPAiQNezgBcBGIHtclbg8q3ubKQHFNTFn7nn9BFpuruoqnurAO5AMiSZkjzzz%2BF829PHFEgKkgX/exQkxdjhFf8/VJ0Rzs2AAsC0e3po2xZt26Kua3x9faFtWyiloJSC1hqe5%2BFNlI7jLLuYv/ZbUTCOY8ZxzO12y6qq2DQNkyQhADs2mw3P57fTxwfJ7Kmvqoq%2B7w8O6UYcxyTJNE0H94UQTNP0HQMykGymZvf7/ejB3XBdl%2Bv1miS52%2B0Gc1JKNk3zkh2Ymum7Vkr5cLjWmlVVMU1T5nlOkpRSUkpJz/NYFAXTNH1pxK%2Bx7DDGAACCILCJ5/s%2BPM9DWZZQSmG73WK/3%2BNwOGC5XCIMQ%2Bz3exhjcLlcAABZlgEANpvNZCY6JHl/M8sybDYblGWJuq4hhIDjOCjLEkIIaK0hhMBqtULbtgCAqqrgeR7m8zlc18X1eoXrutboZwI0QJ7nXCwWFELYhOrHfCofoihiEARcLBY2ZEopAmBRTOvbx71BdV3jcrnYN%2Bt%2BATzleFmWOJ1OaNsWl8sFUkrUdW3npvAxJTQdXNe117PZDFLK0Y1Op9Mg/kKIgXFTeEjC/kIAcBwHURShLEuQRBzHOBwO9tnj8fhS8r6/v9/PgaIobLy11pZiTdMwCAIqpbjdbifp2qds/7qqqvdywPd9pGmKzWYDYwyyLLNMyLIMJOG6ro1vH7PZDPP5fPRFx54f9UAfWmtGUfTgob7Wa60nmdH3QKeY93hqQBAELwtLR7WxIYSw1PU8770QTJXgKUy69m6dMcYq7FMa9nE8HmGMQV3Xo0Y8O3yMVWN0nDSgs7ZbNHZY/15XN8a80GlJR9%2BnSdhVr46OU7HrU1BK%2BdCYdLHvS7kQ4nkOZFlmXda9nTEG%2B/3%2BqZfm87mtfB2u1%2BsgDxaLhW3lJkNgjLEu7yvc5%2Bcnlssllssl5vM5VqvVYHMp5YMBY1LdN3o0BFEUUQhhqfWM40mSMAxDAmAYhvb61UiS5EEH2n4pXq/X1Fpzt9tRKTXaDXUxzvP8aYm%2B14QRA8ygKW2ahlpr%2Br5vF6zX64fNgiCw2l5V1aSRb3gg%2BwUgA7DuOFuWJQ6HA7IsQxiG%2BP3792g8lVKW577v2/tSSiilbCdkjBlUwzAMB3nf5UE5RTGtNYMgGG3JoyhikiRsmoZRFI224mmaWi9qrftT5f2nWT3F9z6X%2B7w/n8%2Bsqop5nj8kVz%2BsaZpysVj0O%2BS6%2BzT7uDUd7e3T7Hus1bqXYc/zEIYhPM9DXdeo6/retQMp7p6/acw3AP925r864DhO6ziOD2AJ4AvAZZS3N/53OWCMGfwfw8/Pz9%2Be5/0FYOk4jj0cAP4Bji4CspmQXcoAAAAASUVORK5CYII=)](https://hermesagent.com)

### IDEs & editores

[![Antigravity](https://img.shields.io/badge/Antigravity-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://antigravity.google/)
[![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTkuNCAxNi42IDQuOCAxMmw0LjYtNC42TDggNmwtNiA2IDYgNnptNS4yIDAgNC42LTQuNi00LjYtNC42TDE2IDZsNiA2LTYgNnoiLz48L3N2Zz4=)](https://code.visualstudio.com/)
[![Visual Studio](https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTkuNCAxNi42IDQuOCAxMmw0LjYtNC42TDggNmwtNiA2IDYgNnptNS4yIDAgNC42LTQuNi00LjYtNC42TDE2IDZsNiA2LTYgNnoiLz48L3N2Zz4=)](https://visualstudio.microsoft.com/)
[![JetBrains Rider](https://img.shields.io/badge/JetBrains_Rider-000000?style=for-the-badge&logo=jetbrains&logoColor=white)](https://www.jetbrains.com/rider/)

### Ferramentas de banco

[![SQL Server Management Studio](https://img.shields.io/badge/SSMS-CC2927?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PGVsbGlwc2UgY3g9IjEyIiBjeT0iNSIgcng9IjgiIHJ5PSIzIi8+PHBhdGggZD0iTTQgOC41djNjMCAxLjcgMy42IDMgOCAzczgtMS4zIDgtM3YtM2MtMS42IDEuMi00LjYgMS44LTggMS44UzUuNiA5LjcgNCA4LjV6Ii8+PHBhdGggZD0iTTQgMTV2M2MwIDEuNyAzLjYgMyA4IDNzOC0xLjMgOC0zdi0zYy0xLjYgMS4yLTQuNiAxLjgtOCAxLjhTNS42IDE2LjIgNCAxNXoiLz48L3N2Zz4=)](https://learn.microsoft.com/sql/ssms/)
[![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=for-the-badge&logo=dbeaver&logoColor=white)](https://dbeaver.io/)
[![pgAdmin](https://img.shields.io/badge/pgAdmin-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.pgadmin.org/)

### Terminal & runtime

[![Starship](https://img.shields.io/badge/Starship-FF4081?style=for-the-badge&logo=starship&logoColor=white)](https://starship.rs/)
[![Docker Desktop](https://img.shields.io/badge/Docker_Desktop-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/products/docker-desktop/)

---

</details>

<details>
<summary><b>📋 Gestão de projetos</b></summary>

### Planejamento & acompanhamento

[![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)](https://www.atlassian.com/software/jira)
[![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=for-the-badge&logo=confluence&logoColor=white)](https://www.atlassian.com/software/confluence)
[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D4?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTAgOC44NzdMMi4yNDcgNS45MWw4LjQwNS0zLjQxNlYuMDIybDcuMzcgNS4zOTNMMi45NjYgOC4zMzh2OC4yMjVMMCAxNS43MDd6bTI0LTQuNDV2MTQuNjUxbC01Ljc1MyA0LjktOS4zMDMtMy4wNTd2My4wNTZsLTUuOTc4LTcuNDE2IDE1LjA1NyAxLjc5OFY1LjQxNXoiLz48L3N2Zz4=)](https://azure.microsoft.com/products/devops)
[![Google Keep](https://img.shields.io/badge/Google_Keep-FFBB00?style=for-the-badge&logo=googlekeep&logoColor=black)](https://keep.google.com/)

### Documentação

[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](https://commonmark.org/)
[![MDX](https://img.shields.io/badge/MDX-1B1F24?style=for-the-badge&logo=mdx&logoColor=white)](https://mdxjs.com/)

---

</details>

<details>
<summary><b>📚 Aprendizado & Comunidade</b></summary>

### Aprendizado Contínuo

- [curso.dev](https://curso.dev) → Melhor curso de IA e WEB, sem enrolação e com didática incrível
- [balta.io](https://balta.io) → Universo .NET
- [Anthropic](https://academy.claude.com/) → Cursos de IA

### Dicas para seu Perfil GitHub

- [Header do perfil](https://leviarista.github.io/github-profile-header-generator/)
- [Escudos de tecnologia](https://shields.io/)
- [Estatísticas e cards](https://github.com/anuraghazra/github-readme-stats)
- [Troféus & Games](https://profile-readme-generator.com/)

### Recomendações de conteúdo

#### Pedagógico

- [Filipe Deschamps](https://www.youtube.com/@FilipeDeschamps) → Ensina JS e web dev com narrativa cinematográfica e didática impecável
- [Andre Balta](https://www.youtube.com/@baltaio) → Referência em .NET, C# e integração com LLMs
- [CFTV](https://www.youtube.com/@codigofontetv) → Gabriel Fróes e Vanessa Weber cobrem notícias e conceitos de tecnologia de forma acessível
- [Renato Augusto](https://www.youtube.com/@RenatoAugustoTech) → Referência em Arquitetura de Sistemas

#### Pensamento de Design UI/UX

- [Ryan Dutra](https://www.youtube.com/designfromhuman) → Filosofia, psicologia e tomadas de decisão aplicadas ao design
- [Maiane Gabriele](https://www.youtube.com/@maianegabrielle) → Cursos gratuitos de Figma, revisões de UI/UX e análise de erros de design na prática
- [Andrey Knabbenn](https://www.youtube.com/@andreyknabbenn) → Tutoriais práticos de UI/UX, Figma e design de produto
- [Kole Jain](https://www.youtube.com/@KoleJain) → Dicas avançadas de UI/UX e web design com foco em SaaS e freelancing

#### Raiz e ácidos

- [Fábio Akita](https://www.youtube.com/@Akitando) → Fala e prova por A + B, direto e sem filtro
- [Mano Deyvin](https://www.youtube.com/@manodeyvin) → Dicas, comentários ácidos e cotidiano de programação
- [Lucas Montano](https://www.youtube.com/@lucasmontano) → Comenta assuntos atuais da programação com viés raiz

#### Inteligência Artificial e LLM

- [Igor Oliveira](https://www.youtube.com/channel/UCVttJS9LLVAN6cdApvXJnZQ) → Testa e compara modelos de IA: local, open source e integrado em projetos
- [Pasquadev](https://www.youtube.com/@pasquadev) → Desenvolvimento orientado a specs (SDD) e agentes de IA no fluxo real de trabalho
- [Deborah Folloni](https://www.youtube.com/@deborahfolloni) → Construção de produtos com IA por uma founder com exit, incluindo vibe coding responsável

</details>

---

# 📫 Contato

<p align="left">
  <a href="mailto:contato@thiagocaja.dev"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMiA2YzAtMS4xLS45LTItMi0ySDRDMi45IDQgMiA0LjkgMiA2djEyYzAgMS4xLjkgMiAyIDJoMTZjMS4xIDAgMi0uOSAyLTJWNnptLTIgMC04IDUtOC01aDE2em0wIDEySDRWOGw4IDUgOC01djEweiIvPjwvc3ZnPg==&logoColor=white" alt="Email" /></a>
  <a href="https://linkedin.com/in/thiagocajadev"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUySDE2Ljg5di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzktMS44NTItMy4wMzktMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2OUgxMC4zNTRWOUgxMi4zNTRWMTBhLjA0OS4wNDkgMCAwIDAgLjA0OSAwYy40NzctLjkgMS42MzctMS44NTIgMy4zNy0xLjg1MiAzLjYwMSAwIDQuMjY4IDIuMzcgNC4yNjggNS40NTV2Ni4yODh6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjMuOTI1IDIuMDYzIDIuMDYzIDAgMS4xMzktLjkyMyAyLjA2NS0yLjA2MyAyLjA2NXpNNy4xMTkgMjAuNDUySDMuNTU0VjloMy41NjV2MTEuNDUyWiIvPjwvc3ZnPg==&logoColor=white" alt="LinkedIn" /></a>
</p>

# 📈 Estatísticas

<div>
  <img align="center" src="https://visitor-badge.laobi.icu/badge?page_id=thiagocajadev.thiagocajadev&left_color=dodgerblue&right_color=slategray" alt="Visitor Counter" />
</div>
<br>

<span>
  <img height="200" src="https://github-readme-stats-v1-thiagocajadev.vercel.app/api?username=thiagocajadev&include_all_commits=true&show=prs_merged_percentage&hide=contribs&show_icons=true&hide_border=true&theme=github_dark_dimmed&rank_icon=github&cache_seconds=604800" alt="Estatísticas do GitHub de Thiago Cajá" />
</span>
<span>
  <img height="200" src="https://github-readme-stats-v1-thiagocajadev.vercel.app/api/top-langs?username=thiagocajadev&layout=compact&langs_count=8&card_width=370&hide_border=true&theme=github_dark_dimmed&cache_seconds=604800" alt="Linguagens mais usadas por Thiago Cajá no GitHub" />
</span>
<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/thiagocajadev/thiagocajadev/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/thiagocajadev/thiagocajadev/output/pacman-contribution-graph.svg">
  <img alt="pacman contribution graph" src="https://raw.githubusercontent.com/thiagocajadev/thiagocajadev/output/pacman-contribution-graph.svg">
</picture>

# 📌 Projetos em Destaque

[![Spec-Driven Guide](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=spec-driven-guide&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/spec-driven-guide)
[![Flex Patchbay](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=flex-patchbay&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/flex-patchbay)
[![Simulador Reforma Tributária Core](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=simulador-reforma-tributaria-core&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/simulador-reforma-tributaria-core)
[![Code Style](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=code-style&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/code-style)
[![DoDocs](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=do-docs&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/do-docs)
[![PayCheck BR](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=PayCheckBR&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/PayCheckBR)
[![Clone TabNews](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=clone-tabnews&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/clone-tabnews)
[![MVP Finance Dashboard](https://github-readme-stats-v1-thiagocajadev.vercel.app/api/pin/?username=thiagocajadev&repo=mvp-finance-dashboard&description_lines_count=2&hide_border=true&theme=discord_old_blurple&cache_seconds=604800)](https://github.com/thiagocajadev/mvp-finance-dashboard)

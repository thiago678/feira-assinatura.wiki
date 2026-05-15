<html>
<body>
<!--StartFragment--><html><head></head><body><h1>N2 — Atividade PRJ 3 — Implementação do Cenário do Caso de Uso</h1>
<p>Implementação em Java do caso de uso <strong>Assinar Serviço de Feira</strong> seguindo o Diagrama de Sequência UML entregue na N1. Esta página consolida toda a documentação do projeto N2: arquitetura, correspondência diagrama ↔ código, instruções de execução e estrutura da persistência.</p>
<h2>Sumário</h2>
<ol>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#vis%C3%A3o-geral">Visão geral</a></li>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#tecnologias">Tecnologias</a></li>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#estrutura-do-reposit%C3%B3rio">Estrutura do repositório</a></li>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#arquitetura-bce">Arquitetura BCE</a></li>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#correspond%C3%AAncia-diagrama--c%C3%B3digo">Correspondência diagrama ↔ código</a></li>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#como-rodar">Como rodar</a></li>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#persist%C3%AAncia-csv">Persistência CSV</a></li>
<li><a href="https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#v%C3%ADdeo-de-apresenta%C3%A7%C3%A3o">Vídeo de apresentação</a></li>
</ol>
<hr>
<h2>Visão geral</h2>
<p>O Santa Xepa permite que o usuário se cadastre via verificação SMS, escolha um plano de assinatura, monte sua cesta semanal selecionando frutas, legumes e verduras a partir do catálogo disponível, informe endereço e preferências de entrega e finalize o pagamento via cartão de crédito — recebendo um protocolo de confirmação e a previsão da primeira entrega.</p>
<p>A implementação traduz fielmente o <strong>Diagrama de Sequência UML</strong> da fase de análise e design, seguindo o padrão arquitetural <strong>Boundary-Controller-Entity (BCE)</strong>.</p>
<p><strong>Caso de uso:</strong> Assinar Serviço de Feira
<strong>Ator primário:</strong> Assinante
<strong>Ator secundário:</strong> Operadora de Cartão (sistema externo)</p>
<h2>Tecnologias</h2>
<ul>
<li><strong>Java 11+</strong> — linguagem orientada a objetos</li>
<li><strong>Spring Boot</strong> — framework do backend web (versão com interface gráfica)</li>
<li><strong>CSV</strong> — persistência em arquivos planos na pasta <code>/data</code></li>
</ul>
<h2>Estrutura do repositório</h2>
<pre><code>feira-assinatura/
├── data/                       arquivos CSV gerados em runtime
├── docs/
│   ├── diagramas/              .drawio (classes, sequência)
│   └── storyboard/             protótipo de telas (Figma)
├── src/santaxepa/
│   ├── Main.java
│   ├── boundary/
│   │   └── GuiSantaXepa.java       boundary console
│   ├── controller/
│   │   └── CtlSantaXepa.java
│   ├── entity/                 15 entidades de domínio
│   ├── enums/                  8 enums de status/tipo
│   └── persistence/
│       └── ArquivoCSV.java
└── santa-xepa-spring/          projeto web Spring Boot (ApiController.java)
</code></pre>
<hr>
<h2>Arquitetura BCE</h2>
<p>O padrão <strong>Boundary-Controller-Entity</strong> é uma evolução do MVC voltada para sistemas orientados a casos de uso. Define três responsabilidades bem isoladas:</p>

Camada | Responsabilidade | No projeto
-- | -- | --
Boundary | Tradução entre o mundo externo (usuário, sistemas externos) e o sistema. Concentra toda a lógica de I/O. | GuiSantaXepa (console) e ApiController (REST)
Controller | Orquestração do caso de uso. Coordena entidades sem conter regras de negócio próprias. | CtlSantaXepa
Entity | Representação do domínio com regras de negócio invariantes. Não conhece nem boundary nem controller. | 15 classes em entity/


<h4><code>entregas.csv</code></h4>
<pre><code>id;idAssinatura;numeroProtocolo;codigoRastreio;status;dataEntregaPrevista;endereco;preferencia;dataCriacao
</code></pre>
<h4><code>historico.csv</code></h4>
<p>Auditoria de mudanças de estado — preenchido pela classe <code>HistoricoStatus</code>.</p>
<pre><code>idHistorico;idAssinatura;entidade;statusAnterior;statusNovo;motivo;responsavel;dataAlteracao
</code></pre>
<p><strong>Exemplo de evolução de uma assinatura:</strong></p>
<pre><code>H01;A01;Assinatura;null;AGUARDANDO_APROVACAO;Criação da assinatura;sistema;2026-05-13 21:35:02
H02;A01;Assinatura;AGUARDANDO_APROVACAO;APROVADA;Pagamento aprovado;operadora;2026-05-13 21:35:14
</code></pre>
<h3>Vinculação entre arquivos</h3>
<p>Os arquivos se relacionam por chaves estrangeiras simples (strings de ID):</p>
<pre><code>assinantes.csv
   └─ id ──┐
           │
assinaturas.csv ──── idAssinante
   └─ id ──┬──────┬───────┬─────────┐
           │      │       │         │
cestas.csv │      │       │         │
   └─ idCesta ─── idAssinatura      │
                  │       │         │
itens_cesta.csv ──┘       │         │
                          │         │
pagamentos.csv ── idAssinatura      │
                          │         │
entregas.csv ──── idAssinatura      │
                                    │
historico.csv ───────────── idAssinatura
</code></pre>
<hr>
<h2>Vídeo de apresentação</h2>
<p>🎬 <a href="https://www.youtube.com/watch?v=0ZbqSzS7Esc">Assistir no YouTube</a></p></body></html><!--EndFragment-->
</body>
</html># N2 — Atividade PRJ 3 — Implementação do Cenário do Caso de Uso

Implementação em Java do caso de uso **Assinar Serviço de Feira** seguindo o Diagrama de Sequência UML entregue na N1. Esta página consolida toda a documentação do projeto N2: arquitetura, correspondência diagrama ↔ código, instruções de execução e estrutura da persistência.

## Sumário

1. [[Visão geral](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#vis%C3%A3o-geral)](#visão-geral)
2. [[Tecnologias](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#tecnologias)](#tecnologias)
3. [[Estrutura do repositório](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#estrutura-do-reposit%C3%B3rio)](#estrutura-do-repositório)
4. [[Arquitetura BCE](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#arquitetura-bce)](#arquitetura-bce)
5. [[Correspondência diagrama ↔ código](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#correspond%C3%AAncia-diagrama--c%C3%B3digo)](#correspondência-diagrama--código)
6. [[Como rodar](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#como-rodar)](#como-rodar)
7. [[Persistência CSV](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#persist%C3%AAncia-csv)](#persistência-csv)
8. [[Vídeo de apresentação](https://claude.ai/chat/1dfa1209-09aa-4d6f-904e-dd08e207402b#v%C3%ADdeo-de-apresenta%C3%A7%C3%A3o)](#vídeo-de-apresentação)

---

## Visão geral

O Santa Xepa permite que o usuário se cadastre via verificação SMS, escolha um plano de assinatura, monte sua cesta semanal selecionando frutas, legumes e verduras a partir do catálogo disponível, informe endereço e preferências de entrega e finalize o pagamento via cartão de crédito — recebendo um protocolo de confirmação e a previsão da primeira entrega.

A implementação traduz fielmente o **Diagrama de Sequência UML** da fase de análise e design, seguindo o padrão arquitetural **Boundary-Controller-Entity (BCE)**.

**Caso de uso:** Assinar Serviço de Feira
**Ator primário:** Assinante
**Ator secundário:** Operadora de Cartão (sistema externo)

## Tecnologias

- **Java 11+** — linguagem orientada a objetos
- **Spring Boot** — framework do backend web (versão com interface gráfica)
- **CSV** — persistência em arquivos planos na pasta `/data`

## Estrutura do repositório

```
feira-assinatura/
├── data/                       arquivos CSV gerados em runtime
├── docs/
│   ├── diagramas/              .drawio (classes, sequência)
│   └── storyboard/             protótipo de telas (Figma)
├── src/santaxepa/
│   ├── Main.java
│   ├── boundary/
│   │   └── GuiSantaXepa.java       boundary console
│   ├── controller/
│   │   └── CtlSantaXepa.java
│   ├── entity/                 15 entidades de domínio
│   ├── enums/                  8 enums de status/tipo
│   └── persistence/
│       └── ArquivoCSV.java
└── santa-xepa-spring/          projeto web Spring Boot (ApiController.java)
```

---

## Arquitetura BCE

O padrão **Boundary-Controller-Entity** é uma evolução do MVC voltada para sistemas orientados a casos de uso. Define três responsabilidades bem isoladas:

| Camada | Responsabilidade | No projeto |
|--------|------------------|-----------|
| **Boundary** | Tradução entre o mundo externo (usuário, sistemas externos) e o sistema. Concentra toda a lógica de I/O. | `GuiSantaXepa` (console) e `ApiController` (REST) |
| **Controller** | Orquestração do caso de uso. Coordena entidades sem conter regras de negócio próprias. | `CtlSantaXepa` |
| **Entity** | Representação do domínio com regras de negócio invariantes. Não conhece nem boundary nem controller. | 15 classes em `entity/` |

A separação rígida entre Boundary e Controller permite **substituir a interface** sem alterar uma linha do controller ou das entidades. No projeto isso ficou evidente: temos duas boundaries diferentes (console e web REST) consumindo exatamente o mesmo `CtlSantaXepa`. A boundary é a única camada que conhece o mecanismo de I/O; toda a lógica de negócio permanece encapsulada no controller e nas entidades.

### Diagrama de Classes de Projeto

O modelo contempla **15 classes de domínio** identificadas no refinamento da N1, com atributos, métodos, visibilidades, multiplicidades e relacionamentos.

> Imagem: anexar `Diagrama de classes N2 Final.drawio` exportado como PNG

| # | Classe | Categoria | Responsabilidade |
|---|--------|-----------|-----------------|
| 1 | `Assinante` | Núcleo | Cliente do serviço |
| 2 | `VerificacaoSMS` | Segurança | Validação de telefone |
| 3 | `Assinatura` | Núcleo | Contrato ativo |
| 4 | `Planos` | Regras de Negócio | Catálogo comercial |
| 5 | `Pagamento` | Financeiro | Transação |
| 6 | `CartaoCredito` | Financeiro | Método de pagamento |
| 7 | `Cesta` | Produto | Cesta da semana |
| 8 | `ItemCesta` | Produto | Associação Cesta–Catálogo |
| 9 | `ItemCatalogo` | Produto | Item disponível na semana |
| 10 | `Produto` | Produto | Catálogo base |
| 11 | `CatalogoProdutos` | Produto | Gestão semanal |
| 12 | `Endereco` | Logística | Local de entrega |
| 13 | `Entrega` | Logística | Operação logística |
| 14 | `PreferenciaEntrega` | Logística | Customização do cliente |
| 15 | `HistoricoStatus` | Auditoria | Logs de transição de estado |

### Principais decisões de modelagem

- **Encapsulamento:** atributos privados (`-`) acessados via métodos públicos (`+`) para preservar a integridade do estado.
- **Composição vs. Agregação:**
  - `Assinatura → Cesta` é **composição** — a Cesta não existe sem a Assinatura.
  - `Assinatura → Endereco` é **agregação** — o Endereço pode existir independentemente.
- **Uso de enums:** `StatusAssinatura`, `StatusPagamento`, `StatusCesta`, `StatusEntrega`, `StatusVerificacao`, `StatusAssinante`, `MetodoDePagamento` e `TipoProduto` substituem strings soltas, eliminando inconsistências.
- **Separação `ItemCatalogo` × `ItemCesta`:** desacopla o catálogo semanal das cestas já confirmadas, permitindo evolução do catálogo sem impacto retroativo.
- **`HistoricoStatus` transversal:** centraliza a auditoria de mudanças de estado de todas as entidades, aplicando o princípio da Responsabilidade Única.
- **Segurança em `CartaoCredito`:** o atributo `numCartaoMascarado` armazena apenas os últimos dígitos, em conformidade com o PCI DSS — o número real fica tokenizado no gateway.

### Padrões aplicados

- **Padrão MVC (BCE):** boundary e controller isolam a interface da lógica de domínio.
- **Padrão Controller (GRASP):** o `ctlSantaXepa` concentra a coordenação do caso de uso, evitando acoplamento direto entre a GUI e as entidades.
- **Criação explícita com `<<create>>`:** instanciação visível no diagrama para `Cesta`, `ItemCesta`, `Endereco`, `PreferenciaEntrega`, `Assinatura`, `MetodoPagamento`, `Pagamento` e `Entrega`.

---

## Correspondência diagrama ↔ código

### Estereótipo UML ↔ Classe Java

| Estereótipo do diagrama | Classe Java |
|-------------------------|-------------|
| `«boundary» guiSantaXepa` | `GuiSantaXepa.java` / `ApiController.java` |
| `«controller» ctlSantaXepa` | `CtlSantaXepa.java` |
| `«entity» Assinante` | `Assinante.java` |
| `«entity» VerificacaoSMS` | `VerificacaoSMS.java` |
| `«entity» Assinatura` | `Assinatura.java` |
| `«entity» Planos` | `Planos.java` |
| `«entity» Pagamento` | `Pagamento.java` |
| `«entity» CartaoCredito` | `CartaoCredito.java` |
| `«entity» Cesta` | `Cesta.java` |
| `«entity» ItemCesta` | `ItemCesta.java` |
| `«entity» ItemCatalogo` | `ItemCatalogo.java` |
| `«entity» Produto` | `Produto.java` |
| `«entity» CatalogoProdutos` | `CatalogoProdutos.java` |
| `«entity» Endereco` | `Endereco.java` |
| `«entity» Entrega` | `Entrega.java` |
| `«entity» PreferenciaEntrega` | `PreferenciaEntrega.java` |
| `«entity» HistoricoStatus` | `HistoricoStatus.java` |

### Enums

| Enum | Arquivo |
|------|---------|
| `StatusAssinante` | `StatusAssinante.java` |
| `StatusAssinatura` | `StatusAssinatura.java` |
| `StatusCesta` | `StatusCesta.java` |
| `StatusEntrega` | `StatusEntrega.java` |
| `StatusPagamento` | `StatusPagamento.java` |
| `StatusVerificacao` | `StatusVerificacao.java` |
| `TipoProduto` | `TipoProduto.java` |
| `MetodoDePagamento` | `MetodoDePagamento.java` |

### Diagrama de Sequência

> Imagem: anexar `diagrama_sequencia.drawio` exportado como PNG

#### Participantes

- **Assinante** — ator primário que inicia o caso de uso
- **guiSantaXepa** — «boundary» — interface gráfica do sistema
- **ctlSantaXepa** — «controller» — orquestra a lógica entre boundary e entidades
- **Operadora Cartão** — ator secundário externo
- **Entidades:** `VerificacaoSMS`, `Planos`, `CatalogoProdutos`, `ItemCatalogo`, `Produto`, `Cesta`, `ItemCesta`, `Endereco`, `PreferenciaEntrega`, `Assinatura`, `MetodoPagamento`, `Pagamento`, `Entrega`

#### Fase 1 — Verificação de telefone (msgs 0–4)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 0 | `informarCelular()` | Assinante → guiSantaXepa |
| 1 | `validarNumero()` | guiSantaXepa → ctlSantaXepa |
| 2 | `enviarCodigoSMS()` | ctlSantaXepa → :VerificacaoSMS |
| 3 | `informarCodigoSMS()` | Assinante → guiSantaXepa |
| 4 | `validarCodigoConfirmacao()` | guiSantaXepa → ctlSantaXepa |
| 4.1 | `validarCodigo()` | ctlSantaXepa → :VerificacaoSMS |
| ↩ | `return: codigoValido` | :VerificacaoSMS → ctlSantaXepa |

#### Fase 2 — Seleção de plano (msgs 5–8)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 5 | `buscarPlanos()` | ctlSantaXepa → :Planos |
| ↩ | `return: listaPlanos` | :Planos → ctlSantaXepa |
| 6 | `exibirPlanos()` | ctlSantaXepa → guiSantaXepa |
| 7 | `selecionarPlano()` | Assinante → guiSantaXepa |
| 8 | `confirmarPlano()` | guiSantaXepa → ctlSantaXepa |

#### Fase 3 — Criação da Cesta (msg 9)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 9 | `<<create>>` | ctlSantaXepa → :Cesta |

#### Fase 4 — Montagem: Frutas (msgs 10–14)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 10 | `buscarCatalogoSemanal(fruta)` | ctlSantaXepa → :CatalogoProdutos |
| 10.1 | `verificarFrutasDisponiveis()` | :CatalogoProdutos → :ItemCatalogo |
| 10.2 | `buscarDetalhesProduto()` | :ItemCatalogo → :Produto |
| ↩ | `return: listaFrutas` | :CatalogoProdutos → ctlSantaXepa |
| 11 | `exibirItensCatalogoFrutas()` | ctlSantaXepa → guiSantaXepa |
| 12 | `selecionarFrutas()` | Assinante → guiSantaXepa |
| 13 | `confirmarFrutas()` | guiSantaXepa → ctlSantaXepa |
| 14 | `adicionarItemCesta(frutas)` | ctlSantaXepa → :Cesta |
| 14.1 | `<<create>>` | :Cesta → :ItemCesta |

#### Fase 5 — Montagem: Legumes (msgs 15–19)

Mesmo fluxo da Fase 4, agora invocando `verificarLegumesDisponiveis()` e gerando novos `ItemCesta`.

#### Fase 6 — Montagem: Verduras (msgs 20–24)

Mesmo fluxo, com `verificarVerdurasDisponiveis()`.

#### Fase 7 — Endereço, Preferências e Assinatura (msgs 25–31)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 25 | `exibirCestaESolicitarEnderecoEPreferencias()` | ctlSantaXepa → guiSantaXepa |
| 26 | `informarEnderecoEPreferencias()` | Assinante → guiSantaXepa |
| 27 | `confirmarCestaEEndereco()` | guiSantaXepa → ctlSantaXepa |
| 28 | `<<create>>(dadosEndereco)` | ctlSantaXepa → :Endereco |
| 29 | `<<create>>(preferencias)` | ctlSantaXepa → :PreferenciaEntrega |
| 30 | `<<create>>(plano, cesta, endereco, pref)` | ctlSantaXepa → :Assinatura |
| 31 | `mudarStatus(aguardandoAprovacao)` | ctlSantaXepa → :Assinatura |

#### Fase 8 — Pagamento (msgs 32–38)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 32 | `exibirTotalESolicitarPagamento()` | ctlSantaXepa → guiSantaXepa |
| 33 | `informarDadosCartao()` | Assinante → guiSantaXepa |
| 34 | `processarPagamento(dadosCartao)` | guiSantaXepa → ctlSantaXepa |
| 35 | `<<create>>(dadosCartao)` | ctlSantaXepa → :MetodoPagamento |
| 36 | `validarPagamento(metodoPagamento)` | ctlSantaXepa → Operadora Cartão |
| ↩ | `return: aprovado` | Operadora Cartão → ctlSantaXepa |
| 37 | `<<create>>(metodoPagamento)` | ctlSantaXepa → :Pagamento |
| 38 | `mudarStatus(aprovado)` | ctlSantaXepa → :Assinatura |

#### Fase 9 — Entrega e confirmação (msgs 39–41)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 39 | `gerarNumeroProtocolo()` | ctlSantaXepa → :Assinatura |
| ↩ | `return: numProtocolo` | :Assinatura → ctlSantaXepa |
| 40 | `<<create>>(numProtocolo, endereco, pref)` | ctlSantaXepa → :Entrega |
| ↩ | `return: dadosEntrega` | :Entrega → ctlSantaXepa |
| 41 | `exibirSucessoEProtocolo(dadosEntrega, numProtocolo)` | ctlSantaXepa → guiSantaXepa |
| ↩ | `return: confirmacao + numProtocolo` | guiSantaXepa → Assinante |

### Mensagens do Diagrama de Sequência ↔ Métodos do Controller

| # | Mensagem do diagrama | Método em `CtlSantaXepa` |
|---|---------------------|--------------------------|
| 1 | `validarNumero(telefone)` | `boolean validarNumero(String telefone)` |
| 2 | `enviarCodigoSMS()` | invocado dentro de `validarNumero` |
| 4 | `validarCodigoConfirmacao(codigo)` | `boolean validarCodigoConfirmacao(String codigo)` |
| 4.1 | `validarCodigo()` | invocado dentro de `validarCodigoConfirmacao` |
| 5 | `buscarPlanos()` | `List<Plano> buscarPlanos()` |
| 8 | `confirmarPlano(idPlano)` | `boolean confirmarPlano(String idPlano)` |
| 9 | `<<create>> Cesta` | `new Cesta(...)` dentro de `confirmarPlano` |
| 10 | `buscarCatalogoSemanal(tipo)` | `List<ItemCatalogo> buscarCatalogoSemanal(TipoProduto tipo)` |
| 14 | `adicionarItemCesta(item, qtd)` | `void adicionarItensCesta(String idItem, int qtd)` |
| 14.1 | `<<create>> ItemCesta` | `new ItemCesta(...)` dentro de `adicionarItensCesta` |
| 27 | `confirmarCestaEEndereco(end, pref)` | `Assinatura confirmarCestaEEndereco(Endereco, PreferenciaEntrega)` |
| 28 | `<<create>> Endereco` | construído na boundary e passado ao controller |
| 29 | `<<create>> PreferenciaEntrega` | construído na boundary e passado ao controller |
| 30 | `<<create>> Assinatura` | `new Assinatura(...)` dentro de `confirmarCestaEEndereco` |
| 31 | `mudarStatus(aguardandoAprovacao)` | `assinatura.mudarStatus(...)` |
| 34 | `processarPagamento(dadosCartao)` | `String processarPagamento(numero, titular, validade, bandeira)` |
| 35 | `<<create>> MetodoPagamento` | `new CartaoCredito(...)` dentro de `processarPagamento` |
| 36 | `validarPagamento()` | simulação interna de gateway |
| 37 | `<<create>> Pagamento` | `new Pagamento(...)` dentro de `processarPagamento` |
| 38 | `mudarStatus(aprovado)` | `assinatura.mudarStatus(...)` |
| 39 | `gerarNumeroProtocolo()` | invocado dentro de `processarPagamento` |
| 40 | `<<create>> Entrega` | `Entrega criarEntrega()` (chamada após pagamento aprovado) |

---

## Como rodar

### Pré-requisitos

- **Java 11** ou superior
- **Maven** (apenas para a versão web)

### Versão Console

Roda independente do Spring. Na pasta raiz do repositório:

**Compilar:**
```bash
find src -name "*.java" ! -path "*/santa-xepa-spring/*" > sources.txt
javac -d out -encoding UTF-8 @sources.txt
```

> O `! -path "*/santa-xepa-spring/*"` exclui o projeto Spring da compilação, evitando conflito entre os dois projetos.

**Executar:**
```bash
java -cp out com.santaxepa.Main
```

O fluxo no console é **idêntico ao da versão web** — mesmas mensagens do diagrama de sequência, mesma ordem, mesmos CSVs gerados em `/data`. A diferença é só a interface: texto no terminal em vez de telas no navegador.

### Versão Web (Spring Boot)

Na pasta do projeto Spring:

```bash
cd santa-xepa-spring
mvn spring-boot:run
```

Aguarde a mensagem indicando que o Tomcat embarcado subiu. Depois acesse a URL do Codespace (ou `http://localhost:8080` se estiver rodando local).

#### Fluxo no navegador

1. **Telefone** — digite um número com DDD
2. **SMS** — digite o código de verificação
3. **Plano** — escolha entre os planos disponíveis
4. **Catálogo** — selecione frutas, legumes e verduras dentro do limite do plano
5. **Resumo** — confirme a cesta
6. **Endereço** — preencha local e preferências de entrega
7. **Pagamento** — informe dados do cartão
8. **Confirmação** — receba o protocolo de assinatura

### Resetando o estado

Para começar do zero e limpar todos os CSVs:

```bash
rm data/*.csv          # Linux/Mac
del data\*.csv         # Windows
```

Os arquivos são recriados automaticamente quando o sistema precisa salvar algo.

---

## Persistência CSV

A persistência usa **arquivos CSV** na pasta `data/`, gerados em runtime pela classe `ArquivoCSV.java`. A escolha por CSV atende ao requisito da atividade (persistência em arquivo texto) e tem três vantagens didáticas:

- **Auditabilidade:** o conteúdo é legível sem ferramentas (qualquer editor abre)
- **Rastreabilidade:** cada operação grava uma linha — fácil reconstruir o que aconteceu
- **Zero dependência externa:** não exige driver de banco, ORM ou biblioteca de serialização

### Convenções

- **Separador:** ponto-e-vírgula (`;`) — escolhido para não conflitar com vírgulas em nomes/endereços
- **Encoding:** UTF-8
- **Cabeçalho:** gravado apenas se o arquivo está vazio (escrita em modo *append*)
- **Datas:** formato ISO-like `yyyy-MM-dd HH:mm:ss`

### Arquivos gerados

Após um fluxo completo (telefone → SMS → plano → cesta → endereço → pagamento aprovado), os seguintes arquivos existem em `data/`:

| Arquivo | O que armazena |
|---------|---------------|
| `assinantes.csv` | Dados do cliente cadastrado |
| `assinaturas.csv` | Contrato gerado |
| `cestas.csv` | Cesta semanal vinculada à assinatura |
| `itens_cesta.csv` | Itens individuais (frutas, legumes, verduras) selecionados |
| `pagamentos.csv` | Transação financeira processada |
| `entregas.csv` | Operação logística criada |
| `historico.csv` | Log de transições de estado da assinatura |

### Estrutura detalhada

#### `assinantes.csv`

```
id;telefone;status;telefoneCelularVerificado;dataCadastro
```

**Exemplo:**
```
AS01;(11) 99999-8888;ATIVO;true;2026-05-13 21:34:08
```

#### `assinaturas.csv`

```
id;idAssinante;telefone;nomePlano;valorMensal;status;numeroProtocolo;renovacaoAutomatica;dataInicio;dataProximaRenovacao;dataCriacao
```

#### `cestas.csv` + `itens_cesta.csv`

**`cestas.csv`:**
```
idCesta;idAssinatura;nome;status;totalItens;semanaReferencia;dataConfirmacao
```

**`itens_cesta.csv`:** uma linha por item da cesta.
```
idCesta;idItem;nomeProduto;tipoProduto;quantidade
```

**Exemplo:**
```
C01;IT01;Banana Prata;FRUTA;1
C01;IT02;Maçã Gala;FRUTA;1
C01;IT03;Mamão Papaia;FRUTA;1
C01;IT04;Cenoura;LEGUME;1
C01;IT05;Batata Inglesa;LEGUME;1
C01;IT06;Alface Crespa;VERDURA;1
C01;IT07;Rúcula;VERDURA;1
```

#### `pagamentos.csv`

```
id;idAssinatura;valor;statusPagamento;codigoAutorizacao;codigoTransacao;motivoRecusa;tentativas;bandeira;numCartaoMascarado;dataProcessamento
```

| Campo | Descrição |
|-------|-----------|
| `codigoAutorizacao` | Retornado pela operadora (simulado) |
| `codigoTransacao` | Identificador interno |
| `motivoRecusa` | Preenchido apenas em recusas |
| `numCartaoMascarado` | Apenas os últimos 4 dígitos (PCI DSS) |

#### `entregas.csv`

```
id;idAssinatura;numeroProtocolo;codigoRastreio;status;dataEntregaPrevista;endereco;preferencia;dataCriacao
```

#### `historico.csv`

Auditoria de mudanças de estado — preenchido pela classe `HistoricoStatus`.

```
idHistorico;idAssinatura;entidade;statusAnterior;statusNovo;motivo;responsavel;dataAlteracao
```

**Exemplo de evolução de uma assinatura:**
```
H01;A01;Assinatura;null;AGUARDANDO_APROVACAO;Criação da assinatura;sistema;2026-05-13 21:35:02
H02;A01;Assinatura;AGUARDANDO_APROVACAO;APROVADA;Pagamento aprovado;operadora;2026-05-13 21:35:14
```

### Vinculação entre arquivos

Os arquivos se relacionam por chaves estrangeiras simples (strings de ID):

```
assinantes.csv
   └─ id ──┐
           │
assinaturas.csv ──── idAssinante
   └─ id ──┬──────┬───────┬─────────┐
           │      │       │         │
cestas.csv │      │       │         │
   └─ idCesta ─── idAssinatura      │
                  │       │         │
itens_cesta.csv ──┘       │         │
                          │         │
pagamentos.csv ── idAssinatura      │
                          │         │
entregas.csv ──── idAssinatura      │
                                    │
historico.csv ───────────── idAssinatura
```

---

## Vídeo de apresentação

🎬 
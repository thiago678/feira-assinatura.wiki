# N2 - Diagrama de Classes e de Sequência

**Caso de uso:** Assinar Serviço de Feira

---

## Classes candidatas

A partir do refinamento do modelo de domínio realizado na N1, o diagrama de classes do N2 contempla as seguintes classes:

- **Assinante** (Cliente do serviço)
- **VerificacaoSMS** (Segurança / Validação de telefone)
- **Assinatura** (Contrato ativo)
- **Planos** (Regras de Negócio / Catálogo Comercial)
- **Pagamento** (Transação Financeira)
- **CartaoCredito** (Método de Pagamento)
- **Cesta** (Entrega do período)
- **ItemCesta** (Associação Cesta–Catálogo)
- **ItemCatalogo** (Item disponível na semana)
- **Produto** (Catálogo Base)
- **CatalogoProdutos** (Gestão Semanal)
- **Endereco** (Logística)
- **Entrega** (Operação Logística)
- **PreferenciaEntrega** (Customização do Cliente)
- **HistoricoStatus** (Auditoria / Logs)

---

## Diagrama de Classes

O diagrama abaixo representa o modelo de domínio completo, contemplando atributos, métodos, visibilidades, multiplicidades e os relacionamentos de associação, agregação e composição.



### Principais decisões de modelagem

- **Encapsulamento:** atributos privados (`-`) acessados via métodos públicos (`+`) para preservar a integridade do estado.
- **Composição vs. Agregação:** `Assinatura → Cesta` é composição (a Cesta não existe sem a Assinatura). `Assinatura → Endereco` é agregação (o Endereço pode existir independentemente).
- **Uso de enums:** `StatusAssinatura`, `StatusPagamento`, `StatusCesta`, `StatusEntrega`, `TipoPlano`, `TipoProduto`, `Periodicidade`, `DiaSemana` e `Turno` substituem strings soltas, eliminando inconsistências.
- **Separação `ItemCatalogo` × `ItemCesta`:** desacopla o catálogo semanal das cestas já confirmadas, permitindo evolução do catálogo sem impacto retroativo.
- **`HistoricoStatus` transversal:** centraliza a auditoria de mudanças de estado de todas as entidades, aplicando o princípio da Responsabilidade Única.
- **Segurança em `CartaoCredito`:** o atributo `numCartaoMascarado` armazena apenas os últimos dígitos, em conformidade com o PCI DSS — o número real fica tokenizado no gateway.

---

## Diagrama de Sequência

O diagrama de sequência abaixo ilustra o fluxo de interação entre os objetos durante o caso de uso **Assinar Serviço de Feira**, desde o cadastro do assinante até a confirmação da primeira entrega.

<img width="800" height="600" alt="Diagrama de classes N2 Final" src="https://github.com/user-attachments/assets/0b106442-77e4-46f0-9b0e-49d83e7eea5d" />


### Fluxo principal

1. O **Assinante** inicia o cadastro e dispara a `verificarCelular()`.
2. A classe **VerificacaoSMS** envia o código via `enviarCodigoSMS()` e valida o retorno com `validarCodigo()`.
3. Confirmado o telefone, o Assinante seleciona um **Plano** e o sistema cria a **Assinatura**.
4. A **Assinatura** dispara o **Pagamento**, que processa via **CartaoCredito** e retorna `aprovar()` ou `recusar()`.
5. Aprovado o pagamento, é gerada a **Cesta** semanal com base no **CatalogoProdutos** e nos **ItemCatalogo** disponíveis.
6. A **Entrega** é criada considerando o **Endereco** e a **PreferenciaEntrega** do assinante.
7. Cada transição de estado é registrada no **HistoricoStatus** via `registrarMudanca()`.

---

## Diagrama de Sequência

O diagrama de sequência abaixo ilustra o fluxo de interação entre os objetos durante o caso de uso **Assinar Serviço de Feira**, seguindo o padrão **MVC** com a separação entre interface (`«boundary» guiSantaXepa`), controle (`«controller» ctlSantaXepa`) e as entidades de domínio.

<img width="1000" height="800" alt="diagrama_sequencia_corrigido (1)" src="https://github.com/user-attachments/assets/cc5c1ea8-b238-48e6-b30e-e3cf0c86ec16" />


### Atores e objetos participantes

- **Assinante** — ator primário que inicia o caso de uso.
- **guiSantaXepa** — `«boundary»` — interface gráfica do sistema.
- **ctlSantaXepa** — `«controller»` — orquestra a lógica de negócio entre a GUI e as entidades.
- **Operadora Cartão** — ator secundário (sistema externo de validação financeira).
- **Entidades:** `VerificacaoSMS`, `Planos`, `CatalogoProdutos`, `ItemCatalogo`, `Produto`, `Cesta`, `ItemCesta`, `Endereco`, `PreferenciaEntrega`, `Assinatura`, `MetodoPagamento`, `Pagamento`, `Entrega`.

### Fluxo do caso de uso

#### Fase 1 — Verificação de telefone (mensagens 0–4)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 0 | `informarCelular()` | Assinante → guiSantaXepa |
| 1 | `validarNumero()` | guiSantaXepa → ctlSantaXepa |
| 2 | `enviarCodigoSMS()` | ctlSantaXepa → :VerificacaoSMS |
| 3 | `informarCodigoSMS()` | Assinante → guiSantaXepa |
| 4 | `validarCodigoConfirmacao()` | guiSantaXepa → ctlSantaXepa |
| 4.1 | `validarCodigo()` | ctlSantaXepa → :VerificacaoSMS |
| ↩ | `return: codigoValido` | :VerificacaoSMS → ctlSantaXepa |

#### Fase 2 — Seleção de plano (mensagens 5–8)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 5 | `buscarPlanos()` | ctlSantaXepa → :Planos |
| ↩ | `return: listaPlanos` | :Planos → ctlSantaXepa |
| 6 | `exibirPlanos()` | ctlSantaXepa → guiSantaXepa |
| 7 | `selecionarPlano()` | Assinante → guiSantaXepa |
| 8 | `confirmarPlano()` | guiSantaXepa → ctlSantaXepa |

#### Fase 3 — Criação da Cesta (mensagem 9)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 9 | `<<create>>` | ctlSantaXepa → :Cesta |

#### Fase 4 — Montagem da Cesta: Frutas (mensagens 10–14)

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

#### Fase 5 — Montagem da Cesta: Legumes (mensagens 15–19)

Mesmo fluxo da Fase 4, agora invocando `verificarLegumesDisponiveis()` e gerando novos `ItemCesta`.

#### Fase 6 — Montagem da Cesta: Verduras (mensagens 20–24)

Mesmo fluxo das fases anteriores, com `verificarVerdurasDisponiveis()`.

#### Fase 7 — Endereço, Preferências e Assinatura (mensagens 25–31)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 25 | `exibirCestaESolicitarEnderecoEPreferencias()` | ctlSantaXepa → guiSantaXepa |
| 26 | `informarEnderecoEPreferencias()` | Assinante → guiSantaXepa |
| 27 | `confirmarCestaEEndereco()` | guiSantaXepa → ctlSantaXepa |
| 28 | `<<create>>(dadosEndereco)` | ctlSantaXepa → :Endereco |
| 29 | `<<create>>(preferencias)` | ctlSantaXepa → :PreferenciaEntrega |
| 30 | `<<create>>(plano, cesta, endereco, pref)` | ctlSantaXepa → :Assinatura |
| 31 | `mudarStatus(aguardandoAprovacao)` | ctlSantaXepa → :Assinatura |

#### Fase 8 — Pagamento (mensagens 32–38)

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

#### Fase 9 — Geração da Entrega e confirmação (mensagens 39–41)

| # | Mensagem | Origem → Destino |
|---|----------|------------------|
| 39 | `gerarNumeroProtocolo()` | ctlSantaXepa → :Assinatura |
| ↩ | `return: numProtocolo` | :Assinatura → ctlSantaXepa |
| 40 | `<<create>>(numProtocolo, endereco, pref)` | ctlSantaXepa → :Entrega |
| ↩ | `return: dadosEntrega` | :Entrega → ctlSantaXepa |
| 41 | `exibirSucessoEProtocolo(dadosEntrega, numProtocolo)` | ctlSantaXepa → guiSantaXepa |
| ↩ | `return: confirmacao + numProtocolo` | guiSantaXepa → Assinante |

### Padrões aplicados

- **Padrão MVC:** `guiSantaXepa` (View) e `ctlSantaXepa` (Controller) isolam a interface da lógica de domínio.
- **Padrão Controller (GRASP):** o `ctlSantaXepa` concentra a coordenação do caso de uso, evitando acoplamento direto entre a GUI e as entidades.
- **Criação explícita com `<<create>>`:** instanciação visível no diagrama para `Cesta`, `ItemCesta`, `Endereco`, `PreferenciaEntrega`, `Assinatura`, `MetodoPagamento`, `Pagamento` e `Entrega`.

---

## Vídeo explicativo

https://www.youtube.com/watch?v=0ZbqSzS7Esc

---
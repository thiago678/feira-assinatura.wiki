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
- **Composição vs. Agregação:** `Ass
<img width="2581" height="2012" alt="Diagrama de classes N2 Final" src="https://github.com/user-attachments/assets/f71b0fd1-b3ef-4aa5-a74c-6915daecdc75" />
inatura → Cesta` é composição (a Cesta não existe sem a Assinatura). `Assinatura → Endereco` é agregação (o Endereço pode existir independentemente).
- **Uso de enums:** `StatusAssinatura`, `StatusPagamento`, `StatusCesta`, `StatusEntrega`, `TipoPlano`, `TipoProduto`, `Periodicidade`, `DiaSemana` e `Turno` substituem strings soltas, eliminando inconsistências.
- **Separação `ItemCatalogo` × `ItemCesta`:** desacopla o catálogo semanal das cestas já confirmadas, permitindo evolução do catálogo sem impacto retroativo.
- **`HistoricoStatus` transversal:** centraliza a auditoria de mudanças de estado de todas as entidades, aplicando o princípio da Responsabilidade Única.
- **Segurança em `CartaoCredito`:** o atributo `numCartaoMascarado` armazena apenas os últimos dígitos, em conformidade com o PCI DSS — o número real fica tokenizado no gateway.

---

## Diagrama de Sequência

O diagrama de sequência abaixo ilustra o fluxo de interação entre os objetos durante o caso de uso **Assinar Serviço de Feira**, desde o cadastro do assinante até a confirmação da primeira entrega.

<img width="2581" height="2012" alt="Diagrama de classes N2 Final" src="https://github.com/user-attachments/assets/0b106442-77e4-46f0-9b0e-49d83e7eea5d" />


### Fluxo principal

1. O **Assinante** inicia o cadastro e dispara a `verificarCelular()`.
2. A classe **VerificacaoSMS** envia o código via `enviarCodigoSMS()` e valida o retorno com `validarCodigo()`.
3. Confirmado o telefone, o Assinante seleciona um **Plano** e o sistema cria a **Assinatura**.
4. A **Assinatura** dispara o **Pagamento**, que processa via **CartaoCredito** e retorna `aprovar()` ou `recusar()`.
5. Aprovado o pagamento, é gerada a **Cesta** semanal com base no **CatalogoProdutos** e nos **ItemCatalogo** disponíveis.
6. A **Entrega** é criada considerando o **Endereco** e a **PreferenciaEntrega** do assinante.
7. Cada transição de estado é registrada no **HistoricoStatus** via `registrarMudanca()`.

---

## Vídeo explicativo

[https://www.youtube.com/watch?v=COLOCAR_ID_DO_VIDEO_AQUI](https://www.youtube.com/watch?v=COLOCAR_ID_DO_VIDEO_AQUI)

---

## Referências

- Diagrama de classes (arquivo fonte): [`[Diagrama_de_classes_N2_Final.drawio](https://claude.ai/chat/diagramas/Diagrama_de_classes_N2_Final.drawio)`](./diagramas/Diagrama_de_classes_N2_Final.drawio)
- Diagrama de sequência (arquivo fonte): [`[Diagrama_de_sequencia_N2.drawio](https://claude.ai/chat/diagramas/Diagrama_de_sequencia_N2.drawio)`](./diagramas/Diagrama_de_sequencia_N2.drawio)
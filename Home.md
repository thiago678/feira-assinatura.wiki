# Santa Xepa 🍍

Sistema de **assinatura semanal de hortifruti** desenvolvido para a disciplina **Projeto de Software** — Universidade Presbiteriana Mackenzie, Ciência da Computação.

## Sobre o sistema

O Santa Xepa permite que o usuário se cadastre via verificação SMS, escolha um plano de assinatura, monte sua cesta semanal selecionando frutas, legumes e verduras a partir do catálogo disponível, informe endereço e preferências de entrega e finalize o pagamento via cartão de crédito — recebendo um protocolo de confirmação e a previsão da primeira entrega.

A implementação traduz fielmente o **Diagrama de Sequência UML** da fase de análise e design, seguindo o padrão arquitetural **Boundary-Controller-Entity (BCE)**.

## Integrantes

| Nome | RA |
|------|----|
| Júlia de Oliveira Pestana | 10431863 |
| Thiago Azevedo Bezerra de Menezes | 10443581 |

**Disciplina:** Projeto de Software
**Professora:** Ana Claudia Rossi
**Turma:** 04N

## Tecnologias

- **Java 11+** — linguagem orientada a objetos
- **Spring Boot** — framework do backend web (versão com interface gráfica)
- **CSV** — persistência em arquivos planos na pasta `/data`

## Repositório

📦 [github.com/thiago678/feira-assinatura](https://github.com/thiago678/feira-assinatura)

## Como rodar

Veja a página [Como Rodar](Como-Rodar) para instruções detalhadas das duas versões:

- **Versão console** — `javac` + `java` direto no terminal
- **Versão web (Spring Boot)** — `mvn spring-boot:run` + interface no navegador

## Páginas da wiki

- [Diagramas UML](Diagramas-UML) — casos de uso, classes e sequência
- [Arquitetura BCE](Arquitetura-BCE) — padrão e correspondência diagrama ↔ código
- [Como Rodar](Como-Rodar) — pré-requisitos e execução
- [Persistência CSV](Persistencia-CSV) — estrutura dos arquivos gerados em `/data`

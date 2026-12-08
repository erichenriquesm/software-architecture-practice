# ADR 001 — Separar os cinco contextos em serviços com bancos próprios

## Status

Aceita e implementada.

## Contexto

O Lastro reúne identidade, carteira, gestão de ordens, casamento de ofertas e consultas de mercado. Cada contexto tem responsabilidades e carga próprias. [Design estratégico](../../sdd/02-design-estrategico.md#2-bounded-contexts--microserviços)

## Problema

Definir quais operações precisam dividir um modelo e uma transação e quais precisam evoluir ou escalar de forma independente.

## Alternativas consideradas

A especificação examina manter gestão de ordens e matching juntos, manter carteira e conta juntas e atender consultas de mercado no motor de matching. Também discute criar serviços próprios de catálogo e de notificação. A Q2 registra o banco único como ponto de partida da discussão sobre persistência. [Fronteiras dos contextos](../../sdd/02-design-estrategico.md#por-que-separar-assim-e-não-de-outro-jeito) · [Q2](../../sdd/10-decisoes.md#q2)

## Decisão

Manter `account`, `wallet`, `order`, `matching` e `market-data` como serviços, cada um responsável pelo próprio Postgres. O catálogo de mercados permanece como dado de referência.

## Justificativa

`order` atende HTTP e pode escalar horizontalmente. `matching` processa cada mercado sequencialmente para preservar a prioridade preço-tempo. `wallet` concentra as escritas concorrentes de saldo, e `market-data` absorve as consultas de mercado. O catálogo estático atende ao escopo de um único mercado. [Design estratégico](../../sdd/02-design-estrategico.md#por-que-separar-assim-e-não-de-outro-jeito)

## Consequências positivas

As fronteiras permitem ajustar separadamente a capacidade de consulta, escrita e processamento sequencial. Cada serviço controla as mudanças no próprio banco.

## Consequências negativas

Operações que atravessam serviços exigem mensagens e transações locais coordenadas. O ambiente precisa provisionar e operar vários bancos.

## Trade-offs

A independência de escala e de persistência custa coordenação distribuída. A ordem dentro de um mercado limita o paralelismo do matching naquele mercado.

## Condições para reconsiderar a decisão

Como critério de revisão futura, propõe-se reavaliar uma fronteira se os contextos passarem a exigir a mesma transação com frequência ou se a carga observada deixar de sustentar a separação.

# ADR 002 — Coordenar operações entre serviços com sagas coreografadas

## Status

Aceita e implementada.

## Contexto

Criação de carteira, colocação de ordem, liquidação e cancelamento atravessam serviços com transações locais. [Catálogo de sagas](../../sdd/06-sagas.md#4-catálogo-de-sagas)

## Problema

Coordenar os passos e compensar reservas quando uma ordem pendente expirar ou for cancelada.

## Alternativas consideradas

A especificação compara coreografia, em que os participantes reagem a eventos, e orquestração, em que um coordenador envia comandos e guarda o estado da saga. [Comparação na especificação](../../sdd/06-sagas.md#1-por-que-coreografia-e-não-orquestração)

## Decisão

Usar sagas coreografadas. Na colocação de ordem, `order` começa em `pending`, `wallet` reserva os fundos e `order` publica a aceitação que habilita o matching. A expiração ou o cancelamento da ordem pendente aciona a compensação da reserva. [Saga de colocação de ordem](../../sdd/06-sagas.md#s2--colocação-de-ordem-placeorder)

## Justificativa

Os fluxos especificados têm de dois a quatro passos e são lineares. A justificativa registrada é que um orquestrador acrescentaria um serviço sem regra própria. [Escolha da coreografia](../../sdd/06-sagas.md#1-por-que-coreografia-e-não-orquestração)

## Consequências positivas

Cada serviço conserva a responsabilidade por suas transações. Uma reserva pode ser liberada por compensação quando a ordem pendente é anulada.

## Consequências negativas

Há estados intermediários visíveis. Diagnosticar uma saga exige correlacionar eventos, e as compensações precisam lidar com entregas fora de ordem.

## Trade-offs

A coordenação distribuída simplifica a topologia para esses fluxos curtos e dispersa o acompanhamento do progresso entre os participantes.

## Condições para reconsiderar a decisão

A especificação prevê reavaliar a orquestração se uma saga passar de quatro participantes ou ganhar ramificações. [Critério registrado](../../sdd/06-sagas.md#1-por-que-coreografia-e-não-orquestração)

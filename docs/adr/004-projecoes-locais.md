# ADR 004 — Atender leituras entre contextos com projeções locais

## Status

Aceita e implementada.

## Contexto

`account` precisa exibir os saldos de `wallet`. `market-data` precisa responder por negócios, estatísticas e profundidade alimentados pelo `matching`. [Princípios de CQRS](../../sdd/01-principios.md#cqrs-e-tabelas-de-projeção)

## Problema

Atender consultas públicas sem somar a latência e a disponibilidade de outros serviços ao caminho de leitura.

## Alternativas consideradas

A especificação contrapõe projeção assíncrona e consulta síncrona. Para dados do livro, também compara snapshots versionados e deltas aplicados em sequência. [CQRS](../../sdd/01-principios.md#cqrs-e-tabelas-de-projeção) · [Livro de ofertas](../../sdd/03-mensageria.md#por-que-booksnapshot-e-não-deltas)

## Decisão

Ler de projeções locais alimentadas por eventos. Para saldos e livro, os eventos de estado carregam versão ou sequência. O gRPC fica como fallback quando a ausência de um dado bloqueia um comando, como quando `wallet` precisa confirmar a existência de uma conta. [Mapa de contextos](../../sdd/02-design-estrategico.md#regras-de-fronteira)

## Justificativa

Uma pequena defasagem é aceitável nessas consultas. Snapshots versionados permitem descartar eventos antigos, enquanto deltas do livro exigiriam aplicação na ordem exata. [Eventos de estado](../../sdd/03-mensageria.md#eventos-de-estado-para-projeções)

## Consequências positivas

Os modelos de consulta podem ser estruturados para a carga de leitura. Uma consulta pode continuar servindo a projeção local durante uma indisponibilidade do produtor.

## Consequências negativas

A leitura pode exibir estado defasado. O consumidor mantém dados derivados e precisa de um procedimento de reconstrução. [Q17](../../sdd/10-decisoes.md#q17)

## Trade-offs

As projeções trocam frescor imediato por autonomia de leitura. O snapshot reduz a dependência da ordem de entrega e aumenta o volume de dados por publicação.

## Condições para reconsiderar a decisão

A especificação prevê reconsiderar deltas com snapshots periódicos se o livro crescer muito. Como critério adicional, propõe-se reavaliar uma projeção quando seu atraso ultrapassar um requisito de frescor da consulta. [Critério registrado para o livro](../../sdd/03-mensageria.md#por-que-booksnapshot-e-não-deltas)

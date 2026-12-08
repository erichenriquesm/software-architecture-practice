# ADR 003 — Usar outbox e inbox transacionais na troca de eventos

## Status

Aceita e implementada.

## Contexto

Os serviços persistem estado no Postgres e propagam eventos pelo RabbitMQ. Uma entrega pode se repetir, inclusive após uma falha entre publicar e marcar a mensagem como publicada. [Mensageria](../../sdd/03-mensageria.md#5-outbox-e-inbox)

## Problema

Evitar que uma transação confirmada perca o evento correspondente ou que a reentrega reaplique um efeito.

## Alternativas consideradas

A especificação registra a solução adotada. Não foi encontrada comparação histórica com outros mecanismos de publicação ou deduplicação.

## Decisão

Gravar o evento no outbox junto com a mudança de estado. O relay publica com confirmação do broker. Na recepção, registrar a chave na inbox na mesma transação do efeito. Quando uma mensagem gera várias transações, usar uma chave por efeito. [Outbox e inbox](../../sdd/03-mensageria.md#5-outbox-e-inbox)

## Justificativa

A gravação conjunta mantém a intenção de publicação após o commit. A chave registrada junto com o efeito permite reconhecer uma reentrega mesmo quando parte do processamento já foi concluída. [Chaves por efeito](../../sdd/03-mensageria.md#inbox-consumidor)

## Consequências positivas

A publicação pode ser retomada após falha. O consumidor pode confirmar uma duplicata sem reaplicar o efeito registrado.

## Consequências negativas

Há tabelas e processos de relay para operar. Consumidores precisam escolher chaves de deduplicação coerentes com as transações que executam.

## Trade-offs

A entrega pelo menos uma vez preserva a capacidade de recuperação e transfere a deduplicação para a aplicação. O retry dentro da fila de matching preserva a prioridade e pode manter um mercado bloqueado durante uma falha transitória. [Fila do matching](../../sdd/03-mensageria.md#6-ordem-garantida-a-fila-do-matching)

## Condições para reconsiderar a decisão

Como critério de revisão futura, propõe-se reavaliar o relay se o atraso de publicação ou a carga das tabelas exceder os objetivos operacionais medidos.

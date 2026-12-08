# ADR 005 — Manter serviços em repositórios próprios com contratos por produtor

## Status

Aceita e implementada.

## Contexto

O backend começou com workspaces npm e pacotes compartilhados (`56f75e6`). O commit `14aa439` removeu esses pacotes, e `9b1d4fe` extraiu os serviços para repositórios próprios. [Layout dos repositórios](../../sdd/04-ambiente-docker.md)

## Problema

Dar a cada serviço condições de ser desenvolvido e verificado de forma independente e aproximar a organização do projeto de um cenário de trabalho com microsserviços.

## Alternativas consideradas

O histórico registra a passagem de um workspace com bibliotecas e contratos compartilhados para serviços autônomos no mesmo repositório. Em seguida, cada serviço passou a ter seu próprio repositório.

## Decisão

Manter um repositório por serviço e usar o guarda-chuva para especificação, infraestrutura e execução integrada. Cada serviço mantém seu build e código técnico. Produtores versionam os contratos que publicam, consumidores mantêm cópias, e a verificação no guarda-chuva compara as versões. [Princípios de independência](../../sdd/01-principios.md#6-código-compartilhado-não-há) · [Verificação de schemas](../../backend/scripts/check-schemas.ts)

## Justificativa

O desenvolvedor confirmou que preferiu repositórios separados para simular o trabalho de um time com microsserviços. A especificação exige builds independentes de arquivos e pacotes locais de outros serviços. [Princípios de independência](../../sdd/01-principios.md#6-código-compartilhado-não-há)

## Consequências positivas

Cada serviço pode manter seu ciclo de desenvolvimento e suas dependências. Os contratos publicados permanecem verificáveis através dos clones usados na execução integrada.

## Consequências negativas

Correções em código técnico semelhante podem precisar de aplicação em vários serviços. Alterações contratuais exigem atualizar o original e as cópias em repositórios distintos.

## Trade-offs

A autonomia de build vem com duplicação de código técnico e coordenação entre produtores e consumidores.

## Condições para reconsiderar a decisão

A especificação aponta um registro de contratos como evolução possível. Como critério de revisão futura, propõe-se avaliar essa evolução se a atualização manual das cópias se tornar uma fonte recorrente de divergências. [Verificação e evolução dos contratos](../../sdd/01-principios.md#6-código-compartilhado-não-há)

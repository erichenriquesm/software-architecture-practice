# ADR 006 — Servir o frontend separadamente com o edge dedicado à API

## Status

Aceita e implementada.

## Contexto

O Lastro usa um navegador como cliente e uma sessão em cookie. O frontend e o edge são executados separadamente no ambiente Docker. [Spec do frontend](../../sdd/09-frontend.md#2-stack) · [Sessão do usuário, Q4](../../sdd/10-decisoes.md#q4)

## Problema

Simular um API Gateway dedicado ao backend e manter a aplicação e suas chamadas HTTP na mesma origem do ponto de vista do navegador.

## Alternativas consideradas

`e35a5c2` registrou o arranjo anterior, com o frontend servido pelo edge. `630155f` registrou a mudança para o frontend em porta própria, com proxy das rotas de API.

## Decisão

Servir o frontend em porta própria. Em desenvolvimento, o Vite repassa as rotas de API ao edge. A imagem de produção usa seu nginx para o mesmo encaminhamento. O edge concentra o acesso à API. [Topologia do frontend](../../sdd/09-frontend.md#2-stack) · [Configuração do edge](../../backend/infra/edge/nginx.conf)

## Justificativa

O desenvolvedor confirmou que o objetivo da separação foi simular um API Gateway exclusivo do backend. `630155f` registra que o proxy preserva uma única origem e mantém o cookie `SameSite=Strict` em contexto de primeira parte. [Spec do frontend](../../sdd/09-frontend.md#2-stack)

## Consequências positivas

O papel do edge de API fica explícito. O navegador usa a mesma origem para a interface e a API, sem precisar de CORS nessa topologia.

## Consequências negativas

O proxy do frontend acrescenta uma etapa ao caminho HTTP. As configurações de desenvolvimento e produção precisam acompanhar as rotas da API.

## Trade-offs

A separação da entrega da interface dá ao edge a função de gateway de backend e põe o encaminhamento HTTP sob responsabilidade do frontend.

## Condições para reconsiderar a decisão

Como critério de revisão futura, propõe-se reavaliar a topologia se o frontend e a API precisarem ser servidos em origens públicas distintas ou se o ambiente de implantação assumir o encaminhamento.

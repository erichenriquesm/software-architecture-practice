# Registros de decisões arquiteturais

Este índice reúne os ADRs da plataforma Lastro. O [registro de decisões do SDD](../../sdd/10-decisoes.md) mantém as 17 decisões sobre as lacunas do objetivo, entre elas a [sessão e o JWT interno](../../sdd/10-decisoes.md#q4), a [idempotência das escritas](../../sdd/10-decisoes.md#q13) e a [reconstrução por republicação do produtor](../../sdd/10-decisoes.md#q17).

- [ADR 001 — Separar os cinco contextos em serviços com bancos próprios](001-contextos-e-bancos-por-servico.md)
- [ADR 002 — Coordenar operações entre serviços com sagas coreografadas](002-sagas-coreografadas.md)
- [ADR 003 — Usar outbox e inbox transacionais na troca de eventos](003-outbox-e-inbox.md)
- [ADR 004 — Atender leituras entre contextos com projeções locais](004-projecoes-locais.md)
- [ADR 005 — Manter serviços em repositórios próprios com contratos por produtor](005-repositorios-e-contratos-independentes.md)
- [ADR 006 — Servir o frontend separadamente com o edge dedicado à API](006-frontend-e-edge-da-api.md)

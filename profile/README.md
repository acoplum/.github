## Acoplum

Software aberto de governança de IA e ferramentas técnicas. Registramos decisões automatizadas, explicamos por que saíram assim e analisamos marcas sintéticas em texto.

95% dos consumidores esperam explicação sobre decisões de IA; 37% afirmam que suas empresas oferecem explicação ou raciocínio ([Zendesk](https://www.zendesk.com/au/blog/zip3-leading-in-the-ai-era-with-contextual-intelligence/)). No Brasil, o art. 20 da LGPD já garante o direito de revisão de decisões automatizadas, e o PL 2338/2023 (em tramitação na Câmara desde março de 2025) propõe o direito à explicação e à contestação. Construímos especificações e ferramentas abertas para essa camada.

### Projetos

| Projeto | O que faz | Licença | Estágio |
|---|---|---|---|
| **[spec-registro-decisao](https://github.com/acoplum/spec-registro-decisao)** | Formato canônico (JSON Schema 2020-12) e validador stdlib com 7 invariantes para registro de decisão automatizada | Apache-2.0 | Público (v0.1) |
| **[fatuus](https://github.com/acoplum/fatuus)** | Detecção determinística de marcas sintéticas (*slop*) e fingerprints Unicode (<5 ms), reescrita agêntica opcional e `SKILL.md` | Apache-2.0 | Público (em evolução) |
| **GlassBox** | SDK, CLI e widget HTML que consomem o registro de decisão e geram explicações fiéis ao titular (LGPD art. 20) | Apache-2.0 | Em preparação para publicação |
| **AgentLedger & TokenMeter** | Inventário de agentes, políticas como código, trilha append-only em SHA-256 e contabilidade de tokens/custo por tarefa | AGPL-3.0-only | Em preparação para publicação |

### Como funciona

Os projetos rodam na sua própria infraestrutura (self-hosted), sem limite de uso e sem telemetria obrigatória. Não existe versão paga nem serviço gerenciado.

A licença segue a camada do código: **Apache-2.0** em especificações, SDKs e no Fatuus (entra na sua aplicação sem contaminar seu código); **AGPL-3.0-only** em servidores self-hosted.

### Limites declarados

- **Não auditamos modelos.** Não avaliamos se o seu modelo é justo ou se tem viés. Registramos o que entrou, o que saiu e qual versão decidiu, amarrando a explicação a esses dados.
- **Não inventamos peso.** Quando `attribution_method` é `none`, listamos as variáveis consideradas sem atribuir ponderação individual.

### Contribuição

Pull requests em repositórios públicos passam por verificação automatizada de CLA no primeiro PR: o contribuidor registra o aceite comentando `Li e aceito o CLA da Acoplum` na thread do pull request.

Brasil · [acoplum.com](https://acoplum.com) · contato@acoplum.com

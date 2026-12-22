# Dream Share!

Plataforma premium para organizar a copropriedade e o compartilhamento de patrimônios, com transparência sobre propriedade, investimento, utilização, despesas e decisões.

> **Estado do projeto:** planejamento e documentação inicial. Nenhuma funcionalidade de produção foi implementada neste repositório até a criação deste documento.

## Comece por aqui

1. Leia [AGENTS.md](AGENTS.md) antes de executar qualquer tarefa.
2. Consulte [docs/PROJECT-STATUS.md](docs/PROJECT-STATUS.md) para saber a etapa atual e o que está autorizado.
3. Consulte [docs/ROADMAP.md](docs/ROADMAP.md) para o plano completo.
4. Siga [docs/EXECUTION-PROTOCOL.md](docs/EXECUTION-PROTOCOL.md) em toda execução.
5. Registre decisões em [docs/DECISIONS.md](docs/DECISIONS.md).

## Princípios do produto

- Premium, simples, responsivo e acolhedor.
- Transparência e segurança como fundamentos.
- Participantes e percentuais configuráveis por grupo e patrimônio.
- Separar conceitualmente propriedade, investimento, utilização e poder de decisão.
- Construir funcionalidades conectadas ao Supabase desde as primeiras fatias funcionais, sem protótipos que precisem ser reescritos para persistir dados.
- Não presumir regras de negócio ainda não aprovadas.

## Documentação

| Documento | Finalidade |
|---|---|
| [AGENTS.md](AGENTS.md) | Instruções obrigatórias para agentes e desenvolvedores |
| [Roadmap](docs/ROADMAP.md) | Etapas, dependências, estimativas e critérios de aceite |
| [Status](docs/PROJECT-STATUS.md) | Etapa atual, bloqueios e próxima ação autorizada |
| [Protocolo](docs/EXECUTION-PROTOCOL.md) | Planejar, executar, verificar e pedir validação |
| [Especificação](docs/PRODUCT-SPECIFICATION.md) | Visão, módulos, escopo e regras a definir |
| [Arquitetura](docs/ARCHITECTURE.md) | Diretrizes técnicas e ambientes |
| [Banco de dados](docs/DATABASE-DESIGN.md) | Estratégia de modelagem e Supabase |
| [Design system](docs/DESIGN-SYSTEM.md) | Referência visual aprovada |
| [Decisões](docs/DECISIONS.md) | Registro de decisões e pendências |
| [Changelog](docs/CHANGELOG.md) | Histórico de alterações relevantes |

## Como continuar em outro computador

Clone o repositório, abra-o no agente de desenvolvimento e solicite:

> Leia AGENTS.md, docs/PROJECT-STATUS.md e os documentos relacionados à etapa atual. Resuma o estado real do repositório, identifique a próxima ação autorizada e não execute alterações antes de apresentar o plano e receber aprovação quando o protocolo exigir.

## Segurança

Nunca versionar arquivos .env, tokens, senhas, chaves privadas ou credenciais do Supabase. Usar variáveis de ambiente e manter ambientes de desenvolvimento e produção separados.

# Roadmap detalhado — Dream Share!

**Versão:** 1.0  
**Data de criação:** 22/12/2026  
**Status:** proposta de planejamento, aguardando validação do usuário.

Este cronograma organiza o trabalho em etapas com entregáveis, dependências e critérios de aceite. As estimativas são indicativas, não compromissos de prazo. A duração real depende das decisões de produto, disponibilidade, integrações e resultados dos testes.

## Como ler o cronograma

- **Não iniciada:** ainda não começou.
- **Em andamento:** execução autorizada e em curso.
- **Aguardando validação:** execução terminou, mas depende de revisão/aceite do usuário.
- **Concluída:** critérios técnicos e funcionais verificados e aceite registrado.

Uma etapa não fica concluída apenas porque seus arquivos ou telas foram produzidos. Toda etapa tem critérios verificáveis.

## Visão geral

| Fase | Etapa | Estimativa indicativa | Dependência |
|---|---|---:|---|
| Descoberta | 0. Governança e preparação do repositório | 1–2 dias | Nenhuma |
| Descoberta | 1. Especificação funcional e MVP | 1–2 semanas | Etapa 0 |
| Fundação | 2. Arquitetura e modelo de domínio | 1 semana | Etapa 1 |
| Fundação | 3. Ambientes, Supabase e segurança-base | 1–2 semanas | Etapa 2 |
| Experiência | 4. Identidade visual e design system | 1 semana | Referências aprovadas |
| Experiência | 5. Protótipo navegável e validação UX | 1–2 semanas | Etapas 1 e 4 |
| Produto | 6. Fundação da aplicação e autenticação | 1–2 semanas | Etapas 2 e 3 |
| Produto | 7. Grupos, participantes, convites e permissões | 1–2 semanas | Etapa 6 |
| Produto | 8. Patrimônios e copropriedade | 2–3 semanas | Etapas 7 e 1 |
| Produto | 9. Agenda, reservas e utilização | 2–3 semanas | Etapas 7 e 8 |
| Produto | 10. Financeiro, despesas e rateios | 2–3 semanas | Etapas 7 e 8 |
| Produto | 11. Documentos, manutenção e governança | 2–4 semanas | Etapas 7–10 |
| Qualidade | 12. Relatórios, notificações e auditoria | 2–3 semanas | Módulos funcionais |
| Qualidade | 13. Segurança, acessibilidade e testes integrados | 2–3 semanas | Módulos funcionais |
| Entrega | 14. Homologação, lançamento e operação | 1–2 semanas | Etapas 12 e 13 |

As etapas 4 e 3 podem ter atividades paralelas após as respectivas decisões de escopo. A implementação funcional deve respeitar dependências de domínio e segurança. As estimativas não devem ser somadas mecanicamente quando houver trabalho paralelo.

---

## Etapa 0 — Governança e preparação do repositório

**Objetivo:** garantir continuidade do projeto entre conversas, agentes e computadores.

### Atividades
1. Auditar repositório, branch, arquivos, permissões e histórico.
2. Criar README e instruções obrigatórias para agentes.
3. Criar roadmap, status, protocolo de execução e registro de decisões.
4. Definir convenção de branches, commits e pull requests.
5. Criar estrutura inicial para documentação, aplicação, Supabase, testes e assets.
6. Registrar referências visuais e decisões já aprovadas.
7. Estabelecer proteção de segredos e política de ambientes.

### Entregáveis
- Repositório organizado e navegável.
- `AGENTS.md` com instruções de continuidade.
- Documentação inicial e status real.
- Histórico inicial de commits.

### Critérios de aceite
- Um agente novo consegue identificar por documentação a visão, a etapa atual e a próxima ação.
- Nenhuma credencial foi versionada.
- Roadmap e protocolo foram revisados pelo usuário.
- Usuário confirma que consegue acessar/clonar o repositório em outro computador.

## Etapa 1 — Especificação funcional e definição do MVP

**Objetivo:** transformar a visão do produto em requisitos testáveis.

### Atividades
1. Mapear perfis de usuário, papéis e permissões.
2. Descrever jornadas principais: cadastro, criação de grupo, convite, patrimônio, participação e utilização.
3. Definir escopo do MVP e o que ficará para versões futuras.
4. Documentar regras de negócio e exceções.
5. Separar propriedade, investimento, utilização e poder de decisão.
6. Definir grupos com quantidade variável de participantes.
7. Definir participação percentual e regras de soma, arredondamento, alteração e transferência.
8. Identificar regras que exigem análise jurídica, contábil ou financeira.
9. Criar histórias de usuário e critérios de aceite.
10. Registrar dúvidas e decisões pendentes.

### Entregáveis
- Especificação funcional.
- Mapa de jornadas.
- Backlog priorizado.
- Matriz de papéis e permissões.
- Lista de regras aprovadas e pendentes.

### Critérios de aceite
- Fluxos críticos documentados.
- MVP delimitado.
- Regras críticas sem ambiguidades ou explicitamente marcadas como pendentes.
- Usuário aprova a especificação.

## Etapa 2 — Arquitetura e modelo de domínio

**Objetivo:** projetar uma base extensível, segura e coerente com as regras aprovadas.

### Atividades
1. Definir arquitetura da aplicação e fronteiras dos módulos.
2. Criar diagrama entidade-relacionamento.
3. Definir entidades, atributos, cardinalidades e integridade.
4. Modelar usuários, grupos, membros, convites, patrimônios e participações.
5. Modelar separadamente direitos de propriedade, aportes, uso e decisão, conforme especificação aprovada.
6. Definir estratégia multi-tenant e isolamento por grupo.
7. Definir histórico, auditoria e rastreabilidade.
8. Definir estratégia para valores monetários, percentuais, datas e fuso horário.
9. Documentar integrações e contratos entre módulos.

### Entregáveis
- Documento de arquitetura.
- ERD revisado.
- Dicionário de dados inicial.
- Modelo de autorização.
- ADRs (registros de decisões arquiteturais).

### Critérios de aceite
- Toda entidade possui finalidade e relacionamentos claros.
- Regras de integridade estão documentadas.
- Modelo de acesso foi revisado.
- Usuário aprova a arquitetura antes da criação de schema remoto.

## Etapa 3 — Ambientes, Supabase e segurança-base

**Objetivo:** colocar a infraestrutura de dados em funcionamento antes dos módulos de negócio.

### Atividades
1. Confirmar projeto Supabase e acesso autorizado.
2. Preparar ambiente local com Supabase CLI, se compatível com o ambiente de desenvolvimento.
3. Preparar projeto remoto de desenvolvimento separado de produção.
4. Configurar variáveis de ambiente e exemplos sem segredos.
5. Configurar migrations versionadas.
6. Criar schema inicial somente após aprovação do modelo.
7. Ativar RLS em todas as tabelas expostas.
8. Criar políticas baseadas em associação e autorização real.
9. Configurar Auth e fluxo de sessão.
10. Preparar seed de dados fictícios.
11. Testar acesso autorizado e tentativas de acesso cruzado.
12. Documentar backup, recuperação e promoção entre ambientes.

### Entregáveis
- Projeto Supabase de desenvolvimento configurado.
- Migrations iniciais.
- Políticas RLS testadas.
- Seed de teste.
- Guia de configuração local.

### Critérios de aceite
- Aplicação de migrations reproduzível.
- Usuário autorizado acessa apenas os dados permitidos.
- Testes negativos comprovam isolamento.
- Nenhuma chave privilegiada está no cliente.
- Estado do banco pode ser reconstruído por migrations.

## Etapa 4 — Identidade visual e design system

**Objetivo:** transformar as referências aprovadas em padrões reutilizáveis.

### Atividades
1. Adicionar ao repositório as duas imagens de referência enviadas pelo usuário.
2. Definir tokens de cor, tipografia, espaçamento, bordas, sombras e estados.
3. Definir logotipo e variações necessárias.
4. Criar componentes: botões, campos, cards, tabelas, menus, modais, alertas e navegação.
5. Definir padrões para gráficos, avatares e indicadores.
6. Definir comportamento responsivo e acessibilidade.
7. Documentar uso e exemplos dos componentes.

### Entregáveis
- Design system documentado.
- Assets de marca.
- Biblioteca de componentes-base.
- Guia de responsividade.

### Critérios de aceite
- Fidelidade às referências aprovadas.
- Componentes reutilizáveis e consistentes.
- Desktop e mobile contemplados.
- Usuário aprova a base visual.

## Etapa 5 — Protótipo navegável e validação UX

**Objetivo:** validar estrutura e navegação antes de construir todos os módulos.

### Telas prioritárias
1. Dashboard.
2. Meus grupos.
3. Patrimônio e copropriedade.
4. Financeiro.
5. Agenda.

### Atividades
1. Criar fluxos navegáveis.
2. Aplicar o design system.
3. Validar hierarquia, rótulos e navegação.
4. Simular estados vazios, carregamento, erro e sucesso.
5. Testar desktop e mobile.
6. Revisar acessibilidade e compreensão dos fluxos.
7. Registrar ajustes e aprovações.

### Entregáveis
- Protótipo navegável.
- Mapa de telas.
- Lista de ajustes UX.
- Aprovação visual e funcional do fluxo.

### Critérios de aceite
- Jornadas críticas navegáveis sem becos sem saída.
- Estados essenciais representados.
- Usuário aprova os fluxos e a linguagem visual.

## Etapa 6 — Fundação da aplicação e autenticação

**Objetivo:** criar a aplicação executável e conectada ao ambiente de desenvolvimento.

### Atividades
1. Confirmar stack e versões suportadas.
2. Criar estrutura da aplicação e configuração de build.
3. Configurar lint, typecheck e testes.
4. Implementar layout responsivo e componentes-base.
5. Conectar cliente ao Supabase com variáveis de ambiente.
6. Implementar cadastro, login, logout e recuperação de acesso.
7. Implementar perfil e preferências básicas.
8. Tratar sessão, erros e carregamento.

### Critérios de aceite
- Build reproduzível.
- Autenticação funcional.
- Sessões tratadas corretamente.
- Testes automatizados essenciais passando.
- Sem segredos no bundle do cliente.

## Etapa 7 — Grupos, participantes, convites e permissões

**Objetivo:** permitir criação e gestão segura de grupos.

### Atividades
1. Criar grupo e editar dados.
2. Configurar quantidade variável de participantes, sem impor um número fixo.
3. Convidar, aceitar, recusar e revogar convites.
4. Gerenciar membros e status.
5. Definir papéis e permissões.
6. Implementar saída e remoção com regras aprovadas.
7. Registrar eventos relevantes.
8. Testar isolamento entre grupos.

### Critérios de aceite
- Fluxo de grupo funciona do início ao fim.
- Convites têm estados e validade definidos.
- Permissões são verificadas no servidor/banco.
- Testes impedem acesso cruzado não autorizado.

## Etapa 8 — Patrimônios e copropriedade

**Objetivo:** cadastrar bens e representar participação de forma transparente.

### Atividades
1. Cadastrar e editar patrimônios.
2. Associar patrimônio a grupo conforme regra aprovada.
3. Definir participantes e percentuais de propriedade.
4. Registrar aportes e integralização.
5. Distinguir percentual de propriedade de percentual de contribuição financeira.
6. Modelar alterações, cessões e histórico de participação.
7. Criar simuladores e demonstrativos.
8. Definir regras de arredondamento e validação.
9. Testar cenários com 2, 10 ou mais participantes, conforme limites aprovados.

### Critérios de aceite
- Totais e percentuais consistentes.
- Histórico preservado.
- Propriedade e aportes não são confundidos.
- Alterações obedecem às permissões e regras aprovadas.

## Etapa 9 — Agenda, reservas e utilização

**Objetivo:** organizar uso compartilhado e evitar conflitos.

### Atividades
1. Definir calendário por patrimônio.
2. Criar, editar e cancelar reservas.
3. Definir aprovação, prioridade e conflitos.
4. Modelar períodos, rodízios e sazonalidade.
5. Implementar regras de utilização aprovadas.
6. Registrar check-in, devolução e ocorrências se estiverem no MVP.
7. Testar concorrência e conflitos de reserva.

### Critérios de aceite
- Conflitos são detectados corretamente.
- Regras de prioridade são explícitas.
- Histórico de reservas permanece auditável.

## Etapa 10 — Financeiro, despesas e rateios

**Objetivo:** registrar despesas e distribuir responsabilidades com transparência.

### Atividades
1. Cadastrar categorias e despesas.
2. Definir critérios de rateio.
3. Separar rateio por propriedade, uso, decisão ou regra específica quando aprovado.
4. Registrar pagamentos e comprovantes.
5. Controlar pendências e conciliação manual.
6. Implementar fundo de reserva se aprovado no escopo.
7. Gerar demonstrativos por grupo, patrimônio e participante.
8. Testar precisão monetária e arredondamento.

### Critérios de aceite
- Totais conciliam com lançamentos.
- Critérios de rateio são visíveis.
- Alterações e pagamentos têm histórico.
- Dados financeiros são protegidos por RLS.

## Etapa 11 — Documentos, manutenção e governança

**Objetivo:** organizar a operação e as decisões sobre os bens.

### Atividades
1. Definir categorias documentais.
2. Implementar upload e acesso controlado.
3. Criar calendário de vencimentos e manutenção.
4. Registrar ocorrências e histórico do bem.
5. Implementar votações e decisões, se aprovadas.
6. Definir quórum, elegibilidade e trilha de auditoria.
7. Testar acesso a arquivos e decisões.

### Critérios de aceite
- Arquivos acessíveis apenas a autorizados.
- Eventos e decisões rastreáveis.
- Regras de votação aprovadas e testadas.

## Etapa 12 — Relatórios, notificações e auditoria

**Objetivo:** tornar o sistema observável e facilitar a gestão.

### Atividades
1. Criar indicadores e relatórios.
2. Implementar notificações internas.
3. Definir preferências e canais futuros.
4. Criar trilhas de auditoria para operações críticas.
5. Permitir exportações autorizadas.
6. Testar consistência dos relatórios com os dados de origem.

### Critérios de aceite
- Indicadores conferem com consultas de referência.
- Notificações não revelam dados a usuários indevidos.
- Eventos críticos podem ser auditados.

## Etapa 13 — Segurança, acessibilidade e testes integrados

**Objetivo:** verificar o produto de ponta a ponta antes da homologação.

### Atividades
1. Testes unitários, integração e E2E.
2. Testes de autorização e RLS.
3. Testes de concorrência e integridade.
4. Revisão de armazenamento e exposição de arquivos.
5. Testes responsivos e acessibilidade.
6. Revisão de performance e observabilidade.
7. Testes de backup e recuperação.
8. Corrigir vulnerabilidades e regressões.

### Critérios de aceite
- Suítes críticas passam.
- Nenhuma falha crítica ou alta sem tratamento aprovado.
- RLS e permissões testadas com usuários distintos.
- Recuperação e operação documentadas.

## Etapa 14 — Homologação, lançamento e operação

**Objetivo:** preparar lançamento controlado e continuidade operacional.

### Atividades
1. Homologação com usuários convidados.
2. Coletar feedback e priorizar correções.
3. Preparar ambiente de produção.
4. Configurar domínio, observabilidade e alertas.
5. Revisar políticas de privacidade, termos e requisitos legais aplicáveis.
6. Executar checklist de lançamento.
7. Fazer deploy com autorização explícita.
8. Monitorar erros, performance e feedback.
9. Planejar releases seguintes.

### Critérios de aceite
- Aprovação de homologação.
- Checklist de produção completo.
- Backup, monitoramento e plano de rollback preparados.
- Usuário autoriza lançamento.

---

## Ritmo de trabalho de cada etapa

Cada etapa seguirá obrigatoriamente este ciclo:

1. **Planejamento:** apresentar objetivo, escopo, arquivos/serviços afetados, riscos, dependências e testes.
2. **Autorização:** aguardar aprovação quando houver alteração relevante ou externa.
3. **Execução:** trabalhar em partes pequenas e rastreáveis.
4. **Verificação:** executar testes e inspecionar resultados.
5. **Documentação:** atualizar status, decisões e changelog.
6. **Commit e push:** registrar mudanças no GitHub, conforme fluxo aprovado.
7. **Relatório:** informar concluído, pendente e bloqueios.
8. **Validação do usuário:** aprovar, pedir ajuste ou reabrir.

## Política de commits

- Commits pequenos e com mensagens claras.
- Preferir branches de tarefa e pull requests quando houver mudanças relevantes.
- Não misturar documentação, funcionalidade e correções sem relação em um único commit.
- Nunca incluir segredos, dados pessoais reais ou arquivos temporários.
- Atualizar a documentação junto com mudanças relevantes.
- Push não significa etapa aprovada; o aceite funcional é separado.

## Condições para alterar o roadmap

O roadmap pode ser ajustado quando surgirem dependências, riscos ou decisões novas. Toda mudança relevante deve:
- explicar o motivo;
- indicar impacto em prazo, escopo e arquitetura;
- registrar a decisão em `DECISIONS.md`;
- atualizar este documento;
- obter aprovação do usuário quando alterar o escopo aprovado.

## Próxima etapa autorizável

**Etapa 1 — Especificação funcional e definição do MVP.**

A Etapa 0 está em preparação documental. A auditoria do repositório foi realizada; a estrutura inicial ainda precisa ser validada pelo usuário e as referências visuais originais precisam ser adicionadas ao GitHub.

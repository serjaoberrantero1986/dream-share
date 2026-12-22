# Instruções obrigatórias para agentes — Dream Share!

Este arquivo é a porta de entrada para qualquer agente que trabalhe neste repositório. Leia-o integralmente antes de responder a tarefas de implementação.

## 1. Leitura obrigatória no início de cada sessão

Leia, nesta ordem:
1. `README.md`
2. `docs/PROJECT-STATUS.md`
3. `docs/EXECUTION-PROTOCOL.md`
4. `docs/ROADMAP.md`
5. O documento específico do módulo ou etapa solicitada.
6. `docs/DECISIONS.md` para respeitar decisões anteriores.

Não peça ao usuário para repetir informações já registradas. Se os documentos estiverem em conflito, não escolha silenciosamente: informe o conflito e proponha uma resolução.

## 2. Regra de comunicação antes de executar

**Sempre explique o que pretende fazer antes de executar qualquer alteração.**

O plano pré-execução deve informar:
- objetivo e motivo;
- escopo e arquivos/serviços afetados;
- abordagem e dependências;
- riscos e impactos;
- testes e critérios de verificação;
- o que exige aprovação do usuário.

Não alegue que uma tarefa foi executada antes de realmente executá-la.

## 3. Regra de encerramento

Ao terminar cada execução, apresente um relatório com:
- o que foi concluído;
- arquivos, recursos ou serviços alterados;
- testes executados e resultados observados;
- o que falta para concluir a etapa;
- riscos, bloqueios e decisões pendentes;
- estado da etapa: Não iniciada, Em andamento, Aguardando validação ou Concluída;
- próxima ação proposta.

Diferencie claramente:
- **execução técnica concluída**: o trabalho planejado foi realizado;
- **etapa concluída**: todos os critérios de aceite foram verificados;
- **etapa validada**: o usuário revisou e aprovou o resultado.

Não avance automaticamente para outra etapa quando a etapa atual estiver aguardando validação. Peça a decisão do usuário: aprovar, solicitar ajustes ou reabrir.

## 4. Controle de escopo e autorização

- Não altere serviços externos, dados, configurações, infraestrutura, domínio, cobrança ou produção sem autorização explícita.
- Antes de uma ação destrutiva ou difícil de reverter, explique impacto, recuperação e peça confirmação específica.
- Não faça deploy de produção sem autorização.
- Não crie, revele ou versiona segredos.
- Não invente resultados de testes, estado de integração, credenciais ou recursos.
- Preserve trabalho existente e inspecione o repositório antes de modificá-lo.

## 5. Fonte oficial de verdade

O GitHub é a fonte oficial de verdade para código, documentação, decisões e progresso do projeto. Atualize os documentos relevantes na mesma entrega de uma mudança significativa.

O arquivo `docs/PROJECT-STATUS.md` deve refletir a etapa atual e a próxima ação autorizada. `docs/DECISIONS.md` registra decisões aprovadas. `docs/CHANGELOG.md` registra mudanças relevantes.

Se o estado do código contradisser a documentação, inspecione e reporte a diferença antes de alterar qualquer um dos dois.

## 6. Identidade visual obrigatória

Siga `docs/DESIGN-SYSTEM.md` e as referências visuais aprovadas pelo usuário:
- dashboard desktop e mobile enviado pelo usuário em 22/12/2026;
- imagem com a lista das cinco telas prioritárias enviada pelo usuário na mesma data.

Não substitua por imagens conceituais diferentes, templates genéricos ou uma identidade reinterpretada sem aprovação explícita. A imagem principal define a linguagem visual; a segunda organiza as cinco primeiras telas.

As referências originais ainda precisam ser adicionadas como arquivos versionados em `assets/design-references/`. Até isso acontecer, consulte as imagens anexadas à conversa original quando disponíveis e não afirme que elas já estão no repositório.

## 7. Supabase e segurança

Qualquer tarefa envolvendo Supabase exige consultar a documentação atual antes da implementação.

- Usar migrations versionadas para mudanças de schema.
- Ativar RLS em todas as tabelas de schemas expostos.
- Projetar políticas conforme o modelo real de acesso, não copiar políticas genéricas sem análise.
- Nunca expor service_role ou secret keys no frontend.
- Separar desenvolvimento, staging e produção.
- Testar isolamento entre usuários e grupos.
- Verificar alterações com consultas/testes; implementação sem verificação não está concluída.
- Não executar SQL, migrations ou alterações remotas sem plano e autorização compatíveis com o protocolo.

## 8. Qualidade e entrega

- Prefira mudanças pequenas, revisáveis e coerentes.
- Inclua testes para regras de negócio e permissões.
- Execute lint, typecheck, testes e build disponíveis antes de declarar uma entrega técnica concluída.
- Registre comandos executados e resultados reais.
- Não introduza dependências sem justificar necessidade e manutenção.
- Não faça commits de arquivos secretos, builds desnecessários ou dados reais.

## 9. Idioma e estilo

A comunicação e a documentação do produto devem ser em português do Brasil, salvo termos técnicos, APIs, nomes de código e convenções da comunidade. Código, identificadores e nomes de arquivos podem seguir convenções em inglês.

## 10. Solicitação padrão para retomar o trabalho

Quando o usuário disser para continuar o projeto:
1. faça a leitura obrigatória;
2. confira o estado real do repositório e a branch;
3. compare o código com o status documentado;
4. informe a etapa e a próxima ação autorizada;
5. apresente o plano antes de executar.

# Interface — site-wordpress

**Quando entra:** Operar qualquer site WordPress em produção: as três vias (conector MCP para trabalho interativo, REST para leitura em lote, SSH + wp-cli para mídia e escrita em lote), tipos de conteúdo e URLs, meta fields, limpeza dos dois caches, espelho local e armadilhas comuns. Use para "publica no site", "atualiza o post", "muda o status", "quantos posts temos", "a imagem de destaque não aparece", "limpa o cache", "redirect", "meta description", "wp-cli", "lista os posts sobre X", "exporta o glossário". NÃO use para escrever o texto (`redacao-editorial`), gerar imagem (`imagens-de-destaque`) ou código de ferramenta (`ferramentas-html`).

**Recebe:** objeto do site, ação, estado atual e autorização

**Entrega:** alteração ou consulta conferida no estado real do CMS

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter mudança no plugin com compatibilidade e verificação → plugin-mcp-wordpress** (`propria:plugin-mcp-wordpress`). Entregue: alteração ou consulta conferida no estado real do CMS; decisões, fontes, restrições e pendências preservadas. Localização: `../plugin-mcp-wordpress/SKILL.md`.
- **Se for necessário obter diagnóstico e correção de infraestrutura com evidência → infra-web** (`propria:infra-web`). Entregue: alteração ou consulta conferida no estado real do CMS; decisões, fontes, restrições e pendências preservadas. Localização: `../infra-web/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir comportamento real, compatibilidade, referências e efeitos externos; não declarar execução pela existência de instrução.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.

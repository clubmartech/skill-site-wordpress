---
name: site-wordpress
description: >-
  Operar qualquer site WordPress em produção: as três vias (conector MCP para trabalho
  interativo, REST para leitura em lote, SSH + wp-cli para mídia e escrita em lote), tipos de
  conteúdo e URLs, meta fields, limpeza dos dois caches, espelho local e armadilhas comuns. Use
  para "publica no site", "atualiza o post", "muda o status", "quantos posts temos", "a imagem de
  destaque não aparece", "limpa o cache", "redirect", "meta description", "wp-cli", "lista os
  posts sobre X", "exporta o glossário". NÃO use para escrever o texto (`redacao-editorial`),
  gerar imagem (`imagens-de-destaque`) ou código de ferramenta (`ferramentas-html`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu site pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`) e por variáveis de ambiente. Campos que ela usa:
`marca.site`, `canais.cms`, `canais.cms_conector`, `canais.cms_ssh_host`, `canais.cms_wp_path`,
`canais.cms_tipos`, `canais.cms_meta_fields`, `canais.cms_plugin_seo`, `canais.cms_caches`,
`canais.cms_espelho_local`, `operacao.aprovacao`, `operacao.regras_do_projeto`.
Variáveis: `SITE_URL` (obrigatória; ex.: `https://exemplo.com`), `CMS_MCP` (nome ou prefixo do conector MCP),
`WP_SSH_HOST` (alias SSH), `WP_PATH` (pasta do WordPress no servidor). Nenhuma tem valor padrão real.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Operar o site — ler à vontade, escrever com aprovação, conferir depois

É **produção**: toda alteração aparece na hora e o site é o ativo. O padrão: ler livre, escrever com aprovação, e **conferir que o campo realmente gravou**.

## Três vias — escolha pela tarefa

| Via | Quando |
| --- | --- |
| **Conector MCP do CMS** (`CMS_MCP`; um plugin que expõe o WordPress por MCP) | interativo, um item por vez: criar/ler/atualizar post, contar slug, injetar SEO, ler estrutura |
| **REST API** (`$SITE_URL/wp-json/wp/v2/`) | leitura em lote: varrer milhares de posts, exportar, auditar |
| **SSH + wp-cli** (`WP_SSH_HOST`, `WP_PATH`) | mídia (import + destaque numa chamada), escrita em lote, cache, redirects, construtor de página |

Sem conector MCP? Use REST (leitura) e wp-cli (escrita), ou a interface do WordPress com o usuário. A escolha da via não muda as regras de escrita abaixo.

**Mais de um site com conector MCP?** Cada site tem seu prefixo de ferramentas. Confirme `SITE_URL`/`CMS_MCP` e o domínio devolvido por uma leitura (`site_info` ou equivalente) **antes de qualquer escrita**. Credenciais (chave do plugin, Application Password, chave SSH) ficam fora do acervo: no gerenciador de segredos e no `~/.ssh` da máquina. Em máquina nova, reconfigure — nunca copie para arquivo do projeto.

## Troca de capa: conferir a família antes da associação

Antes de criar, substituir ou reutilizar imagem de destaque, aplicar `imagens-de-destaque`, ler a direção vigente para o **tipo real** do item (artigo, verbete, notícia, produto, ferramenta costumam ter famílias visuais diferentes) e abrir a imagem candidata. Confirmar layout, função editorial e exceções do conteúdo, além de dimensão e identidade. Busca por marca, nome de arquivo ou imagem mais recente não basta: uma ilustração do tipo errado associada a um item é uma correção reprovada mesmo com metadados perfeitos. Registrar IDs anterior e novo e conferir a capa pública depois de limpar os dois caches.

## Regras de escrita

- `count` do slug com status `any` antes de criar; `dry_run` antes de `create`/`create_batch`; corpo sem `<h1>` (o título do post já é o `h1`).
- Tipos de conteúdo personalizados (CPT) vão pela ferramenta de conteúdo customizado com os meta fields do tipo (`canais.cms_meta_fields`).
- SEO (palavra-chave foco, meta description, via o plugin de SEO do site) se injeta **depois** do create.
- Mídia local: **wp-cli por SSH**, não o upload do MCP (que costuma aceitar só URL pública). Confira dimensões e tamanhos do anexo depois.
- **Os dois caches** (construtor/tema e servidor/página/CDN) sempre, depois de qualquer mudança visual. Qual comando limpa cada um depende do seu stack (`canais.cms_caches`).
- Lote: dry-run listando IDs → 1 → 5–10 → lote cheio, com log.
- Erro no meio do lote: classifique antes de tentar de novo. Item inexistente ou parâmetro errado pula o item; limite de taxa pausa o lote; login ou bloqueio param tudo ([classe → ação](../automacoes-integracoes/references/erros-de-integracao.md)).
- Duplicidade: busque termo técnico, tradução e sinônimo; julgue pelo título. A busca de texto do WordPress é frouxa.
- Leitura pós-envio de anexo pode devolver redirecionamento transitório (307/302): repita até 3 vezes com pausa de alguns segundos antes de concluir que falhou — senão a rodada seguinte duplica o anexo.

## Espelho local e relatórios

Um espelho local do site (cópia dos posts em arquivos, com `tipo`, `id`, `slug`, `url`, `status`, `modificado` no frontmatter) serve para busca e duplicidade **offline**, mas **pode estar atrás do site** — antes de editar, leia o estado real via MCP/REST. Snapshots de backup não se editam. Guarde o histórico de decisões sobre o site (plano de melhoria, bugs do plugin, auditorias) e leia o relatório do assunto antes de repetir uma análise.

## Componente novo no site

Monte com os componentes nativos do construtor de páginas (container, imagem, título, lista, botão, widget de posts), inseridos no template; evite HTML/CSS injetado por plugin de código solto. PHP inevitável vai para um plugin próprio (ou add-on do plugin MCP, ver `plugin-mcp-wordpress`); CSS só onde não há controle nativo, num bloco nomeado e comentado no CSS global do construtor. Container novo leva fundo explícito, porque transparente herda a cor do body. Depois de mudar, confira por captura de tela **após rolagem real** (o lazy-load engana a leitura do DOM).

## Armadilhas comuns — não redescubra

Verifique se se aplicam ao seu stack antes de agir.

| Sintoma | Causa provável | O que fazer |
| --- | --- | --- |
| upload via MCP falha / anexo sem miniaturas | o plugin não carrega a biblioteca de imagem do core (`wp-admin/includes/image.php`) | wp-cli por SSH |
| REST nativa devolve 401 ao criar | o token do plugin MCP não autentica na REST nativa | Application Password própria da REST; não misture as credenciais |
| anexo "não encontrado" ao reprocessar | a busca casa por nome de arquivo **e** título; após gravar o título editorial, o slug original não acha | buscar pelos dois; filtrar por dimensão |
| update devolve sucesso e o campo não mudou | resposta da API não prova gravação | reler e conferir o HTML publicado |
| página serve versão antiga | só um cache limpo | limpar os dois |
| script REST conclui errado | ignorou paginação (10 por página por padrão, máx. 100; total em `X-WP-Total`) | paginar sempre |
| post "some" da listagem | data histórica reposiciona na cronologia | só com pedido explícito |
| `wp db query` falha no servidor | a hospedagem desabilita `proc_open` | consulta por `wp eval-file` com `$wpdb` |
| `wp post delete` em anexo apaga de vez | a lixeira de mídia está desligada (`MEDIA_TRASH` não definido) | exclusão de mídia é definitiva: não execute sem confirmação explícita; ligue a lixeira de mídia ou entregue a lista ao responsável |
| a biblioteca cresce a cada troca de capa | substituir por upload cria anexo novo e deixa o anterior sem uso | registrar o anexo antigo e incluir na limpeza (inventário somente leitura antes de apagar) |

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| campos de contexto e variáveis desta skill; receitas wp-cli, tipos de conteúdo, meta fields e como descrever o seu site | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Escrever o texto | [`redacao-editorial`](../redacao-editorial/SKILL.md) |
| Imagem de destaque | [`imagens-de-destaque`](../imagens-de-destaque/SKILL.md) |
| Ferramenta HTML e deploy de assets | [`ferramentas-html`](../ferramentas-html/SKILL.md) |
| Manter o plugin que expõe o MCP | [`plugin-mcp-wordpress`](../plugin-mcp-wordpress/SKILL.md) |
| DNS, servidor, performance | [`infra-web`](../infra-web/SKILL.md) |
| Meta, redirect, `llms.txt` | [`seo-e-geo`](../seo-e-geo/SKILL.md) |
| Segurança, performance e acessibilidade do WordPress | skills de revisão de WordPress (`wp-*`), se instaladas |

Skill da suíte não instalada? Siga o método desta e avise o usuário de qual apoio ficou de fora.

## Guard-rails

`GET`, `list`, `read`, `count`, `search`, `dry_run`: livre. Criar, atualizar, publicar, apagar post ou mídia, alterar plugin/tema/construtor/DNS, redirects, flush em produção: pergunte uma vez antes, dizendo o que muda e como reverter; `draft` por padrão até o usuário decidir (`operacao.aprovacao` diz quem aprova). Texto de IA passa por revisão humana antes de publicar. As regras do projeto (`operacao.regras_do_projeto`) vencem esta skill quando mais restritivas.

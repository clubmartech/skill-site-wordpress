# Contexto do projeto — o seu site WordPress

A `SKILL.md` descreve o método. O que é só do seu site (domínio, conector, tipos de conteúdo, meta fields,
caches, caminhos) vem de **configuração**: variáveis de ambiente e o `CONTEXTO-DO-PROJETO.md`. Nada abaixo
tem valor padrão real; se faltar e for necessário, pergunte e ofereça gravar. Nunca invente.

## Variáveis de ambiente

| Variável | Descrição | Segredo? | Exemplo | Obrigatória |
| --- | --- | --- | --- | --- |
| `SITE_URL` | URL canônica do site, sem barra final | não | `https://exemplo.com` | sim |
| `CMS_MCP` | nome ou prefixo do conector MCP do WordPress no seu agente | não | `meusite-wp` | não (sem ele, REST + wp-cli) |
| `WP_SSH_HOST` | alias do `~/.ssh/config` (ou `usuario@host`) do servidor | não | `meusite-prod` | só para wp-cli |
| `WP_PATH` | pasta do WordPress no servidor | não | `~/domains/exemplo.com/public_html` | só para wp-cli |

Credenciais (chave do plugin, Application Password, chave SSH) **não** vão em variável de arquivo do projeto:
use o gerenciador de segredos e o `~/.ssh`.

## Campos do contexto que a skill usa

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.site` | URL pública (igual a `SITE_URL`) | https://exemplo.com | sim |
| `canais.cms` | confirma que é WordPress | WordPress | sim |
| `canais.cms_conector` | conector MCP disponível | `meusite-wp` (ou "nenhum") | não |
| `canais.cms_ssh_host` / `canais.cms_wp_path` | acesso wp-cli | ver variáveis | para mídia e lote |
| `canais.cms_tipos` | tipos de conteúdo, rota e tamanho de texto | tabela abaixo | recomendado |
| `canais.cms_meta_fields` | meta fields próprios de cada tipo | `fonte_url` (notícia) | quando houver CPT |
| `canais.cms_plugin_seo` | plugin de SEO e como gravar keyword e meta description | Rank Math, Yoast, AIOSEO, SEOPress | para SEO |
| `canais.cms_caches` | os dois caches e o comando de cada um | construtor: Elementor/Divi/Bricks; página: LiteSpeed/WP Rocket/W3TC/Cloudflare | para publicar |
| `canais.cms_espelho_local` | pasta do espelho local, se existir | `espelho/` | não |
| `operacao.aprovacao` | quem aprova antes de publicar | editor-chefe | recomendado |
| `operacao.regras_do_projeto` | guardrails do projeto | `REGRAS.md` | não |

## Tipos de conteúdo (modelo para preencher)

| Tipo | CPT / rota | URL | Tamanho do texto | Skill de texto |
| --- | --- | --- | --- | --- |
| Artigo de blog | `post` | `/blog/{slug}/` | definido pelo projeto | `redacao-editorial` |
| Glossário | CPT (ex.: `glossario`) | `/glossario/{slug}/` | definido pelo projeto | `redacao-editorial` |
| Notícia | CPT (ex.: `noticias`) | `/noticias/{slug}/` | definido pelo projeto | `redacao-editorial` · `noticias-automacao` |
| Produto / serviço / ferramenta | CPT ou WooCommerce | `/ferramenta/{slug}/` | ficha curta | `ferramentas-html` |
| Página | `page` | `/{slug}/` | — | — |

Descubra os tipos reais do site pelo conector (`list_post_types`/`site_info`) ou por `wp post-type list`
antes de assumir qualquer rota. A autoria fixa (se houver) e as dimensões de imagem de destaque também
são decisão do projeto: registre-as aqui (ex.: capa `1536×1024`, cartão social `1200×630`).

**Exemplos de meta fields** que costumam existir: fontes de uma notícia (lista de `{título, url}` com
deep link para a matéria, nunca para a home do veículo); `focus_keyword` e `meta_description` do plugin de
SEO (gravados **depois** do create); `_thumbnail_id` da imagem de destaque.

## Ferramentas do conector MCP mais usadas (nomes variam por plugin)

| Capacidade | Ações típicas | Observação |
| --- | --- | --- |
| conteúdo de posts/páginas | `list`, `search`, `count`, `read`, `create`, `create_batch`, `update` | `count` com `slug` exato e `status: any` antes de criar; `dry_run` antes de `create`; corpo sem `<h1>` |
| conteúdo customizado (CPT) | `create` com `post_type` e `meta` | caminho para notícia e outros CPTs |
| SEO | `inject_keywords`, `inject_meta` | depois do create |
| mídia | `upload` (URL pública), `upload_and_attach` | evite para arquivo local — use wp-cli |
| inteligência do site, performance, construtores | detectar tema, plugins, Core Web Vitals, ler/injetar módulo | leitura livre; injeção é pergunta antes |

## Receitas wp-cli

```bash
ssh "$WP_SSH_HOST"                                  # WP em $WP_PATH
WP="cd $WP_PATH && wp"

# mídia: importa + associa como destaque numa chamada (miniaturas e metadata saem corretos)
# gere/guarde em PNG ou formato de trabalho; suba o formato final leve (ex.: WebP)
scp imgs/{slug}.webp "$WP_SSH_HOST":/tmp/{slug}.webp
ssh "$WP_SSH_HOST" "$WP media import /tmp/{slug}.webp --post_name={slug} --title='...' --alt='...' --featured_image --porcelain"
ssh "$WP_SSH_HOST" "$WP post meta get {attachment_id} _wp_attachment_metadata --format=json"   # espere width/height + sizes

# consultas
ssh "$WP_SSH_HOST" "$WP post list --post_type=post --post_status=publish --format=count"
ssh "$WP_SSH_HOST" "$WP post list --post_type=<cpt> --fields=ID,post_name,post_date --format=csv"

# OS DOIS caches, sempre, depois de qualquer mudança visual — exemplos por stack:
#   construtor: wp elementor flush-css   |  Divi/Bricks: limpar cache estático no painel ou wp-cli do plugin
#   página/servidor: wp litespeed-purge all  |  wp rocket clean --confirm  |  wp w3-total-cache flush all  |  purge da CDN
```

Antes de qualquer `wp post update/delete` em lote: dry-run listando IDs → 1 item → 5–10 → lote cheio, com log.

## Comportamento sem os campos

- **Sem conector MCP:** leia por REST; escreva por wp-cli ou peça ao usuário para aplicar pela administração. Diga qual via está usando.
- **Sem acesso SSH:** mídia vai pela interface do WordPress ou pelo conector (URL pública); avise que miniaturas podem exigir reprocessamento.
- **Sem `canais.cms_caches`:** pergunte qual plugin de cache e qual construtor de páginas o site usa antes de dizer "cache limpo".
- **Sem `operacao.aprovacao`:** trate o usuário que pediu como aprovador de cada escrita e mantenha `draft` por padrão.

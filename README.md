# site-wordpress

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Web e WordPress**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Operar qualquer site WordPress em produção: as três vias (conector MCP para trabalho interativo, REST para leitura em lote, SSH + wp-cli para mídia e escrita em lote), tipos de conteúdo e URLs, meta fields, limpeza dos dois caches, espelho local e armadilhas comuns.

**Quando usar.** Use para "publica no site", "atualiza o post", "muda o status", "quantos posts temos", "a imagem de destaque não aparece", "limpa o cache", "redirect", "meta description", "wp-cli", "lista os posts sobre X", "exporta o glossário".

**Quando não usar.** NÃO use para escrever o texto (`redacao-editorial`), gerar imagem (`imagens-de-destaque`) ou código de ferramenta (`ferramentas-html`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Informe a URL do site e a via de acesso disponível (conector MCP, REST ou SSH com wp-cli).
2. Peça a operação em linguagem natural: listar, atualizar, mudar status, trocar imagem de destaque.
3. Para escrita em lote, rode primeiro em modo simulação e confira uma amostra antes de limpar os caches.

## Exemplo

**Pedido ao agente:**

> Lista os posts publicados sobre 'receitas veganas' sem imagem de destaque e sem meta description.

**O que você recebe:**

Tabela com id, título, URL e o que falta em cada um, via leitura REST em lote; proposta de correção por lote; depois da aprovação, a escrita na via adequada e a limpeza dos dois caches, com conferência de uma página no front.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.site` | https://exemplo.com |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.cms_conector` | nome do conector MCP ou API do CMS, se houver |
| `canais.cms_ssh_host` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms_wp_path` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms_tipos` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms_meta_fields` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms_plugin_seo` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms_caches` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms_espelho_local` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `CMS_MCP` | não | não | nome/prefixo do conector MCP | sem padrão; sem ele usa REST+wp-cli Ex.: `meusite-wp`. |
| `SITE_URL` | sim | não | URL canônica do site | sem padrão Ex.: `https://exemplo.com`. |
| `WP_PATH` | não | não | pasta do WordPress no servidor | só para wp-cli Ex.: `~/public_html`. |
| `WP_SSH_HOST` | não | não | alias SSH do servidor | só para wp-cli Ex.: `meusite-prod`. |

## Requisitos

**Programas de linha de comando**

- `ssh` — acesso SSH ao servidor (alias em `~/.ssh/config`)
- `wp` — wp-cli no servidor (acesso por SSH)

## Instalação

```bash
gh repo clone clubmartech/skill-site-wordpress
cd skill-site-wordpress
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `site-wordpress` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`ferramentas-html`](https://github.com/clubmartech/skill-ferramentas-html)
- [`imagens-de-destaque`](https://github.com/clubmartech/skill-imagens-de-destaque)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`noticias-automacao`](https://github.com/clubmartech/skill-noticias-automacao)
- [`plugin-mcp-wordpress`](https://github.com/clubmartech/skill-plugin-mcp-wordpress)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.

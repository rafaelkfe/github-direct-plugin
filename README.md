# GitHub Direct — plugin Cursor corrigido

Corrige o bug em que o plugin GitHub oficial trava em Cloud Agents / automações ao criar issues e PRs.

## Por que “ainda não funciona” só com o repo

**Cloud Agents hospedados só carregam plugins instalados na conta/time** — não leem `~/.cursor/plugins/local` nem um clone deste repo.

Por isso o fix precisa ser **instalado de verdade** (marketplace do time, MCP custom, ou plugin local no desktop).

## O bug

O MCP remoto do GitHub abre um formulário interativo para `issue_write` / `create_pull_request` / `update_pull_request`. Em agente headless ninguém clica Submit → a operação não acontece.

Relatório: [cursor/plugins#1025](https://github.com/cursor/plugins/issues/1025).

## O fix

Header fixo no `mcp.json` (sem depender de variável opcional):

```http
X-MCP-Features: mcp_apps_disable_form_deferral
```

## Como fazer funcionar de verdade

### A) Desktop (Agents Window / IDE) — o mais rápido

1. Abra **Customize → MCP** (ou Settings → MCP).
2. Adicione um servidor HTTP com este JSON (cole o PAT no lugar do placeholder, ou use env):

```json
{
  "mcpServers": {
    "github-direct": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer SEU_GITHUB_PAT",
        "X-MCP-Features": "mcp_apps_disable_form_deferral"
      }
    }
  }
}
```

3. Desative o plugin marketplace `github` se as tools duplicarem.
4. Confirme que o servidor aparece com tools (não “0 tools” / Needs auth).

Este repo também traz `.cursor/mcp.json` para uso no projeto (desktop). Ele espera `GITHUB_PERSONAL_ACCESS_TOKEN` no ambiente.

### B) Cloud Agents

Em [cursor.com/agents](https://cursor.com/agents) / Dashboard → **Plugins & MCPs**, adicione o mesmo servidor MCP (Team MCP ou MCP da conta) **com o header `X-MCP-Features`**.

Depois **abra um Cloud Agent novo** — agentes já em execução não pegam MCP novo.

### C) Plugin local (só desktop / self-hosted)

```bash
mkdir -p ~/.cursor/plugins/local/github-direct
cp -R .cursor-plugin mcp.json assets LICENSE README.md CHANGELOG.md \
  ~/.cursor/plugins/local/github-direct/
```

Reload do Cursor → configure o PAT no plugin → desative o `github` oficial.

Enterprise: admin precisa ligar **Allow Local Plugin Imports**.

### D) Team marketplace (para o time inteiro + Cloud Agents)

1. Repo público: https://github.com/rafaelkfe/github-direct-plugin
2. Dashboard → Plugins & MCPs → New marketplace → Import from repository
3. Instale `github-direct` (Default On / Required se quiser para todos)
4. Configure o PAT na variável do plugin
5. Inicie um Cloud Agent novo

## Verificar

Peça ao agente: “crie uma issue de teste no repo X e feche em seguida”.

- **Quebrado:** resposta “awaiting form submission” / formulário / nada criado  
- **OK:** issue criada de verdade no GitHub

## Relação com o upstream

- Base: [cursor/plugins `third_party/github`](https://github.com/cursor/plugins/tree/main/third_party/github)
- PR oficial (ainda aberto, default vazio): [#1302](https://github.com/cursor/plugins/pull/1302)
- Aqui o opt-out vem **ligado por padrão** no header

## License

MIT

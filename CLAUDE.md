# meu-bot-modulos-modelo

O modelo de um **módulo de repositório** do meu-bot: um repositório com o `modulos.json` na raiz e uma pasta por módulo,
que o app baixa com git e roda na máquina do agente. Não há código do app aqui, e nada daqui muda o app.

- **O que é módulo, os dois tipos e o contrato do `modulos.json`:**
  [docs/guia/modulos.md](https://github.com/diegofornalha/meu-bot/blob/main/docs/guia/modulos.md), no meu-bot. A ordem
  de criar um módulo novo é a da skill `novo-modulo` de lá; o resumo está no `README.md` daqui.
- **O padrão é um módulo só**, que entra no app pelo link ou pela pasta (Módulos › Meus módulos), sem app e sem add-on.
  Produto de módulos, add-on e app derivado só quando o dono pedir venda ou produto.
- **Chegar ao agente depende da licença:** o que um módulo põe no turno do agente (`turno.json`, `provedores.json`) só
  entra com o `produto` dele liberado na máquina. O exemplo daqui é só uma página e não depende disso.

## Regras que não mudam

- A página escuta só em `127.0.0.1` e recusa pedido sem o token (`MODULO_PAGINA_TOKEN`).
- A página não fala com o app, exceto pelas ações de `window.open("/__meu-bot/acao?acao=…")`; a lista fechada das
  ações está no contrato.
- A página tem tema claro e escuro por `prefers-color-scheme`.
- Os dados ficam em `~/.local/share/<produto>/`, fora da pasta do módulo; o `desinstalar.sh` nunca os apaga.
- Os scripts rodam em `sh`, no macOS e no Linux, e o `instalar.sh` pode rodar quantas vezes for preciso.
- A pasta do módulo se basta: por SSH o app copia só ela.
- Chave e senha entram por `credenciais` no `modulos.json`, nunca no repositório.

## Provar e ver

- `sh ferramentas/checar.sh` termina em `erros: 0` (sintaxe, versões e os testes de `tests/`).
- O teste da instalação (`tests/modulos.test.mjs`) confere o que o módulo de exemplo faz (o `/api/estado`, a opção
  `SAUDACAO`, o `testar.sh`, a licença desligada): ao mudar o que o módulo faz, mude o teste junto. Ele supõe um módulo
  com página e quebra sem ela.
- No app: faça o commit e cole o caminho da pasta em Módulos › Meus módulos (o que se instala é o último commit).
  **Testar conexão** termina em `teste=ok`.

## Versão e PR

- Mudança que precisa chegar a quem usa sobe a `versao` no `modulos.json` e a seção de cima do `CHANGELOG.md` da pasta
  do módulo, no mesmo commit. A marca `<id>-v<versão>` é criada sozinha ao mesclar.
- PR de quem está na lista `AUTORES` (`ferramentas/entrar.mjs`, igual à do `revisao-pr.yml`) entra sozinha, pela
  Revisão Claude e pelo workflow Entrar: resolva as conversas da revisão e, se a PR não entrar depois disso, rode
  `gh workflow run entrar.yml`. PR que mexe em `.github/workflows` entra à mão.

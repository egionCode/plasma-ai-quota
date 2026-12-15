# plasma-ai-quota

Widget KDE Plasma 6 (QML) que mostra a cota restante das assinaturas de IA (Claude e Codex) por janela de uso e quando cada uma reseta. Contexto de produto em `PRODUCT.md`.

## Estrutura
- `com.egion.aiquota/`: o plasmoid (QML em `contents/`, coletor Python em `contents/code/fetch_usage.py`, só biblioteca padrão).
- `install.sh`: instala, atualiza ou remove (`--local`, `--uninstall`). Instala por usuário em `~/.local/share/plasma/plasmoids`.
- `po/` e `scripts/i18n.sh`: traduções (strings-fonte em inglês, pt_BR).
- `tests/`: testes em Node e Python.

## Comandos
- Testes: `npm test` (roda `node --test tests/` e `unittest` em Python).
- Reinstalar o código local no Plasma: `./install.sh --local`.
- Se o widget não atualizar: `kquitapp6 plasmashell && kstart plasmashell` (derruba o painel por um instante, avise antes).

## Regras
- O coletor lê tokens de login (Claude Code, Codex). Nunca logar, imprimir nem commitar tokens.
- Strings novas na UI entram em inglês e ganham tradução pt_BR em `po/`.
- Sem travessão (em dash) em código, comentários, commits e docs.
- Comentários explicam o porquê, não o quê.
- Commits atômicos com Conventional Commits (feat:, fix:, chore:, docs:, refactor:, test:).

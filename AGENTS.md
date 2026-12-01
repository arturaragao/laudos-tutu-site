# laudos-tutu-site (PÚBLICO) — guia

Responda ao Artur em português do Brasil, curto.

## 1. O que é
Build estático do Laudos Tutu v2, publicado no GitHub Pages: https://arturaragao.github.io/laudos-tutu-site/. É só o RESULTADO gerado do repo privado `laudos-tutu`; o código-fonte está lá (`site/`, `src/`). Dados ficam no privado `laudos-tutu-dados`. `version.json` guarda o commit de origem e a hora.

## 2. Estrutura
`index.html`, `app.js`, `app.css`, `plataforma.js`, `manifest.webmanifest`, `version.json`, `icones/` (3 PNG), `.nojekyll`, `README.md`.

## 3. Comandos
Não se edita aqui. Publicar: no repo `laudos-tutu`, `python tools/publicar_site.py` (valida sem rede) e, com autorização do Artur, `--publish`. A barreira recusa arquivos/frases de banco e dados de paciente.

## 4. Regras
- REPO PÚBLICO: nunca nada sensível (paciente, laudo real, token, nome de usuário/PC do trabalho, bancos de frases). Só código.
- Não editar à mão nem commitar fora do `publicar_site.py`; mudanças vão no `laudos-tutu` e sobem pelo script. Pedir OK ao Artur antes de publicar.

## 5. Armadilhas
- Edição manual aqui é sobrescrita na próxima publicação e pode furar a barreira de dados.
- Android/PWA: a identidade do app vem do `manifest.webmanifest` (id `./?app=laudos-3`); mudar o id reinstala o app.

## 6. Abrir sob demanda
Histórico e arquitetura: repo `laudos-tutu` (`docs/HISTORICO.md`, `docs/ARQUITETURA.md`).

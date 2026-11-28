# TutorForLearning

Repositório público dos plugins do LearnHarness. Para criar ou mudar um plugin, siga a skill `kit/.claude/skills/criar-plugin/SKILL.md`.
- Verificador: `node kit/lh-plugin.mjs verificar plugins/<id> --registro plugins` (só está pronto com PASSOU).
- Widgets de `interativos-ciencias`: edite `ferramentas/widgets/fontes/*.js` e rode `node ferramentas/widgets/gerar.mjs`.
- Plugins de área: edite `ferramentas/areas/areas.json` e rode `node ferramentas/areas/gerar.mjs`.
- Depois de mudar plugins, refaça o registro: `node kit/lh-plugin.mjs registro plugins --saida registro.json --base https://raw.githubusercontent.com/VictorResearch/TutorForLearning/main/ --pacotes pacotes.json`.
- **Atualizar plugin em um comando** (dono, com a chave oficial): `npx --prefix E:\ESTUDO-2\learnharness tsx E:\ESTUDO-2\learnharness\scripts\plugins-publicar.ts <id> [...] | --mudados [--nivel minor]` — sobe a versão, verifica, assina e refaz o registro; depois `git push`. Os apps perguntam ao abrir se a pessoa quer a versão nova (sem reinstalar o app).
- Plugins de área: o texto comum a todas as ciências fica em `ferramentas/areas/comum.md`.
- Anatomia: atalhos por sistema e catálogo de fontes 3D em `plugins/anatomia-3d/lh/catalogo.json` (sem build do app).
- Atualização do APP (não de plugin): `atualizacao.json` na raiz, gerado por `node E:\ESTUDO-2\learnharness\scripts\publicar-atualizacao.mjs <versão>` depois da release; o push libera para todos.

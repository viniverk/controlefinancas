# Caderno de Finanças

Site em um arquivo só (`index.html`), no GitHub Pages + Firebase (login por e-mail/senha).

- Topo: mês, **saldo do mês** (entradas − saídas) e totais. Opção de somar a sobra dos meses anteriores.
- Página **Entradas** e página **Saídas**: digite dia, descrição, valor e Enter. Toque numa linha para editar/apagar.
- Dados em `users/{uid}/caderno/AAAA-MM/{id}` (cada linha é um registro, então duas pessoas lançando ao mesmo tempo não se atropelam).

## Publicar
1. Substitua `index.html`, `sw.js` e `manifest.json` no GitHub.
2. Firebase → Realtime Database → **Regras** → cole o conteúdo de `regras-do-banco.json` e Publicar (libera o novo nó `caderno`).

Os dados do app antigo continuam no banco, intactos. As notificações (`scripts/notify.js`) pertencem ao app antigo e não leem o caderno.

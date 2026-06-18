# Oi Celine — Desktop Releases

Repositório **público** de distribuição do app desktop Oi Celine.

Ele guarda apenas os **instaladores publicados** (Windows `.exe`, `latest.yml`,
`.blockmap`) — o `electron-updater` lê as Releases daqui para entregar
atualizações automáticas aos usuários. O código-fonte vive no repositório
privado [`Oi-Celine/desktop-app`](https://github.com/Oi-Celine/desktop-app).

## Como as releases chegam aqui

Não há push manual. O workflow `release.yml` do `desktop-app` builda e publica
automaticamente quando uma tag `v*` é criada:

- `electron-builder` gera os artefatos e cria a Release neste repositório
  (`publish.owner: Oi-Celine`, `publish.repo: desktop-app-releases`).
- A versão segue o `package.json` do `desktop-app` e a tag (ex.: `v1.3.1`).

## Downloads

Pegue sempre a versão mais recente em **[Releases](../../releases/latest)**.

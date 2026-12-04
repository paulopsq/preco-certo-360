# Preço Certo 360 — Android

App Android (pacote br.com.precocerto360) que embute o app web Preço Certo 360
em uma WebView, 100% offline. Sem login, sem coleta de dados (tudo no aparelho).

- `app/src/main/assets/app.html`: cópia do web app com 2 patches em relação ao
  exportado: (1) links do Google Fonts removidos (fontes do sistema);
  (2) histórico persistido em localStorage (`precocerto360.v1`).
- Build: `bash scripts/build-aab.sh` (gera app/build/outputs/bundle/release/app-release.aab).
- Chave de upload: `preco-certo-360-upload.keystore` (senha em
  SENHA-CHAVE-UPLOAD.txt e keystore.properties — guardar em local seguro).

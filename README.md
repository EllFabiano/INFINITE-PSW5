# Infinite PSW5 — Releases & Atualizações

Este repositório público é usado exclusivamente para distribuir builds oficiais e atualizações automáticas do **Infinite PSW5** (sem exposição do código-fonte).

- **Download direto:** [Última versão (Releases)](https://github.com/EllFabiano/INFINITE-PSW5/releases/latest)
- **Versão atual:** `1.0.3`

## Como publicar uma nova versão
1. Aumente a versão em `package.json` (ex.: `1.0.3`).
2. Compile o pacote executável com `npm run dist:rust`.
3. Os arquivos prontos serão copiados para `releases/`:
   - `Infinite-PSW5-<versao>-win-x64.zip`
   - `latest.yml`
   - *(opcional, se NSIS instalado)* `Infinite-PSW5-Setup-<versao>.exe`
4. Crie um novo **Release** em `https://github.com/EllFabiano/INFINITE-PSW5/releases/new` com a tag `v<versao>` (ex.: `v1.0.3`) e anexe esses arquivos aos **Release Assets**.
5. Assim que publicado, todos os usuários com o launcher aberto receberão a notificação de atualização automática (ou via *Definições → Sistema → Atualização do Sistema*).

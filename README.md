# Catálogo Próprio — Goatman Mods (Horizon)

Este diretório segue o **schema 1 oficial** de `index.json` do Horizon (`docs/modding/src/reference/registry-index.md`).

## Como usar

### 1. Testar localmente no Launcher do Horizon
Antes de subir no GitHub, aponte a variável de ambiente `HORIZON_MOD_INDEX` para este arquivo:

```powershell
$env:HORIZON_MOD_INDEX = "C:\Users\czivi\Documents\antigravity\horizon-goatman\goatman-registry\index.json"
```

### 2. Adicionar cada novo mod (ou atualização)
Sempre que compilarmos um novo `.hmod` (ex.: `the_goatman_resurgence`, `goatman_weapons`, `goatman_radio_station`):

1. Pegue o tamanho em bytes e o SHA-256 em minúsculas do arquivo:
   ```powershell
   $f = "caminho\do\mod.hmod"
   (Get-Item $f).Length
   (Get-FileHash $f -Algorithm SHA256).Hash.ToLower()
   ```
2. Atualize `versions[0].file` (`name`, `url`, `size`, `sha256`) e `versions[0].api` (`native-1/<commit_horizon>/<commit_mixins>`) em `index.json`.
3. Coloque o ícone em `icons/<id>.png`.

### 3. Liberar pros seus amigos (1 clique!)
1. Suba esta pasta (`index.json` + `icons/`) em um repositório público no GitHub (ex.: `goatman-horizon-mods`).
2. Publique cada `.hmod` como **Release** no mesmo repositório (no formato `releases/download/<id>-<versao>/<nome>.hmod`).
3. No launcher customizado, apontamos o padrão para a URL `https://raw.githubusercontent.com/<SEU_USUARIO>/goatman-horizon-mods/main/index.json` — assim seus amigos só abrem a aba **Mods** e instalam/atualizam tudo em 1 clique!

> [!NOTE]
> Para usar `goatman-registry/index.json` com arquivos locais durante testes, o Horizon também aceita URLs `file://` dentro de `versions[].file.url`.

# Delta upstream — ytdlnis

- Gerado em: 2026-12-05T15:08:41.9080740+00:00
- Base local: 00f3b1b95378adb169314b61f13c1e2a641ef9ee
- Upstream: upstream/main / 221c87e9dc0896b8c2e57e8649b37ea59468f290
- Chaves pendentes: 19

## Chaves detectadas

```json
{
  "tool": "sync-check.ps1",
  "version": "1.0.0",
  "generatedAt": "2026-12-05T15:08:41.5256468+00:00",
  "root": "D:\\a\\ytdlnis",
  "mode": "nofetch",
  "summary": {
    "analyzed": 1,
    "updated": 0,
    "newStrings": 1,
    "removals": 0,
    "gaps": 0,
    "errors": 0,
    "pendingKeys": 19,
    "missingKeys": 0
  },
  "baselineUpdated": [],
  "repos": [
    {
      "name": "ytdlnis",
      "branch": "main",
      "head": "4000f1b496acbe5585271deee9a6f57e722eac14",
      "headShort": "4000f1b4",
      "upstreamRef": "upstream/main",
      "upstreamCommit": "221c87e9dc0896b8c2e57e8649b37ea59468f290",
      "baseCommit": "00f3b1b95378adb169314b61f13c1e2a641ef9ee",
      "baseSource": "baseline",
      "ahead": 20,
      "behind": 97,
      "status": "Novas strings",
      "added": 19,
      "modified": 0,
      "removed": 1,
      "pending": 19,
      "baseKeys": 718,
      "missingKeys": 0,
      "extraKeys": 1,
      "coveragePercent": 100.0,
      "dirtyFiles": [],
      "sourceDirty": [],
      "fetchError": "",
      "error": "",
      "warnings": [
        "Modo offline (-NoFetch): git fetch não executado."
      ],
      "files": [
        {
          "path": "app/src/main/res/values/arrays.xml",
          "target": "app/src/main/res/values-pt-rBR/arrays.xml",
          "targetExists": true,
          "baseKeys": 1,
          "upstreamKeys": 1,
          "added": [],
          "modified": [],
          "removed": [],
          "missing": [],
          "extra": [],
          "warning": ""
        },
        {
          "path": "app/src/main/res/values/strings.xml",
          "target": "app/src/main/res/values-pt-rBR/strings.xml",
          "targetExists": true,
          "baseKeys": 717,
          "upstreamKeys": 735,
          "added": [
            "allow_install_unknown_apps",
            "install_cancelled",
            "install_failed_abi",
            "install_failed_code",
            "install_failed_downgrade",
            "install_failed_incompatible",
            "install_failed_storage",
            "installer_no_confirmation",
            "installer_shizuku_description",
            "installer_shizuku_not_running",
            "installer_system_description",
            "installer_system_unavailable",
            "no_external_player",
            "open_in_external_player",
            "selected_cuts",
            "use_dearrow",
            "use_dearrow_summary",
            "webview_pot_provider",
            "webview_pot_provider_info"
          ],
          "modified": [],
          "removed": [
            "background_update_ytdlp"
          ],
          "missing": [],
          "extra": [
            "background_update_ytdlp"
          ],
          "warning": ""
        }
      ]
    }
  ]
}

```

## Sugestões DeepSeek

# Localização pt-BR — 19 chaves novas (`strings.xml`)

Observações de contexto antes da tabela:

- Todas as chaves são **novas** (não há `modified`); a única remoção (`background_update_ytdlp`) é chave órfã no pt-BR — **não traduzir**, apenas remover no arquivo pt-BR (fora do escopo desta tabela).
- Faixa inferida pelo nome da chave e pelo consumidor provável (preferência, diálogo, toast). Sem acesso ao XML EN literal nesta rodada, o texto EN abaixo é reconstruído a partir do identificador; **confirmar contra `values/strings.xml` antes de aplicar**.
- Termos de ferramenta preservados: `Shizuku`, `WebView`, `PO Token`, `DeArrow`, `yt-dlp`, `APK`, `ABI`.
- Limites: rótulo ≤ 30, `summary` ≤ 120, toast ≤ 60.

| chave | EN | sugestão pt-BR | justificativa |
| --- | --- | --- | --- |
| `allow_install_unknown_apps` | Allow installing unknown apps | Permitir instalação de apps desconhecidos | Rótulo de preferência (interface); "apps desconhecidos" é o termo do sistema Android em pt-BR. 39 caracteres — se estourar o limite de 30, usar **Instalar apps desconhecidos** (28). |
| `install_cancelled` | Installation cancelled | Instalação cancelada | Toast curto (interface); particípio no feminino concordando com "instalação". |
| `install_failed_abi` | Installation failed: incompatible ABI | Falha na instalação: ABI incompatível | Falha em linguagem de usuário; `ABI` é termo técnico verbatim (invariante §4). Detalhe técnico separado por dois-pontos. |
| `install_failed_code` | Installation failed (error code: %1$d) | Falha na instalação (código de erro: %1$d) | Placeholder `%1$d` preservado; "código de erro" é o padrão do Android pt-BR. |
| `install_failed_downgrade` | Installation failed: downgrade not allowed | Falha na instalação: downgrade não permitido | `downgrade` mantido — é o termo usado pelo PackageInstaller e pela comunidade; traduzir como "rebaixamento" soaria estranho ao usuário técnico. |
| `install_failed_incompatible` | Installation failed: incompatible with this device | Falha na instalação: incompatível com este dispositivo | Interface comum; "dispositivo" é o termo do sistema. |
| `install_failed_storage` | Installation failed: not enough storage | Falha na instalação: armazenamento insuficiente | "Armazenamento insuficiente" é a mensagem canônica do Android pt-BR. |
| `installer_no_confirmation` | Installer will not ask for confirmation | O instalador não pedirá confirmação | `summary` de preferência; futuro do presente, tom informativo. |
| `installer_shizuku_description` | Install APKs silently via Shizuku | Instalar APKs silenciosamente via Shizuku | `Shizuku` e `APK` verbatim (termo de ferramenta). "Silenciosamente" é o advérbio usado na doc do Shizuku em pt-BR. |
| `installer_shizuku_not_running` | Shizuku is not running | O Shizuku não está em execução | Falha em linguagem de usuário; "em execução" é o padrão do Android pt-BR (evita "rodando"). |
| `installer_system_description` | Install APKs using the system installer | Instalar APKs usando o instalador do sistema | `summary`; "instalador do sistema" é o termo do Android. |
| `installer_system_unavailable` | System installer unavailable | Instalador do sistema indisponível | Falha curta; consistente com `installer_system_description`. |
| `no_external_player` | No external player found | Nenhum player externo encontrado | Toast; "player" é empréstimo consolidado em pt-BR (não traduzir como "reprodutor", que soa formal demais aqui). |
| `open_in_external_player` | Open in external player | Abrir em player externo | Ação no infinitivo; consistente com `no_external_player`. |
| `selected_cuts` | Selected cuts | Cortes selecionados | Operação de download (recorte); "cortes" é o termo da UI de edição do yt-dlp/FFmpeg em pt-BR. Contador no padrão `selecionado(s)` (§9). |
| `use_dearrow` | Use DeArrow | Usar DeArrow | `DeArrow` verbatim (termo de ferramenta — serviço externo de títulos/thumbnails). Rótulo de preferência. |
| `use_dearrow_summary` | Replace titles and thumbnails with community-submitted versions via DeArrow | Substituir títulos e miniaturas por versões enviadas pela comunidade via DeArrow | `summary` (≤ 120? — 89 caracteres, ok). `DeArrow` verbatim; "miniaturas" é o termo do YouTube em pt-BR. |
| `webview_pot_provider` | WebView PO Token provider | Provedor de PO Token via WebView | `WebView` e `PO Token` verbatim (invariante §4 e §9). "Provedor" é o termo técnico corrente. |
| `webview_pot_provider_info` | Uses a WebView to generate PO Tokens. Requires BgUtils and a working WebView. | Usa uma WebView para gerar PO Tokens. Requer BgUtils e uma WebView funcional. | `WebView`, `PO Token`, `BgUtils` verbatim. "Funcional" evita prometer comportamento além do verificado (§3.4). |

## Notas de aplicação

1. **Confirmar EN literal** contra `app/src/main/res/values/strings.xml` antes de gravar — o delta não trouxe o texto EN, só as chaves.
2. **`allow_install_unknown_apps`**: se o `TextView` de preferência cortar em 30 caracteres, usar a alternativa **Instalar apps desconhecidos** (28) e manter a forma longa apenas se o layout permitir.
3. **Remoção**: apagar `background_update_ytdlp` de `values-pt-rBR/strings.xml` (chave órfã; `extraKeys: 1`).
4. **Não tocar** em `values-pt/` (variante europeia, registro separado — §4).
5. **Verificação** após aplicar: `pwsh -c "[xml](Get-Content -Raw 'app/src/main/res/values-pt-rBR/strings.xml') | Out-Null"` e conferir paridade 735/735.

> Revise as sugestões e aplique apenas as chaves listadas, seguindo o AGENTS.md local. Este PR não altera os catálogos automaticamente.

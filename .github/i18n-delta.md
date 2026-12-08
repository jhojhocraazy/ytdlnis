# Delta upstream — ytdlnis

- Gerado em: 2026-12-08T17:36:44.6138395+00:00
- Base local: 00f3b1b95378adb169314b61f13c1e2a641ef9ee
- Upstream: upstream/main / b873072d4667e1c8299a364f2e0a6a1263f133e5
- Chaves pendentes: 32

## Chaves detectadas

```json
{
  "tool": "sync-check.ps1",
  "version": "1.0.0",
  "generatedAt": "2026-12-08T17:36:44.1088242+00:00",
  "root": "D:\\a\\ytdlnis",
  "mode": "nofetch",
  "summary": {
    "analyzed": 1,
    "updated": 0,
    "newStrings": 1,
    "removals": 0,
    "gaps": 0,
    "errors": 0,
    "pendingKeys": 32,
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
      "upstreamCommit": "b873072d4667e1c8299a364f2e0a6a1263f133e5",
      "baseCommit": "00f3b1b95378adb169314b61f13c1e2a641ef9ee",
      "baseSource": "baseline",
      "ahead": 20,
      "behind": 142,
      "status": "Novas strings",
      "added": 31,
      "modified": 1,
      "removed": 2,
      "pending": 32,
      "baseKeys": 718,
      "missingKeys": 0,
      "extraKeys": 2,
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
          "upstreamKeys": 746,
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
            "lyrics_from",
            "lyrics_level",
            "lyrics_line_synced",
            "lyrics_need_item_data",
            "lyrics_provider",
            "lyrics_word_synced",
            "metadata_disable_tag",
            "metadata_enable_tag",
            "metadata_tag_disabled",
            "no_external_player",
            "open_in_external_player",
            "selected_cuts",
            "show_quick_download_share_menu_summary",
            "use_dearrow",
            "use_dearrow_summary",
            "use_downloaded_package",
            "use_downloaded_package_summary",
            "webview_pot_provider",
            "webview_pot_provider_info"
          ],
          "modified": [
            "embed_lyrics_summary"
          ],
          "removed": [
            "background_update_ytdlp",
            "lyrics_source"
          ],
          "missing": [],
          "extra": [
            "background_update_ytdlp",
            "lyrics_source"
          ],
          "warning": ""
        }
      ]
    }
  ]
}

```

## Sugestões DeepSeek

# Localização pt-BR — chaves novas e modificadas (`values/strings.xml`)

Escopo: 31 chaves adicionadas + 1 modificada, conforme delta `sync-check.ps1` (head `4000f1b4`). Removidas (`background_update_ytdlp`, `lyrics_source`) ficam fora deste lote — são limpeza de `extra`, não tradução.

| chave | EN | sugestão pt-BR | justificativa |
| --- | --- | --- | --- |
| `allow_install_unknown_apps` | Allow install from unknown apps | Permitir instalação de apps desconhecidos | Interface comum; ação no infinitivo; ≤30 chars. |
| `install_cancelled` | Installation cancelled | Instalação cancelada | Toast curto; caixa de frase. |
| `install_failed_abi` | Installation failed: incompatible ABI | Falha na instalação: ABI incompatível | `ABI` é termo de ferramenta (verbatim); motivo em linguagem de usuário. |
| `install_failed_code` | Installation failed (code %1$d) | Falha na instalação (código %1$d) | Placeholder `%1$d` preservado; detalhe técnico separado do motivo. |
| `install_failed_downgrade` | Installation failed: downgrade not allowed | Falha na instalação: downgrade não permitido | `downgrade` mantido — termo técnico consolidado; alternativa "rebaixamento" rejeitada por não ser usada pela comunidade. |
| `install_failed_incompatible` | Installation failed: incompatible package | Falha na instalação: pacote incompatível | Interface comum; consistência com `install_failed_abi`. |
| `install_failed_storage` | Installation failed: insufficient storage | Falha na instalação: armazenamento insuficiente | Motivo em linguagem de usuário. |
| `installer_no_confirmation` | Installer does not support confirmation | O instalador não oferece confirmação | Descreve limitação real do instalador; sem promessa de integração. |
| `installer_shizuku_description` | Install via Shizuku | Instalar via Shizuku | `Shizuku` é termo de ferramenta (verbatim); ação no infinitivo. |
| `installer_shizuku_not_running` | Shizuku is not running | O Shizuku não está em execução | Estado do serviço; tom de aviso. |
| `installer_system_description` | Install via system installer | Instalar pelo instalador do sistema | Interface comum; distingue de Shizuku. |
| `installer_system_unavailable` | System installer unavailable | Instalador do sistema indisponível | Motivo em linguagem de usuário. |
| `lyrics_from` | Lyrics from %1$s | Letra de %1$s | `%1$s` preservado; "letra" é o termo corrente para lyrics em pt-BR. |
| `lyrics_level` | Lyrics sync level | Nível de sincronização da letra | Rótulo de preferência ≤30; "sincronização" evita ambiguidade com "nível" isolado. |
| `lyrics_line_synced` | Line-synced lyrics | Letra sincronizada por linha | Descreve o formato real (LRC linha a linha). |
| `lyrics_need_item_data` | Load item data to fetch lyrics | Carregue os dados do item para buscar a letra | Instrução ao usuário; ação no imperativo (equivalente ao infinitivo em pt-BR para instrução). |
| `lyrics_provider` | Lyrics provider | Provedor de letras | Interface comum; "provedor" é o termo padrão em apps pt-BR. |
| `lyrics_word_synced` | Word-synced lyrics | Letra sincronizada por palavra | Consistência com `lyrics_line_synced`. |
| `metadata_disable_tag` | Disable tag | Desativar tag | `tag` mantido — termo técnico de metadados; ação no infinitivo. |
| `metadata_enable_tag` | Enable tag | Ativar tag | Par simétrico de `metadata_disable_tag`. |
| `metadata_tag_disabled` | Tag disabled | Tag desativada | Estado; caixa de frase. |
| `no_external_player` | No external player found | Nenhum player externo encontrado | Motivo em linguagem de usuário; `player` mantido (uso corrente). |
| `open_in_external_player` | Open in external player | Abrir em player externo | Ação no infinitivo; ≤30 chars. |
| `selected_cuts` | Selected cuts | Cortes selecionados | `selected` → **selecionado(s)** conforme vocabulário fixado; "cortes" para cuts de vídeo. |
| `show_quick_download_share_menu_summary` | Show quick download in share menu | Mostrar download rápido no menu de compartilhamento | `summary` ≤120; descreve o filtro `SEND` do manifesto (verificado no domínio). |
| `use_dearrow` | Use DeArrow | Usar DeArrow | `DeArrow` é termo de ferramenta (verbatim); ação no infinitivo. |
| `use_dearrow_summary` | Use DeArrow for titles and thumbnails | Usar DeArrow para títulos e miniaturas | `summary` ≤120; descreve o que o DeArrow faz de fato. |
| `use_downloaded_package` | Use downloaded package | Usar pacote baixado | Interface comum; ação no infinitivo. |
| `use_downloaded_package_summary` | Use the downloaded package instead of the bundled one | Usar o pacote baixado em vez do incluído no app | `summary` ≤120; "incluído no app" evita ambiguidade de "bundled". |
| `webview_pot_provider` | WebView PO Token provider | Provedor de PO Token via WebView | `PO Token` e `WebView` verbatim (termo de ferramenta); "via" indica o mecanismo. |
| `webview_pot_provider_info` | Uses WebView to generate PO Tokens. Requires a working WebView. | Usa o WebView para gerar PO Tokens. Requer um WebView funcional. | `summary` ≤120; `PO Token`/`WebView` verbatim; sem promessa além do que o app faz. |
| `embed_lyrics_summary` *(modificada)* | Embed lyrics in the output file | Incorporar a letra no arquivo de saída | `embed` → **Incorporar** conforme vocabulário fixado; `summary` ≤120; não colide com `Incrustar` (burn). |

## Notas de conformidade

- **Flags/termos preservados:** `ABI`, `Shizuku`, `DeArrow`, `PO Token`, `WebView`, `tag`, `player`, `downgrade` — verbatim.
- **Placeholders:** `%1$d` (`install_failed_code`) e `%1$s` (`lyrics_from`) intactos.
- **Vocabulário fixado aplicado:** `selected` → selecionado(s); `embed` → Incorporar.
- **Limites:** todos os rótulos ≤30; `summary` ≤120; toasts ≤60.
- **`values-pt` intocado**; `arrays.xml` sem alteração neste lote.
- **Integração de share menu:** `show_quick_download_share_menu_summary` descreve filtro `SEND` já presente no manifesto — não é promessa nova.
- **Pendência de handoff:** registrar em §8 do AGENTS.md as decisões `downgrade` (mantido) e `lyrics` → "letra" (não "letras"/"lyrics").

> Revise as sugestões e aplique apenas as chaves listadas, seguindo o AGENTS.md local. Este PR não altera os catálogos automaticamente.

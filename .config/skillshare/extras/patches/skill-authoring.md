# skill-authoring 導入先補正

- 他skillへの参照は、読み手が利用する配布後の構成に合わせる。SKILL.mdへ結合される補正を含めて参照する場合は、skill名を指定する。
- 導入先固有の補正を追加・修正するときは、その導入先が管理するパッチの原本に記載する。
- 手動起動専用のスキルは、Claude Code 用に `SKILL.md` のフロントマターで `disable-model-invocation: true`、Codex 用に `agents/openai.yaml` で `policy.allow_implicit_invocation: false` を設定する。配布後も両方の設定を確認する。

# writing-for-agents 導入先補正

スキルやエージェント設定を変更するときは、目的・適用範囲・期待する振る舞いを定める。対象の振る舞いに効く指示と設定を照合し、適用範囲と優先関係から原本を特定する。原本を編集できない場合は、反映先、修正文案、変更理由を伝える。

指示の配置や重複を判断するときは、`skill-audit` に同梱の `INSTRUCTION-RULES.md` を読む。配布先にない場合は [skills の原本](https://github.com/soyomogi/skills/blob/main/skills/skill-audit/INSTRUCTION-RULES.md) を読む。

導入先固有の補正は、その導入先が管理するパッチの原本に書く。個別事例から再利用できる判断条件と完了基準を取り出し、実行に必要な具体手順を残す。

## 配布後の確認

- 配布時に補正が `SKILL.md` に結合される構成では、補正を含む指示への参照にスキル名を使う。
- 手動起動専用なら、Claude Code では `SKILL.md` に `disable-model-invocation: true`、Codex では `agents/openai.yaml` に `policy.allow_implicit_invocation: false` を設定する。配布後に両方を確認する。
- 管理元の手順で反映し、原本と配布先の一致、参照先への到達、期待する挙動を確認する。

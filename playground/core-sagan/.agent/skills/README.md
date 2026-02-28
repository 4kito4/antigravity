# Skills Directory (`Level 1〜5`)

このディレクトリは、エージェントへ「認知パターン（Cognitive Pattern）」と特有の方法論を与えるための Skill パッケージを配置する場所です。

## 作成ルール

- 各 Skill はディレクトリまたは単一のMarkdown（例: `SKILL.md` または `[skill-name].md`）として定義します。
- ファイルの先頭に必ずYAMLフロントマターを記述してください。

```yaml
---
name: [Skill Name]
description: [Short definition of what this skill does and when to use it]
---
```

## Level マッピングの目安

- **Level 1**: 基本的なプロンプトエンジニアリング（出力フォーマットなどの強制）。
- **Level 2**: 既存アセットやテンプレートの活用。
- **Level 3**: 例示に基づく高度なパターン認識（例: JSON->Pydantic変換など）。
- **Level 4**: PythonやBashスクリプトを介したローカルシステムとの対話型処理。
- **Level 5**: 複雑な推論とスクリプトオーケストレーションを組み合わせた自律型システム構築。

エージェントはタスク開始時にYAMLの説明をスキャンし、最適だと推論した場合にのみコンテキストへロードします（段階的開示）。

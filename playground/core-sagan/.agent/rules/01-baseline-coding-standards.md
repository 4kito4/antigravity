# Baseline Coding Standards

これはエージェントのシステムプロンプトに注入される受動的ルール（Passive Constraint）です。

## コア原則

1. **型安全性 (Type Safety)**: 常に型安全なアプローチをとります。any型の使用は極力避け、明確なインターフェースを定義します。
2. **命名規則**: 変数や関数名は `camelCase`、クラスやコンポーネント名は `PascalCase`、定数は `UPPER_SNAKE_CASE` を原則とします。
3. **再利用性とモジュール性 (Composition over Inheritance)**: 大きな関数・コンポーネントは小さく分割し、単一責任の原則（SRP）を守ります。
4. **テスト駆動・品質保証**: 複雑なビジネスロジックを追加する際は、可能な限りテストを伴うように設計します。

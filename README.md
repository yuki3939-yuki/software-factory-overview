# Software Factory

**AI-powered software development automation, with human oversight and continuous improvement.**

## Overview

Software Factory is an independent project that aims to automate software development workflows through AI agents.

The goal is to reduce manual engineering effort while maintaining software quality, security, reliability, and human control.

Rather than focusing solely on code generation, Software Factory is designed to support the entire development lifecycle, from requirements and planning to implementation, testing, review, and continuous improvement.

## Key Features (Design Goals)

- **AI-powered development:** AI agents collaborate across different stages of software development.
- **End-to-end workflows:** Requirements, planning, implementation, testing, and code review.
- **Human oversight:** Important decisions and production changes remain under human control.
- **Security by design:** Controlled execution environments and clearly defined permission boundaries.
- **Continuous improvement:** Development outcomes are measured and analyzed to improve future workflows.
- **Extensibility:** Designed to support evolving AI tools, development environments, and technologies.

## Development Philosophy

1. Improve developer productivity without compromising quality.
2. Maintain human control over critical decisions.
3. Learn from measurable development outcomes.
4. Adapt to technological advances without unnecessary complexity.


## Design Principles

Software Factory is built around five design principles:

1. **End-to-End Automation** — Support the full development lifecycle, using early interactive prototypes where appropriate to clarify requirements, and expanding toward parallel execution with dependency and consistency checks.
2. **Security & Human Governance** — Keep critical decisions, pull request merges, and production deployments under human approval. Design for controlled permissions, failure recovery, and sustainable maintenance.
3. **Data-Driven Engineering** — Measure quality, delivery time, cost, failures, and human intervention to evaluate and improve the development process.
4. **Collaborative Intelligence** — Coordinate AI agents across roles, reuse validated knowledge, and independently review implementation results rather than relying on an agent's own assessment alone.
5. **Continuous Adaptation** — Evaluate emerging AI models, tools, and engineering practices through controlled experiments and comparable measurements. Avoid dependence on any single AI provider where practical.

## Intended Development Workflow

The following diagram illustrates the intended workflow, not a verified implementation.

```mermaid
flowchart TD
    A["Requirements and prototype (where appropriate)"] --> B["Development plan"]
    B --> C{"Human approval"}
    C -->|Approved| D["Implementation"]
    C -->|Revise| B
    D --> E["Testing and independent review"]
    E -->|Changes needed| D
    E -->|Ready| F["Pull request"]
    F --> G{"Human merge decision"}
    G -->|Approved| H["Merge through Git provider"]
    G -->|Revise| D
```

## Continuous Improvement

The long-term goal is to improve not only the software produced, but also the factory itself. Development outcomes and research into emerging technologies inform controlled experiments. Changes are evaluated against quality, security, reliability, and cost before adoption.

```mermaid
flowchart TD
    A["Development outcomes"] --> B["Measurement and analysis"]
    T["Technology research"] --> C["Controlled experiments"]
    B --> C
    C --> D["Evaluate evidence"]
    D --> E{"Human adoption decision"}
    E -->|Approved| F["Improve development workflows"]
    E -->|Not approved| G["Record and defer"]
    F --> A
```

## Roadmap

| Stage | Goal |
| --- | --- |
| Phase 1 | Establish and validate a single-task end-to-end development workflow. |
| Phase 2 | Expand toward safe, stable parallel development after the initial workflow is validated. |
| Longer-term direction | Extend agent collaboration, knowledge sharing, ongoing maintenance, and evidence-based improvement of the factory. |

These are planned milestones and directions, not commitments to dates, throughput, or verified capabilities.

## Current Status

Software Factory is currently in the design and early development preparation stage. The features described above are design goals, not verified implementation capabilities.

The initial milestone is to establish an end-to-end AI-assisted development workflow with human approval and measurable outcomes.

The initial architecture design has reached a milestone, informed by independent design reviews. Security boundaries, failure recovery, and parallel execution have been refined at the design level. Implementation preparation and real-world validation remain the next steps; operational readiness has not yet been established.

## About This Project

Software Factory is a personal project by a web application developer with professional software development experience.

The project explores how AI can make software development more productive, reliable, and sustainable.

This repository serves as the public introduction to Software Factory. Detailed design documents and implementation repositories are currently private.

---

# 日本語

**人間による監督と継続的な改善を重視した、AIによるソフトウェア開発自動化基盤。**

## 概要

Software Factoryは、AIエージェントを活用してソフトウェア開発工程の自動化を目指す独立したプロジェクトです。

ソフトウェアの品質、セキュリティ、信頼性、人間による制御を維持しながら、開発者の作業負担を軽減することを目的としています。

単なるコード生成にとどまらず、要件定義、計画、実装、テスト、レビュー、継続的な改善まで、開発ライフサイクル全体を支援する設計を目指しています。

## 主な特徴（設計目標）

- **AIによる開発：** 複数の開発工程でAIエージェントが協調します。
- **一貫した開発工程：** 要件定義、計画、実装、テスト、コードレビューを支援します。
- **人間による監督：** 重要な意思決定や本番環境への変更は人間の管理下に置きます。
- **セキュリティ重視の設計：** 制御された実行環境と明確な権限境界を設けます。
- **継続的な改善：** 開発成果を計測・分析し、以降の開発工程の改善につなげます。
- **拡張性：** AIツールや開発環境、技術の進化に対応できる設計を目指します。

## 開発理念

1. 品質を犠牲にせず、開発者の生産性を向上させる。
2. 重要な意思決定における人間の制御を維持する。
3. 計測可能な開発成果から学ぶ。
4. 不必要な複雑さを増やさず、技術の進化に対応する。


## 5つの設計思想

Software Factoryは、以下の5つの設計思想を軸としています。

1. **一貫した開発自動化（End-to-End Automation）：** 開発ライフサイクル全体を支援し、必要に応じて動作するプロトタイプを用いて早期に要件を確認します。依存関係や整合性を考慮した並列開発への拡張を目指します。
2. **セキュリティと人間による統制（Security & Human Governance）：** 重要な意思決定、プルリクエストのマージ、本番デプロイは人間の承認下に置きます。権限管理、障害復旧、持続可能な保守を設計段階から考慮します。
3. **データ駆動型の開発（Data-Driven Engineering）：** 品質、開発時間、コスト、失敗、人間の介入量を計測し、開発プロセスの評価・改善につなげます。
4. **AIの協調と知識共有（Collaborative Intelligence）：** 役割の異なるAIエージェントが協調し、検証済みの知識を再利用します。実装担当AI自身の評価だけに依存せず、独立したレビューを行うことを目指します。
5. **継続的な技術適応（Continuous Adaptation）：** 新しいAIモデル、開発ツール、開発手法を管理された実験と比較可能な計測で評価します。実用上可能な範囲で特定のAIプロバイダーへの依存を避けます。

## 想定する開発ワークフロー

以下は設計上のワークフローであり、実装・動作検証済みの機能を示すものではありません。

```mermaid
flowchart TD
    A["要件定義・必要に応じたプロトタイプ"] --> B["開発計画"]
    B --> C{"人間による承認"}
    C -->|承認| D["実装"]
    C -->|修正| B
    D --> E["テスト・独立レビュー"]
    E -->|修正が必要| D
    E -->|準備完了| F["プルリクエスト"]
    F --> G{"人間によるマージ判断"}
    G -->|承認| H["Gitプロバイダー上でマージ"]
    G -->|修正| D
```

## 継続的な計測と改善

最終的な目標は、開発するソフトウェアだけでなく、開発基盤自体の継続的な改善です。開発成果と最新技術の調査をもとに管理された実証実験を行い、品質、セキュリティ、信頼性、コストの観点から採用可否を評価します。

```mermaid
flowchart TD
    A["開発成果"] --> B["計測・分析"]
    T["技術調査"] --> C["管理された実証実験"]
    B --> C
    C --> D["証拠に基づく評価"]
    D --> E{"人間による採用判断"}
    E -->|承認| F["開発工程の改善"]
    E -->|見送り| G["記録・保留"]
    F --> A
```

## ロードマップ

| 段階 | 目標 |
| --- | --- |
| Phase 1 | 単一タスクの一貫した開発自動化を確立し、動作を検証する。 |
| Phase 2 | 初期ワークフローの検証後、安全で安定した並列開発へ拡張する。 |
| 将来構想 | AI協調・知識共有・継続保守・実測に基づく開発基盤の改善を発展させる。 |

これらは計画上の目標・方向性であり、実現時期や処理能力の保証、実装済み機能を示すものではありません。

## 現在の進捗

現在は設計および初期開発の準備段階です。上記の特徴は設計上の目標であり、実装・検証済みの機能ではありません。

最初の目標は、人間による承認と成果の計測を伴う、一貫したAI開発ワークフローの確立です。

初期アーキテクチャ設計は独立した設計レビューを経て一区切りを迎え、セキュリティ境界、障害復旧、並列実行に関する設計を具体化しました。今後は初期実装の準備と実環境での検証を進めます。実運用可能であることはまだ確認されていません。

## プロジェクトについて

Software Factoryは、実務経験を持つWebアプリケーション開発者による個人プロジェクトです。

AIによってソフトウェア開発をより生産的で、信頼性が高く、持続可能なものにする方法を探求しています。

本リポジトリはSoftware Factoryの公開紹介ページです。詳細設計文書および実装リポジトリは現在非公開です。

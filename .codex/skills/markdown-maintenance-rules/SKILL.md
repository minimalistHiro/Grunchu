---
name: markdown-maintenance-rules
description: 「マークダウンを整理して」「ドキュメントを整理して」「Markdownを更新して」など、マークダウン整理の依頼を受けたときに使う。`/Users/kanekohiroki/Desktop/grunchu/BUSINESS-MODEL.MD` と `/Users/kanekohiroki/Desktop/grunchu/SERVICE-FEATURE.MD` を必ず読み込み、今回の話題（Flutterカウンターアプリのサービス内容）に基づいて2ファイルを整合させて更新する。
---

# Markdown Maintenance Rules

## 概要

このプロジェクトでマークダウン整理を依頼されたとき、ビジネスモデルとサービスフィーチャーを必ずセットで更新し、内容の整合性を保つ。

## 今回の話題（基準コンテキスト）

- 現在のアプリ実装はFlutterのカウンター機能が中心。
- サービスフィーチャーは「Counter Interaction Service」を核として整理する。
- ビジネスモデルは、上記サービス内容と矛盾しない範囲で整理する。

## 手順

1. 以下のファイルを必ず読み込む:
   - `/Users/kanekohiroki/Desktop/grunchu/BUSINESS-MODEL.MD`
   - `/Users/kanekohiroki/Desktop/grunchu/SERVICE-FEATURE.MD`
   - `/Users/kanekohiroki/Desktop/grunchu/lib/main.dart`
2. 実装済み機能を `lib/main.dart` から確認し、サービス説明の事実ベースを確定する。
3. `SERVICE-FEATURE.MD` を更新する:
   - 1つに集約したサービスフィーチャーとして記述する。
   - 現在実装に存在しない機能は断定しない。
4. `BUSINESS-MODEL.MD` を更新する:
   - `SERVICE-FEATURE.MD` の内容と整合する構成で整理する。
   - 収益モデルなど未確定情報は、推測で埋めずに「未定」「仮説」など明示して記載する。
5. 2ファイル間の整合性を確認する:
   - ターゲット、提供価値、機能説明に矛盾がないことを確認する。
   - 用語（サービス名・機能名）を統一する。

## 運用ルール

- マークダウン整理の依頼時は、上記2ファイルの両方を確認・更新対象にする。
- ファイル名は既存ルールに合わせて大文字を維持する（`BUSINESS-MODEL.MD` / `SERVICE-FEATURE.MD`）。
- 依頼がない限り、他のマークダウンファイルは変更しない。
- 変更後は「更新したファイル」と「更新要点」を簡潔に報告する。

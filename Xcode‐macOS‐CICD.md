# Xcode macOS CI/CD

macOSアプリのビルド・テスト・配布を自動化する再利用可能なワークフローです。

## 📋 目次

- [特徴](#特徴)
- [対応構成](#対応構成)
- [クイックスタート](#クイックスタート)
- [設定リファレンス](#設定リファレンス)
- [使用例](#使用例)
- [トラブルシューティング](#トラブルシューティング)

## ✨ 特徴

- **4つの構成に対応**: SwiftUI/Storyboard × CocoaPods/SPM
- **コード署名オプション**: 署名あり/なしを選択可能
- **自動DMG作成**: インストーラーを自動生成
- **テスト実行**: ユニットテスト自動実行
- **Mac Studio最適化**: self-hostedランナー対応

## 🔧 対応構成

| UIフレームワーク | 依存管理 | プロジェクト形式 | 推奨度 |
|----------------|---------|----------------|-------|
| SwiftUI | SPM | `.xcodeproj` | ⭐⭐⭐⭐⭐ |
| SwiftUI | CocoaPods | `.xcworkspace` | ⭐⭐⭐⭐ |
| Storyboard | SPM | `.xcodeproj` | ⭐⭐⭐⭐ |
| Storyboard | CocoaPods | `.xcworkspace` | ⭐⭐⭐ |

## 🚀 クイックスタート

### 1. ワークフローファイル配置

再利用可能ワークフローを配置：

```
your-repo/
├── .github/
│   └── workflows/
│       └── xcode-macos-cicd.yml  # 再利用可能ワークフロー
```

### 2. 使用例をコピー

プロジェクトに合わせてexampleを選択：

**署名なし（開発用）:**
```yaml
# .github/workflows/build.yml
name: Build macOS App

on: [push, pull_request]

jobs:
  build:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      ui-framework: 'swiftui'
      dependency-manager: 'spm'
      project-path: 'MyApp.xcodeproj'
      scheme: 'MyApp'
      enable-code-signing: false
      runs-on: 'self-hosted'
```

**署名あり（リリース用）:**
```yaml
# .github/workflows/release.yml
name: Release macOS App

on:
  release:
    types: [published]

jobs:
  release:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      ui-framework: 'swiftui'
      dependency-manager: 'spm'
      project-path: 'MyApp.xcodeproj'
      scheme: 'MyApp'
      enable-code-signing: true
      signing-identity: 'Developer ID Application: Your Name (TEAM_ID)'
      development-team: 'YOUR_TEAM_ID'
      export-method: 'developer-id'
      runs-on: 'self-hosted'
```

### 3. プッシュして実行

```bash
git add .github/workflows/
git commit -m "Add CI/CD workflow"
git push
```

GitHub Actionsタブでビルド状況を確認できます！

## 📖 設定リファレンス

### 必須パラメータ

| パラメータ | 説明 | 例 |
|-----------|------|-----|
| `project-path` | プロジェクトファイルのパス | `MyApp.xcodeproj` または `MyApp.xcworkspace` |
| `scheme` | Xcodeスキーム名 | `MyApp` |

### オプションパラメータ

#### UIフレームワーク設定

| パラメータ | デフォルト | 説明 |
|-----------|----------|------|
| `ui-framework` | `swiftui` | `swiftui` または `storyboard` |
| `dependency-manager` | `spm` | `spm` または `cocoapods` |

#### ビルド設定

| パラメータ | デフォルト | 説明 |
|-----------|----------|------|
| `configuration` | `Release` | `Debug` または `Release` |
| `xcode-version` | `latest-stable` | Xcodeバージョン（例: `15.2`, `16.0`） |

#### コード署名設定

| パラメータ | デフォルト | 説明 |
|-----------|----------|------|
| `enable-code-signing` | `false` | コード署名を有効化 |
| `signing-identity` | `-` | 署名ID（例: `Developer ID Application: Name`） |
| `development-team` | `` | チームID |
| `export-method` | `development` | `development`, `developer-id`, `app-store` |

#### その他

| パラメータ | デフォルト | 説明 |
|-----------|----------|------|
| `run-tests` | `true` | テスト実行 |
| `create-dmg` | `true` | DMG作成 |
| `working-directory` | `.` | 作業ディレクトリ |
| `runs-on` | `self-hosted` | ランナー指定 |

## 💡 使用例

### SwiftUI + SPM（最もシンプル）

```yaml
jobs:
  build:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      ui-framework: 'swiftui'
      dependency-manager: 'spm'
      project-path: 'MySwiftUIApp.xcodeproj'
      scheme: 'MySwiftUIApp'
      runs-on: 'self-hosted'
```

### Storyboard + CocoaPods（従来型）

```yaml
jobs:
  build:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      ui-framework: 'storyboard'
      dependency-manager: 'cocoapods'
      project-path: 'MyApp.xcworkspace'  # ← .xcworkspace
      scheme: 'MyApp'
      runs-on: 'self-hosted'
```

### 署名付きリリースビルド

```yaml
jobs:
  release:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      ui-framework: 'swiftui'
      dependency-manager: 'spm'
      project-path: 'MyApp.xcodeproj'
      scheme: 'MyApp'
      configuration: 'Release'
      
      # 署名設定
      enable-code-signing: true
      signing-identity: 'Developer ID Application: Company Name (ABC123XYZ)'
      development-team: 'ABC123XYZ'
      export-method: 'developer-id'
      
      runs-on: 'self-hosted'
```

### テストのみ実行（DMGなし）

```yaml
jobs:
  test:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      project-path: 'MyApp.xcodeproj'
      scheme: 'MyApp'
      run-tests: true
      create-dmg: false  # DMG作成をスキップ
      runs-on: 'self-hosted'
```

### 複数構成でビルド

```yaml
jobs:
  swiftui-build:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      ui-framework: 'swiftui'
      dependency-manager: 'spm'
      project-path: 'MySwiftUIApp.xcodeproj'
      scheme: 'MySwiftUIApp'
      runs-on: 'self-hosted'
  
  storyboard-build:
    uses: ./.github/workflows/xcode-macos-cicd.yml
    with:
      ui-framework: 'storyboard'
      dependency-manager: 'cocoapods'
      project-path: 'MyApp.xcworkspace'
      scheme: 'MyApp'
      runs-on: 'self-hosted'
```

## 🎯 プロジェクトタイプ別設定

### CocoaPodsプロジェクト

1. **必ず `.xcworkspace` を指定**
2. `Podfile` がルートディレクトリにあること

```yaml
dependency-manager: 'cocoapods'
project-path: 'MyApp.xcworkspace'  # ← 重要！
```

### SPMプロジェクト

1. **`.xcodeproj` を指定**
2. `Package.swift` または Xcodeの Package Dependencies設定

```yaml
dependency-manager: 'spm'
project-path: 'MyApp.xcodeproj'
```

## 📦 成果物

ビルド成功後、以下が生成されます：

### Artifacts（アーティファクト）

| 名前 | 内容 | 保持期間 |
|------|------|---------|
| `{AppName}-{ui}-{dep}` | `.app` バンドル | 30日 |
| `{AppName}-installer` | `.dmg` / `.zip` | 30日 |

### ダウンロード方法

1. GitHub ActionsのWorkflowページを開く
2. 完了したRunをクリック
3. 下部の "Artifacts" セクションからダウンロード

## 🔍 トラブルシューティング

### エラー: `xcodebuild: error: Scheme MyApp is not currently configured for the test action.`

**原因**: スキームでテストが有効化されていない

**解決方法**:
1. Xcodeでスキームを編集（Product > Scheme > Edit Scheme）
2. Test タブでテストターゲットを有効化
3. コミット＆プッシュ

または、ワークフローでテストを無効化：
```yaml
run-tests: false
```

### エラー: `No such file or directory: MyApp.xcworkspace`

**原因**: CocoaPodsの `pod install` 未実行、またはパスが間違っている

**解決方法**:
- CocoaPods使用時は `.xcworkspace` を指定
- SPM使用時は `.xcodeproj` を指定

```yaml
# CocoaPods
dependency-manager: 'cocoapods'
project-path: 'MyApp.xcworkspace'

# SPM
dependency-manager: 'spm'
project-path: 'MyApp.xcodeproj'
```

### エラー: `Code signing is required`

**原因**: 署名が必要なのに無効化されている

**解決方法**:
```yaml
enable-code-signing: true
signing-identity: 'Developer ID Application: Your Name (TEAM_ID)'
development-team: 'YOUR_TEAM_ID'
```

### ビルドは成功するが .app が見つからない

**原因**: Export処理の失敗

**解決方法**:
1. GitHub ActionsのログでExportステップを確認
2. `exportOptions.plist` の設定を確認
3. 署名設定を見直す

### DMG作成に失敗する

**原因**: `create-dmg` ツールの問題

**解決方法**:
DMGの代わりにZIPを使用：
```yaml
create-dmg: false
```

または、成果物から `.zip` をダウンロード（自動生成されます）

### Mac Studioでビルドが遅い

**原因**: Xcodeキャッシュの問題

**解決方法**:
```bash
# Mac Studioで実行
rm -rf ~/Library/Developer/Xcode/DerivedData/*
```

## 🎓 ベストプラクティス

### 1. ブランチ戦略

```yaml
on:
  push:
    branches: [develop]  # 開発ブランチで署名なし
  release:
    types: [published]   # リリースで署名あり
```

### 2. キャッシュ活用

CocoaPodsの場合：
```yaml
- name: Cache CocoaPods
  uses: actions/cache@v4
  with:
    path: Pods
    key: ${{ runner.os }}-pods-${{ hashFiles('**/Podfile.lock') }}
```

### 3. 並列ビルド

複数構成を並列で：
```yaml
jobs:
  swiftui: { ... }
  storyboard: { ... }
  # 両方同時に実行
```

### 4. 条件付き実行

```yaml
jobs:
  test:
    if: github.event_name == 'pull_request'
    # PRの時だけテスト
  
  release:
    if: github.event_name == 'release'
    # リリースの時だけ署名付きビルド
```

## 📚 関連リンク

- [Xcode Cloud vs GitHub Actions](./Xcode-Cloud-vs-GitHub-Actions)
- [コード署名の設定方法](./Code-Signing-Setup)
- [Mac Studio セットアップガイド](./Mac-Studio-Runner-Setup)

## 💬 サポート

問題が解決しない場合：
1. [Issues](https://github.com/your-org/repo/issues)で検索
2. 新しいIssueを作成
3. ログとワークフロー設定を添付

---

**最終更新**: 2026-01-20  
**バージョン**: 1.0.0
```

## `Code-Signing-Setup.md`（追加ドキュメント）

```markdown
# コード署名セットアップガイド

macOSアプリのコード署名をGitHub Actionsで自動化する方法です。

## 📋 前提条件

- Apple Developer Program アカウント
- Developer ID Application 証明書
- Mac Studio（またはmacOS環境）

## 🔐 署名の種類

| 種類 | 用途 | `export-method` |
|------|------|----------------|
| Ad-hoc | 開発・テスト | `development` |
| Developer ID | 一般配布 | `developer-id` |
| Mac App Store | App Store配布 | `app-store` |

## 🚀 セットアップ手順

### 1. 証明書の取得

1. [Apple Developer](https://developer.apple.com/)にログイン
2. Certificates > Create Certificate
3. **Developer ID Application** を選択
4. CSR（証明書署名要求）をアップロード
5. 証明書（.cer）をダウンロード

### 2. 証明書をキーチェーンに追加

```bash
# Mac Studioで実行
open DeveloperIDApplication.cer
# キーチェーンアクセスで確認
```

### 3. 署名IDの確認

```bash
security find-identity -v -p codesigning
```

出力例：
```
1) ABC123XYZ "Developer ID Application: Your Name (ABC123XYZ)"
```

### 4. ワークフローに設定

```yaml
enable-code-signing: true
signing-identity: 'Developer ID Application: Your Name (ABC123XYZ)'
development-team: 'ABC123XYZ'
export-method: 'developer-id'
```

## ✅ 署名の検証

```bash
codesign -dv --verbose=4 MyApp.app
```

## 🔧 トラブルシューティング

### エラー: `no identity found`

**解決方法**: 証明書をキーチェーンに正しくインストール

### エラー: `User interaction is not allowed`

**解決方法**: キーチェーンのアクセス権限を設定

```bash
security unlock-keychain -p "password" ~/Library/Keychains/login.keychain-db
```

---

詳細は[Apple公式ドキュメント](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)を参照
```


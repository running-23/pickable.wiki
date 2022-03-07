# 開発手順
### 1. issueを作成する
- issueにはラベルを付ける。
### 2. ローカルで作業ブランチを切る
- ブランチ名の末尾に_#issue番号を付与する。
- `git checkout -b 新規ブランチ名_#issue番号`
### 3. 適宜コミットする
- コミットメッセージの先頭にはprefixを付与する
  - feat: 新しい機能
  - fix: バグの修正
  - docs: ドキュメントのみの変更
  - style: 空白、フォーマット、セミコロン追加など
  - refactor: 仕様に影響がないコード改善(リファクタ)
  - perf: パフォーマンス向上関連
  - test: テスト関連
  - chore: ビルド、補助ツール、ライブラリ関連
- コミットメッセージの末尾には`#issue番号`を付与する
- `git commit -m "コミットメッセージ #issue番号"`
### 4. rubocopを実行
- `bundle exec rubocop -a`を実行。
- 上記コマンドで修正できない場合はログを確認してから`bundle exec rubocop -A`
- `-A`オプションつけても修正できない場合は手動で修正する。
- 修正後の動作を確認する
### 5. pushする
### 6. プルリクエストを作成する
- コメント欄に変更内容を記載する
- コメント欄にclose #issue番号と書いて、merge時に対応するissueをクローズさせる
- merge時には、リモートの作業ブランチは削除する
### 7. ローカルでpullする
- `git checkout main` → `git pull`
### 8. ローカルで作業ブランチを削除する
- `git branch -d 作業ブランチ名`
### 9. PRをmergeした人がherokuへpushする
- `git push heroku main`
### 10. 2~8の手順を繰り返す
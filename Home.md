# BlackPoker wiki!

運用ルールを記載しています。

ルールに対する指摘、改善案を募集しています。

## 指摘、改善案をissueで登録してください。

### 起票から完了までの流れ

issueは次のような流れで進めます。

```mermaid
sequenceDiagram
    participant user as 起票者
    participant BP as BlackPoker運営
    
    user->>BP: issue起票

    alt 修正がない場合<br/>（質問回答など）
        BP->>user: 返信
    else 修正がある場合
        BP->>user: 対応開始連絡
        Note over BP,user: 確認事項がある場合、質問させて頂きます
        BP->>user: 対応完了連絡
    end

    BP->>BP: issueクローズ
    Note over BP: 更に質問・要望等がある場合、再度issueを作成して下さい

```

次のリンクからissueを作成してください。

#### ルールの誤記・記述誤りの指摘

[Bug-issue作成リンク](https://github.com/BlackPoker/BlackPoker/issues/new?assignees=BlackPoker&labels=bug&template=bug-report-------------------ok.md&title=%5BBUG%5D+)

#### 疑問・質問

[QA-issue作成リンク](https://github.com/BlackPoker/BlackPoker/issues/new?assignees=BlackPoker&labels=question&template=qa.md&title=%5BQA%5D+)

#### 改善・要望

[改善-issue作成リンク](https://github.com/BlackPoker/BlackPoker/issues/new?assignees=BlackPoker&labels=enhancement&template=kaizen.md&title=%5BKAIZEN%5D+)

### issueの起票方法がわからない場合

twitterのDMもしくは、以下のページからお問い合わせ下さい。

[BlackPoker問い合わせページ](https://sites.google.com/site/blackpoker000/contact)

### 注意事項

基本対応が完了し次第、issueはクローズさせていただきます。質問がある場合、こちらから返信させていただきます。

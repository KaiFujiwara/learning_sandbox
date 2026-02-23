# Hint 1: ディレクトリ構成のヒント

**まだ自分で考えていない場合は、先に自分で考えてみてください！**

---

Clean Architecture では一般的に以下のようなレイヤーに分けます:

- **Entities** (Enterprise Business Rules) - ビジネスの核となるルール
- **Use Cases** (Application Business Rules) - アプリケーション固有のビジネスルール
- **Interface Adapters** - 外部との変換層（Controller, Presenter, Gateway）
- **Frameworks & Drivers** - 外部のフレームワークやツール

**問い:** では、「パスワードは8文字以上」というルールはどのレイヤーに書くべきでしょう？

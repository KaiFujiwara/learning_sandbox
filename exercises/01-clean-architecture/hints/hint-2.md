# Hint 2: 依存の方向

**Hint 1 を読んで、まだ手が止まっている場合に読んでください。**

---

依存関係逆転の原則（DIP）がここで活きます。

UseCase は「メールを送りたい」けど、具体的な送信方法は知りたくない。
つまり:

```typescript
// UseCase 層に「インターフェース」を定義する
interface MailSender {
  sendWelcomeEmail(to: string): Promise<void>;
}
```

実際の実装（SendGrid, SES, etc.）は外側のレイヤーに置く。

**問い:** Repository（データの永続化）についても同じパターンが使えます。
UseCase から見たとき、Repository はどういうインターフェースになるべき？

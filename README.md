# guess-number

Rust 写的猜数字小游戏——用来练手的小项目。

## 玩法

程序随机想一个 1~100 的数，你每次猜一个，它会告诉你「太大啦」或「太小啦」，猜中即结束。

## 🚀 运行

需要 Rust 工具链（[rustup](https://rustup.rs/)）：

```bash
cargo run
```

```text
猜数游戏! !
猜测一个数
50
你猜测的数是: 50
太小啦！
猜测一个数
75
你猜测的数是: 75
猜对了，你赢了！
```

## 🧪 开发

```bash
cargo build          # 编译
cargo clippy         # 静态检查
cargo test           # 测试（目前没有单元测试）
```

## 📄 许可证

仅作学习示例。

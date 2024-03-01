### Style
[Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)に原則として準拠。
コメント、エラーメッセージ、コミットメッセージは日本語で記述

### 例外
- 拡張子は*.cpp, *.hppで統一
- インターフェースは`ICharacter`、抽象クラスは`AForm`みたいな命名

### アクセッサー
- コンテナはAddにする
- getterの返り値は基本const 参照、コンテナそのまま返す、関数の最後にconstつける
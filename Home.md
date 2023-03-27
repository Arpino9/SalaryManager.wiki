# 給与明細管理(仮)
## 使い方
ダウンロード後、フォルダ名を「SalaryManager」に変更してVisual Studio上でデバッグ実行し、exeファイルを起動してください。

## 各画面の構成

## 各プロジェクト・フォルダの構成
### ・Domain層
外部からの影響を受けない、中核的なコード。
どこにも依存しない再利用が可能なロジックが該当する。

・Entities

### ・Infrastructure層
SQL Serverなどの外部要素から影響を受けるコード。
たとえばSQL Serverのアップデートを行いたい場合も、Infrastructure層のみを変更すれば良いので
変更箇所を局所化できるというメリットがある。

### ・WPF層, WinForm層
Windowsフォーム、XAMLなどを入れる。
Infrastructure層同様に、レイアウト変更やWinForm→WPFなどの変更を行っても修正箇所が局所化できる。
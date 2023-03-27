# 給与明細管理(仮)　開発者向けマニュアル
## 使い方
ダウンロード後、フォルダ名を「SalaryManager」に変更してVisual Studio上でデバッグ実行し、exeファイルを起動してください。

## 各画面の構成

## 各プロジェクト・フォルダの構成
### ・Domain層
<p>外部からの影響を受けない中核的なコードです。
どこにも依存しない再利用が可能なロジックが該当します。</p>

【フォルダ構成】
<ul>
<li>Entities</li>
<p>Entityとは、1まとまりのデータを格納するDTO(Data Transfer Object)クラスです。<br/>
当プロジェクトでは、テーブル1つにつき1つのEntityが対応しています。<br/>
SQLを処理する際に、Entityごとに処理を行うことで効率的にやり取りできます。<br/>
Entityで使う値は必要に応じて値オブジェクトを利用してください。</p>
</ul>

<ul>
<li>Exceptions</li>
<p>ユーザー定義例外を格納するフォルダです。<br/>
基本的には異常値(システムの継続に支障を与える値)を検知したら、例外を出すように実装するのが望ましいです。<br/>
新規追加する際は、ある程度汎用性の高いクラスを実装するように心がけましょう。<br/>
当プロジェクトでは、以上発生時に以下のログファイルに書き込みを行っています。<br/>
.\SalaryManager\SalaryManager.WPF\bin\Debug\logs\SalaryManager.log</p>
</ul>

<ul>
<li>Modules - Helpers</li>
<p>string型の加工など、どのプロジェクトでも使い回しができるクラスをまとめたフォルダです。<br/>
(「Microsoftが作っても良いレベルで汎用性が高いクラス」と説明されることもあります)</p>
</ul>
　
<ul>
<li>Modules - Logics</li>
<p>Helperに比べると他クラスへの依存性が高いもので、ある程度共通化できるクラスを格納するフォルダです。<br/>
必要に応じて値オブジェクトへの変換を検討するようにしましょう。</p>
</ul>

<ul>
<li>Repository</li>
<p>Repositoryとは、Infrastructure層で取得されたデータをフォームに渡す際に必要になる概念です。<br/>
Repositoryの実態はinterfaceです。その機能が必要とする処理をInterfaceで作り、<br/>
フォームからRepository越しに処理を行うことで可読性の向上やテスト容易性の向上に役立ちます。<br/>
当プロジェクトでは1つのテーブルや、その他の外部接触媒体につき、1つのRepositoryが対応するように作っています。</p>
</ul>

### ・Infrastructure層
SQL Serverなどの外部要素から影響を受けるコードです。
たとえばSQL Serverのアップデートを行いたい場合も、Infrastructure層のみを変更すれば良いため、
変更箇所を局所化できるというメリットがあります。

### ・WPF層, WinForm層
UIに関係するコードをまとめるプロジェクトです。
Windowsフォーム、XAMLなどUI言語ごとにプロジェクトを作ります。
Infrastructure層同様に、レイアウト変更やWinForm→WPFなどの変更を行っても修正箇所が局所化できます。
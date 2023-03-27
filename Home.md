# 給与明細管理(仮)　開発者向けマニュアル
## 使い方
ダウンロード後、フォルダ名を「SalaryManager」に変更してVisual Studio上でデバッグ実行し、exeファイルを起動してください。

## 各画面の構成
### メイン画面(明細入力画面)
![勤怠入力](https://user-images.githubusercontent.com/77906739/227944607-62c5ce50-06e1-465a-972a-b4ae41d8bb12.png)
<ul>
<li><b>支給額</b></li>
<p>給与明細の支給額を入力します。<br/>
各項目を入力することで、「支給額計」に合計額が表示されます。<br/>
また、控除額を入力することで支給額から控除額を差し引いた差引支給額が表示されます。<br/>
1年前の明細が登録されている場合、金額部分にカーソルを当てることで画面下に差額が表示されます。</p>
</ul>

<ul>
<li><b>控除額</b></li>
<p>給与明細の控除額を入力します。<br/>
支給額同様に各項目を入力することで、「控除額計」に合計額が表示されます。<br/>
支給額同様に、1年前の明細が登録されている場合は金額部分にカーソルを当てることで画面下に差額が表示されます。</p>
</ul>

<ul>
<li><b>勤務備考</b></li>
<p>給与明細の勤務備考を入力します。</p>
</ul>

<ul>
<li><b>副業など</b></li>
<p>副業などの収入があれば入力します。<br/>
支給額同様に、該当月の1年前との差額があれば画面下に表示されます。<br/>
合計額の表示は正数が青色、負数が赤色です。</p>
</ul>

## 各プロジェクトの構成
### Domain層
<p>外部からの影響を受けない中核的なコードです。<br/>
どこにも依存しない再利用が可能なロジックが該当します。</p>

【フォルダ構成】
<ul>
<li><b>Entities</b></li>
<p>Entityとは、1まとまりのデータを格納するDTO(Data Transfer Object：関心ごとに分割したデータクラスのこと)です。<br/>
当プロジェクトでは、テーブル1つにつき1つのEntityが対応しています。<br/>
SQLを処理する際に、Entityごとに処理を行うことで効率的にやり取りできます。<br/>
Entityで使う値は必要に応じて値オブジェクトを利用してください。</p>
(値オブジェクトは使えば使うほど保守性が上がると言われることもあります。もちろん仕様に沿って検討するのがベストですが)</p>
</ul>

<ul>
<li><b>Exceptions</b></li>
<p>ユーザー定義例外を格納するフォルダです。<br/>
基本的には異常値(システムの継続に支障を与える値)を検知したら、例外を出すように実装するのが望ましいです。<br/>
(昔はbool値でエラー判定を行うのが主流でしたが、可読性が落ちるので現在は例外を書くのが主流です)<br/>
新規追加する際は、ある程度汎用性の高いクラスを実装するように心がけましょう。<br/>
当プロジェクトでは、以上発生時に以下のログファイルに書き込みを行っています。<br/>
(ちなみにlog4netを使ってます。詳しくは後述)<br/>
.\SalaryManager\SalaryManager.WPF\bin\Debug\logs\SalaryManager.log</p>
</ul>

<ul>
<li><b>Modules > Helpers</b></li>
<p>string型の加工など、どのプロジェクトでも使い回しができるクラスをまとめたフォルダです。<br/>
(「Microsoftが作っても良いレベルで汎用性が高いクラス」と説明されることもあります)</p>
</ul>

<ul>
<li><b>Modules > Logics</b></li>
<p>Helperに比べると他クラスへの依存性が高いもので、ある程度共通化できるクラスを格納するフォルダです。<br/>
Helpersとの違いは「ビジネスロジックの影響が残るものはLogics、どのプロジェクトでも使い回しできるものはHelpers」です。<br/>
必要に応じて値オブジェクトへの変換を検討するようにしましょう。</p>
</ul>

<ul>
<li><b>Repository</b></li>
<p>Repositoryとは、Infrastructure層で取得されたデータをフォームに渡す際に必要になる手法です。<br/>
Repositoryの実態はinterfaceです。その機能が必要とする処理をInterfaceで作り、<br/>
フォームからRepository越しに処理を行うことで可読性の向上やテスト容易性の向上に役立ちます。<br/>
(厳密に言えば、Repositoryを導入することで「依存関係逆転の原則」に沿ったクラス設計が実現できる)<br/>
1つのテーブルや、その他の外部接触媒体につき、1つのRepositoryが対応するように作っています。</p>
</ul>

<ul>
<li><b>Value Objects</b></li>
<p>値そのものにロジックをもたせる値オブジェクトを格納するフォルダです。<br/>
値オブジェクトの使用用途としては、値がプリミティブ型で宣言された際に逐一変換ロジックを書く手間を減らすために<br/>
値オブジェクトに変換ロジックを含めることで可読性が向上します。<br/>
値オブジェクトを使うことでクラス単位で明確にロジックが分離され、かつ関心ごとに処理がまとまっているため、<br/>
値そのものの再利用性を大幅に高めることもできます。</p>
</ul>

<ul>
<li><b>Static Values</b></li>
<p>Static Valueとは、値を一時的に格納するクラスです。<br/>
DBからInfrastructure層でデータを取得する際、Domain層にInfrastructure層への中継クラスを置くことで<br/>
取得ロジックを一元化できます。その中継クラスとして機能するものがStatic Valueです。</p>
</ul>

### Infrastructure層
SQL Serverなどの外部要素から影響を受けるコードです。<br/>
たとえばSQL Serverのアップデートを行いたい場合も、Infrastructure層のみを変更すれば良いため、<br/>
変更箇所を局所化できるというメリットがあります。

<ul>
<li><b>SQLite</b></li>
<p>SQLiteとの接触用クラスです。SQLを記述して実行させます。</p>
</ul>

<ul>
<li><b>CSV</b></li>
<p>CSVの入出力処理をまとめたフォルダです。</p>
</ul>

<ul>
<li><b>Excel</b></li>
<p>Microsoft Excelとの接触用クラスです。Excelシートへの読み書きロジックが格納されています。</p>
</ul>

<ul>
<li><b>PDF</b></li>
<p>Adobe Acrobat PDFとの接触用クラスです。PDFの変換ロジックが格納されています。</p>
</ul>

<ul>
<li><b>XML</b></li>
<p>XMLとの接触用クラスです。オプション画面の設定内容をXML形式で保存しています。</p>
</ul>

### WPF層
UIに関係するコードをまとめるプロジェクトです。<br/>
Windowsフォーム、XAMLなどUI言語ごとにプロジェクトを作ります。<br/>
Infrastructure層同様に、レイアウト変更やWinForm→WPFなどの変更を行っても修正箇所が局所化できます。

<ul>
<li><b>Behavior</b></li>
<p>Behaviorとは、フォームへの入力に制限を加える場合に用いる手法です。</p>
</ul>

<ul>
<li><b>Converter</b></li>
<p>Converterとは、XAMLフォームからバインディングする際に明示的に型変換を行う場合に用いる手法です。<br/>
IValueConverterインターフェースを継承することで実装します。</p>
</ul>

<ul>
<li><b>Interface</b></li>
<p>WPF層での機能の土台となるメソッドを定義します。<br/>
類似する機能を共通化することで可読性を高めます。</p>
</ul>

<ul>
<li><b>Models</b></li>
<p>MVVMのModel部分です。<br/>
Viewに対するロジックを持たせます。必要に応じて共通化できる処理をDomain層に移動しています。</p>
</ul>

<ul>
<li><b>UserControls</b></li>
<p>MVVMのView部分のユーザーコントロールです。<br/>
Window内に多くのコントロールがある場合、UserControlで分割して実装することで可読性を高めます。<br/>
View Modelと連動させるために、View Model側からGet Instanceメソッドを呼び出すことで<br/>
コンストラクタを立ち上げるのが特徴です。必要に応じてInterfaceを利用してください。</p>
</ul>

<ul>
<li><b>ViewModels</b></li>
<p>MVVMのViewModel部分です。<br/>
ViewとModelの仲介部分に当たり、バインディングの対象となります。<br/>
Viewと連動させるため、INotifyPropertyChangedを継承するのが特徴です。</p>
</ul>

<ul>
<li><b>Window</b></li>
<p>MVVMのView部分のXAML Windowです。<br/>
内包するUser ControlではなくWindowに固有の機能がある場合、Windowに対応するView Modelを記述しています。</p>
</ul>
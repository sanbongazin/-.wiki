VS CodeでC#コードのデバッグを行う際にC#用の拡張機能以外に必要となる要素としては、launch.jsonファイルとtasks.jsonファイルがあるが、これらはVS CodeでのC#プロジェクトの読み込み時に「必要なファイルがないので作成しようか？」と問い合わせられるので［Yes］をクリックすればよい。
launch.jsonファイルとtasks.jsonファイル

　まずは.NET Coreのコマンドラインツールでコンソールアプリを作成し、そのプロジェクトをデバッグするという体で、launch.jsonファイルとtasks.jsonファイルを作成してみよう。コンソールアプリを作成するには以下のコマンドラインを実行すればよい。
コンソールアプリを新規に作成するためのコマンドライン
コンソールアプリを新規に作成するためのコマンドライン

　これは「テンプレート名」に指定したテンプレートを使用してプロジェクトを作成し、「出力ディレクトリ」に指定したディレクトリ（省略時はカレントディレクトリもしくは「プロジェクト名」に指定した名前のサブディレクトリ）に、「プロジェクト名」に指定した名前でプロジェクトファイル（.csprojファイル）とProgram.csファイルを生成するものだ。なお、「dotnet new」コマンドの詳細な構文は「dotnew-new」ページを参照されたい。

　ここでは「テンプレート名」に「console」を、「プロジェクト名」に「ConsoleApp」を、「出力ディレクトリ」は省略して次のコマンドラインを実行したものとする。

> dotnet new console --name ConsoleApp
テンプレート "Console Application" が正常に作成されました。

作成後のアクションを処理しています...
'dotnet restore' を ConsoleApp\ConsoleApp.csproj で実行しています...
  Restoring packages for C:\project\vscodedbg\ConsoleApp\ConsoleApp.csproj...
  Generating MSBuild file C:\project\vscodedbg\ConsoleApp\obj\ConsoleApp.csproj.nuget.g.props.
  Generating MSBuild file C:\project\vscodedbg\ConsoleApp\obj\ConsoleApp.csproj.nuget.g.targets.
  Restore completed in 256.49 ms for C:\project\vscodedbg\ConsoleApp\ConsoleApp.csproj.


正常に復元されました。
ここでプロジェクトを新規に作成するのに使用したコマンドラインとその実行結果

　これにより、プロジェクトが作成され、必要なパッケージの復元が自動的に行われる（「'dotnet restore' を ConsoleApp\ConsoleApp.csproj で実行しています」に注目。.NET Core 2.0以降では「dotnet restore」が暗黙のコマンドとなり、「dotnet new」「dotnet run」などのコマンドから暗黙的に呼び出されるようになっている）。

　作成したプロジェクトのディレクトリに移動して、「code .」コマンドなどを利用してVS Codeを起動すると、以下のようにlaunch.jsonファイルとtasks.jsonファイルを生成するかの問い合わせメッセージが表示される（表示されるまでに少々の時間がかかる場合もある）。
アプリのビルドとデバッグに必要なアセット（launch.jsonファイル／tasks.jsonファイル）を生成するかの問い合わせメッセージ
アプリのビルドとデバッグに必要なアセット（launch.jsonファイル／tasks.jsonファイル）を生成するかの問い合わせメッセージ

　［Yes］ボタンをクリックすると、プロジェクトディレクトリに.vscodeディレクトリが作成され、そこにlaunch.jsonファイルとtasks.jsonファイルが作られる。
.vscodeディレクトリに作成された2つのファイル（赤枠内）
.vscodeディレクトリに作成された2つのファイル（赤枠内）

　デバッグをするだけであれば、この状態で［デバッグ］ビューで［デバッグの開始］ボタンをクリックするか、おなじみの［F5］キーを押すだけでよい。これにより、プロジェクトのビルドが行われ、その後、デバッグ実行が開始される。デバッグ時のツールバーの使い方やブレークポイントの設定方法などについては本特集の第1回を参照されたい。
デバッグ実行の結果
デバッグ実行の結果

　ここでは作成直後のコンソールアプリのまま、ブレークポイントも設定しないで、デバッグ実行を行っているので、［デバッグ コンソール］パネルに「Hello World!」と表示され、デバッグ実行もすぐに終了してしまっている。が、C#用の拡張機能があれば、ほぼ何も考えることなく、プロジェクトの新規作成からデバッグ実行まで行えることが分かったはずだ。

　なお、デバッグ実行に先だって行われるビルド時には、VS Codeの下部に［出力］パネルが表示されビルド状態が表示されるが、Windows版のVS Codeではこれが文字化けしてしまう。
Windows版のVS Codeの［出力］パネルで文字化けが発生しているところ
Windows版のVS Codeの［出力］パネルで文字化けが発生しているところ

　これは既に問題点として把握されているが、本稿執筆時点でもまだ修正されていない。1つには、tasks.jsonファイルでの設定により回避できるから、ということもあるだろう。そこで、次にtasks.jsonファイルの内容について見てみよう。
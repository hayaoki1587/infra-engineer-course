# 第30講 詳細改訂版｜技術監査・独立読者理解監査

## 正本と変更範囲
- 運用マスターv1.2（深さ維持ゲート追加済み）、curriculum.json全18編224講、正式第30講タイトル、progress.json修了29・第30講未修了を実取得。
- 変更対象は運用マスター、manuscripts/030.md、本監査、lessons/030.html。進捗、他講義、SC合格講座は変更しない。
- 前版5,582文字・23節→改訂版11,293文字・27節。短い用語紹介からSCM内部処理、コマンドの架空出力、イベントログ例、タスク実行の時系列、複数仮説の調査へ拡充。既存の主要概念（SCM、イベント、タスク、JP1/Oracle/Citrix、冪等性）を維持。

## 技術監査
- SCMはサービスの起動・停止・状態を管理し、サービスからのRunning報告と業務準備完了を区別。Automatic、Manual、Disabled、Delayed Startの説明に重大な矛盾なし。
- Get-Service、Get-Service -RequiredServices/-DependentServices、sc.exe qc、Get-WinEvent、Get-ScheduledTaskInfo、Resolve-DnsName、Test-NetConnectionの用途を点検。sc.exe明示でPowerShell別名との混同を回避。
- Service Control ManagerのSystemログEvent ID 7000は起動失敗例として妥当。ただし英文メッセージは架空の例示であり実測ではない。OrderApiのApplicationイベント4102は完全な創作IDと明記。
- Get-WinEventのLevel=2はError。FilterHashtableのStartTime、LogNameとMaxEventsの用途を明記。
- Test-NetConnectionのTcpTestSucceeded=FalseはTCP接続試験の失敗であってDB停止の証明ではない。192.0.2.40は説明用アドレス。
- LastTaskResult=0はアプリ業務成功を保証しない。冪等性、重複処理、ログ保全、承認・切戻しのリスクを説明。
- Windows実機コマンド実行、公式Microsoft文書の版別照合、ブラウザ描画は未実施。実装やOS版により差異があり得る。

## 独立読者理解監査
- 初学者が「プロセス・サービス・タスク」「SCMとGUI」「イベントログと閲覧ツール」「タスク登録と実行成功」の違いを追える。
- 正常時系列、具体的なGet-Service出力、sc.exe qc、System/Applicationログ、Get-WinEventの整形出力、タスク結果、TCP疎通の出力を順に解説。
- 各サンプルで「そこから分かること／分からないこと／次の確認」を記述。観測事実と原因仮説を明確に区別。
- 障害演習はWeb 502→サービスStopped→ログ照合→4仮説→追加観測→FW変更の仮定→安全な業務検証まで追う。夜間ジョブの未実行と結果0も別に説明。
- 見出しだけ増やしたのではなく、前版比で原稿文字数が約2倍、コマンド出力とログ読解が大幅増。説明の反復を主な増量手段にしていない。
- 図は既存SVGを維持し、図の矢印が仮説上の波及方向であることを明記。図の表示自体は未検証。

## 判定
- 技術整合性・読者理解のテキスト監査：合格（ただし版別公式照合・実機・ブラウザ未実施）。
- HTML本文無省略・保存後一致・旧講義保持は別途検証し、未完了なら公開完了と報告しない。

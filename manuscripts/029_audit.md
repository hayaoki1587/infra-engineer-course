# 第29講 技術監査・独立読者理解監査

## 正本・参照
- GitHub運用マスターv1.2、全18編224講、正式第29講「Windows Serverの構造・役割・管理ツール」を確認。開始時点の修了数28、第29講未開始。
- Windows Server・Windowsサービス・SCM・Server Manager・AD DS・IIS・イベントログ・PowerShellの一般原理を使用。Microsoft公式ドキュメントの特定ページと版別仕様は未照合。すべてのコマンドは未実行、障害とイベントは架空。

## 技術監査
- OS/カーネル/プロセス/サービス/役割/機能を分離し、Linuxとの比較は目的の類似性に限定。
- SCM、services.msc、自動・手動・無効、Runningと業務正常の差を説明。
- Server Manager、IIS、AD DS/DC、DNS/DHCP/SMBの用途と依存を確認。DC不通でもキャッシュされた資格情報でサインイン可能な場合を記載。
- タスクマネージャー、PowerShell Get-Service/Get-Process、イベントビューアー、Get-WinEventの用途・限界を確認。
- System/Application/Securityの違い、イベントIDはソースとの組み合わせが必要、Level=2はErrorを確認。
- Windows Update、Server Core、WinRM、役割分離、最小権限、製品版の差を説明。

## 独立読者理解監査
- LinuxからWindowsへの橋渡し、身近な社内利用例、正常なサービス処理、管理ツール、障害、設計の順に説明。
- SCM/GUI/IIS/AD DS/DC/DHCP/SMB/cmdlet/WinRMを初出で説明。管理者・OS・サービス・アプリの主体を分離。
- 23節に比較表、PowerShell例、イベント例、SVG図を配置。図の矢印は管理関係で通信経路ではないことを明記。
- 障害は観測事実と原因仮説を区別し、サービス再起動前のログ・依存先確認を強調。
- 重大な技術矛盾や説明の飛躍なし。実機実行、ブラウザ描画、版別公式仕様の照合は未実施。

## 公開ゲート
- 原稿・監査・SVGを先行保存・再取得一致後に全文HTML化し、図・表・コード・本文・前後リンク・一覧・旧本文を検証する。

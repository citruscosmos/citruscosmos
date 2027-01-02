# 清水 章彦 / Akihiko Shimizu

日本語 | [English](https://github.com/citruscosmos/citruscosmos/blob/main/README.en.md)

組込み・車載・計測のエンジニアです。複合機（コピー機・プリンター）のエンジン部分の開発に約 10 年、ADAS（先進運転支援システム）の車載 ECU の開発に約 9 年携わり、その後フリーランスになりました。今は、エンジニアのひとり会社、シトラスコスモス合同会社の中の人です。

## 主な分野

- **組込み**: 複合機のエンジン部分、マイコンのファームウェア、組込み Linux
- **車載**: ADAS の車載 ECU
- **計測**: GNSS・慣性計測のデータ、時刻同期（PTP、PPS）、記録したデータの解析（ROS 2 の rosbag など）

## 取り組みと公開しているもの

### AI エージェント

- [abw](https://github.com/citruscosmos/abw) — AI エージェントに仕事を任せるためのワークスペース。仕事ごとに背景・決定・進み具合を残し、いつでも続きから進められます。
- [abw-memory](https://github.com/citruscosmos/abw-memory) — 終わった作業の記録や GitHub のやりとりから、「いつ、何を、なぜ決めたか」を Markdown に残し、AI エージェントが引けるようにする道具。本文と一緒に元の場所（URL やファイルのパス）も残すので、元がなくなっても記録は読めます。abw のメモリの部分として作っていますが、単独でも使えます。検索も取り込みも手元の PC の CPU で動き、記録を外に送りません。
- [my-voice-input](https://github.com/citruscosmos/my-voice-input) — 登録した自分の声だけを文字にする、日本語の音声入力アプリ。AI エージェントへの入力用に作りました。音声認識は手元の PC の CPU だけで動き、声も文字も外に送りません（Windows 用の試作版）。
- [amcp](https://github.com/citruscosmos/amcp) — AI との作業を「意図・証拠・差分・気づき」の形で記録するプロトコルの提案と、記録用の CLI（開発初期）。

### 小さな事業の効率化

自分でも小さな会社を運営している立場から、小規模事業者やフリーランスの事務を軽くする仕組みづくりにも取り組んでいます。その一つとして、上の abw を使ってバックオフィスの業務を自動化する仕組みを作成中です。まず自分の会社の運営で試しながら改良しています。

### 組込み

- [tiny_pps](https://github.com/citruscosmos/tiny_pps) — 以前に作った、USB PD PPS を使う小型の可変電圧電源の試作。ファームウェア、配線図、3D プリントのケース。

## 連絡先

お仕事のご相談は akihiko.shimizu@citruscosmos.jp へ。各リポジトリの不具合や質問は、それぞれの Issue へお願いします。

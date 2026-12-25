# AWS Certified Cloud Practitioner（CLF-C02）合格までの学習記録

<img src="https://images.credly.com/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" alt="AWS Certified Cloud Practitioner の認定バッジ" width="160" />

## 受験概要

2026 年 12 月 20 日に AWS Certified Cloud Practitioner（CLF-C02）を受験し、換算スコア 890 点（1,000 点満点、合格基準 700 点）で合格した。

[AWS 公式試験ガイド](https://docs.aws.amazon.com/ja_jp/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html)

今後のキャリアを見据え、AWS の知識を体系的に身につけるため、認定資格の取得を目指した。
最初の資格には、クラウドの基本概念と AWS の主要サービスを幅広く扱う CLF を選んだ。

<!--
試験対策期間が分かったら、「約○週間」のように短く添える。
-->

## AWS の個人学習に使用した教材

CLF 対策を始めた時点で、エンジニアとしての実務経験は約 3 年、AWS の業務利用経験は 1 年未満だった。

業務で初めて AWS に触れ、サービスの役割や使い方に関心を持った。
受験を決める前から、書籍と Udemy の講座で AWS を学んでいた。

| 種類  | 教材                                                                                                                                                  | 主な内容                                                                               |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 書籍  | [図解即戦力 Amazon Web Servicesのしくみと技術が これ1冊でしっかりわかる教科書［改訂2版］](https://gihyo.jp/book/2025/978-4-297-14820-1)（技術評論社） | クラウドとネットワークの基礎、AWS の主要サービスのしくみ                               |
| Udemy | [AWS：ゼロから実践するAmazon Web Services。手を動かしながらインフラの基礎を習得](https://www.udemy.com/course/aws-and-infra/)                         | Amazon VPC と Amazon EC2 を使ったネットワークとサーバーの構築                          |
| Udemy | [AWS 学習の決定版：手を動かしながら2週間で学ぶ AWS 基本から応用まで](https://www.udemy.com/course/aws-14days/)                                        | AWS の主要サービスを使った環境構築、CI/CD、AWS CloudFormation によるインフラのコード化 |
| Udemy | [〖完全版〗AWS ECSコンテナアプリケーション開発（入門から実践まで）](https://www.udemy.com/course/ok-aws-ecs/)                                         | Amazon ECS でのコンテナアプリケーションのデプロイとオートスケーリング                  |
| Udemy | [10日間で学ぶ サーバーレス on AWS：ハンズオンで身につけるモダンアーキテクチャ入門](https://www.udemy.com/course/aws-serverless-10days/)               | AWS Lambda、Amazon API Gateway、Amazon DynamoDB を使ったサーバーレス Web アプリの構築  |

## 試験対策に使用した教材

| 種類              | 教材                                                                                                                                                                                                                                     | 用途                                           |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| 書籍              | [AWS認定資格試験テキスト　AWS認定 クラウドプラクティショナー　改訂第3版](https://www.sbcr.jp/product/4815625382/)（SB クリエイティブ）                                                                                                   | 試験範囲の知識を体系的に整理する               |
| Ping-t            | [最強WEB問題集 AWS クラウドプラクティショナー(CLF-C02)](https://mondai.ping-t.com/g/articles/213)                                                                                                                                        | CLF-C02 の問題演習を行う                       |
| Udemy             | [【CLF-C02版】最多合格実績のAWS 認定クラウドプラクティショナー 模擬試験問題集（6回分390問）](https://www.udemy.com/course/aws-4260/)                                                                                                     | 本試験を想定した形式で演習し、理解度を確認する |
| AWS Skill Builder | [AWS Cloud Practitioner Essentials (日本語実写版)](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials-/J3USM8JWUK?parentId=ARPRRYQVE4)                                                                          | AWS の基本概念や主要サービスを学ぶ             |
| AWS Skill Builder | [Domain 1 Review: AWS Certified Cloud Practitioner (CLF-C02 - 日本語)](https://skillbuilder.aws/learn/QQG3HTG5X9/domain-1-review-aws-certified-cloud-practitioner-clfc02--/8FB9E44XJS?parentId=ARPRRYQVE4)                               | クラウドのコンセプトを復習する                 |
| AWS Skill Builder | [Domain 2 Review: AWS Certified Cloud Practitioner (CLF-C02 - 日本語)](https://skillbuilder.aws/learn/C2QPSGKG9W/domain-2-review-aws-certified-cloud-practitioner-clfc02--/PDETZ3EDK2?parentId=ARPRRYQVE4)                               | セキュリティとコンプライアンスを復習する       |
| AWS Skill Builder | [Domain 3 Review: AWS Certified Cloud Practitioner (CLF-C02 - 日本語)](https://skillbuilder.aws/learn/D42FCU5QXG/domain-3-review-aws-certified-cloud-practitioner-clfc02--/TEMU3BPKNB?parentId=ARPRRYQVE4)                               | クラウドテクノロジーとサービスを復習する       |
| AWS Skill Builder | [Domain 4 Review: AWS Certified Cloud Practitioner (CLF-C02 - 日本語)](https://skillbuilder.aws/learn/SZH438F6RP/domain-4-review-aws-certified-cloud-practitioner-clfc02--/5GW1A7UZF3?parentId=ARPRRYQVE4)                               | 請求、料金、サポートを復習する                 |
| AWS Skill Builder | [Official Practice Question Set: AWS Certified Cloud Practitioner (CLF-C02 - 日本語)](https://skillbuilder.aws/learn/E4W52ZKK6P/official-practice-question-set-aws-certified-cloud-practitioner-clfc02--/7Z82N2MBYU?parentId=ARPRRYQVE4) | 公式練習問題で出題形式を確認する               |

<!--
対策書は読んだ章や範囲、章末問題の使用状況を記載する。
Ping-t は演習の種類、問題数や範囲、復習した範囲を記載する。
Udemy は取り組んだ模試とその回数、解説の使い方を記載する。
-->

### AWS Skill Builder の受講実績

![AWS Skill Builder のトレーニングアクティビティ。6 件の教材の完了状況、開始日、完了日、所要時間を表示している。](screenshots/aws-skill-builder-training-activity.png)

### Udemy の演習実績

#### 基本レベル

![Udemy の模擬試験（基本レベル①）の演習結果（2 回分）](screenshots/udemy-basic-level-01.png)

![Udemy の模擬試験（基本レベル②）の演習結果（2 回分）](screenshots/udemy-basic-level-02.png)

#### 本番レベル

![Udemy の模擬試験（本番レベル①）の演習結果（2 回分）](screenshots/udemy-exam-level-01.png)

![Udemy の模擬試験（本番レベル②）の演習結果（2 回分）](screenshots/udemy-exam-level-02.png)

![Udemy の模擬試験（本番レベル③）の演習結果（2 回分）](screenshots/udemy-exam-level-03.png)

![Udemy の模擬問題（本番レベル④）の演習結果（2 回分）](screenshots/udemy-exam-level-04.png)

### Ping-t の演習実績

![Ping-t の全体実績。未出題 400 問、ミス 32 問、ヒット 106 問、コンボ 0 問。](screenshots/ping-t-overall-progress.png)

## 学習の進め方

### 試験対策の期間と学習時間

<!--
CLF 向けの対策を始めた日または時期と、受験までの期間を記載する。
合計の学習時間や、通勤・昼休憩などに使った時間の目安を、分かる範囲で記載する。
概算には「約」を付ける。
-->

### 時期ごとの取り組み

<!--
読書や問題演習を始めた時期、公式教材を使った時期、受験直前に行ったことなどを、実際の順序に沿って整理する。
日付が分かる取り組みは日単位で、まとめて把握している取り組みは期間単位で記載する。
学習時間は「その日で約○分」「期間合計で約○時間」のように、対象の単位を添える。

| 日付・期間 | 取り組んだ内容 | 学習時間の目安 |
| --- | --- | --- |
|  |  |  |
-->

### 教材の組み合わせ方と復習

<!--
読書と問題演習をどう組み合わせたか、どの段階で模試や公式教材を使ったかを記載する。
間違えた問題や理解が曖昧だった箇所を、何を使ってどう確認し直したかを記載する。
-->

## AWS IoT Core

基本的には、IoTデバイスとやりとりをするもの  
IoTデバイスが取得したセンサーデータをAWS IoTに投げ、モデルを作成して再度デバイスへ投げ返し改良していくスタイル。

https://aws.amazon.com/jp/iot/  
デバイスソフトウェアとして、エッジ側にもソフトウェアを提供している

https://aws.amazon.com/jp/iot-core/
> AWS IoT Core ではデバイスをクラウドや他のデバイスに簡単に接続できます。AWS IoT Core では、断続的な接続を許容し、デバイスのコードフットプリントを削減し、必要なネットワーク帯域幅を削減するよう特別に設計された HTTP、WebSocket、MQTT といった軽量の通信プロトコルをサポートしています。また、AWS IoT Core では他の業界標準およびカスタムプロトコルをサポートしており、別のプロトコルを使用しているデバイス間でも相互に通信できます。

手軽にアクセスできるためのものだろう、入り口のような

> AWS IoT Core を使用すると、AWS Lambda、Amazon Kinesis、Amazon S3、Amazon SageMaker、Amazon DynamoDB、Amazon CloudWatch、AWS CloudTrail、Amazon QuickSight といった AWS の各種サービスを簡単に使用できます。

なので、`IoT Core --- Lambda --- DynamoDB`で、データを保存したり、データを呼び出したりはできる  
API Keyがあれば情報は引き出せるし問題なく完結できる
ただ、イマイチIoT Coreが何をやるかわからない

https://ap-northeast-1.console.aws.amazon.com/iot/home?region=ap-northeast-1#/tutorial?step=1

ルールエンジンでセンサーから受け取った内容に応じてどうゆうアクションをとるかのルールを決定する

> ルールエンジンによって、AWS Lambda 関数や DynamoDB テーブルといったクラウドエンドポイントにメッセージをルーティングできます。
> https://docs.aws.amazon.com/ja_jp/iot/latest/developerguide/iot-rule-actions.html

## AWS IoT Analytics

https://aws.amazon.com/jp/iot-analytics/#

> IoT 分析プラットフォームの構築に通常伴うコストや複雑さについて心配する必要はありません。このサービスは、IoT アプリケーションや機械学習のユースケースで最適かつ正確な判断を下すために、IoT データを分析してインサイトを得る最も簡単な手段です。

ドキュメントはこちら  
https://docs.aws.amazon.com/iotanalytics/index.html  
ざっくりいうとセンサーデータの分析ができる。前処理もやってくれて、事前学習用のモデルも準備している  
また、関係性の高い外部情報も持ってこれる（天気とか気温とか）

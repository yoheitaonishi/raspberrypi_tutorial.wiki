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


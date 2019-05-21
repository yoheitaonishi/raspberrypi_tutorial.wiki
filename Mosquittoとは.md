https://qiita.com/n-yamanaka/items/73e4d3022186732b4e88  


> MQTT（MQ Telemetry Transport）はPublish/Subscribeモデルに基づく軽量なメッセージプロトコルで、Publisher（発信者）はServer（MQTTでは「Broker」と呼ぶのが一般的らしい）にメッセージを送信し、Subscriber（受信者）はBrokerからメッセージを受信します。直に通信した方が効率よさそうに見えますが、Subscriberが増えてもPublisherの負荷は変わらないメリットがあります。
> で、Mosquittoは、MQTT Brokerのオープンソース実装です。


https://l-w-i.net/t/mosquitto/flow_001.txt
通信フロー
```

Publisher      Broker      Subscriber
-------------------------------------
                +--+
CONNECT  -----> |  |
CONNACK  <----- |  |
                |  |
PUBLISH  -----> |  |
                |  | ----> PUBLISH
PUBACK   <----- |  |
                |  |
DISCONNECT ---> |  |
                +--+
-------------------------------------
```
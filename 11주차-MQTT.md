
```
 #include "EspMQTTClient.h" // MQTT 관련 라이브러리
 #include "DHT.h" // DTH.h 라이브러리 추가
 DHT dht(13, DHT11); // DHT 설정 dht(핀, DHT 종류)

 EspMQTTClient client(
     "AndroidAPab88", // SSID(와이파이 이름)
     "a123456788", // PW (와이파이 비밀번호)
     "mqtt-dashboard.com", // MQTT Broker 서버 IP (MQTT 브로커 사이트 주소)
     "power", // 클라이언트 이름(https://www.hivemq.com/demos/websocket-client/?fbclid=IwAR0BcrMLb13Doq5yrz-6aAo9PyMYH7btV8tD_bY11Olu12yRnScyu7G23xw 여기에 들어갈 때 나오는 "ClientID"를 가리킴.)
     1883 // MQTT 포트번호(1883를 입력해야 되는 것 같음.)
 );

 char temp[10];
 char humid[10];

 float tem;
 float hum;

 void setup() {
     Serial.begin(9600); // 함수 괄호 안의 숫자는 시리얼 통신 속도를 의미, 9600(9600bps (비트/초))는 가장 일반적인 값
     dht.begin(); // 센서와 통신하기 전 적절한 대기 시간을 설정하고, 통신 프로토콜을 초기화하는 함수, DHT11와의 통신 초기화하고, 측정을 시작하기 위한 작업을 수행하는 함수

     client.enableDebuggingMessages(); // MQTT 클라이언트가 디버그 메시지를 출력하게 해주는 함수.
     client.enableLastWillMessage("smartDevice/info", "I am going offline"); // 해당 MQTT topic에 클라이언트가 비정상적으로 연결이 끊어질 때 브로커에게 보낼 메시지를 정의하는 함수. 
 }

 void onConnectionEstablished() {
 }

 void loop() {
     client.loop();

     tem = dht.readTemperature(); // 온도 값 저장
     hum = dht.readHumidity(); // 습도 값 저장

     sprintf(temp, "%.1f", tem); // 실수형을 sprintf() 함수를 통해 소수점 아래 두번째까지의 숫자(그 이후는 반올림)을 문자열 형식으로 바꾸는 함수.
     sprintf(humid, "%.1f", hum);

     Serial.print("Temperature : "); Serial.print(tem); Serial.println("*C");
     Serial.print("Humidity : "); Serial.print(hum); Serial.println("%");

     client.publish("smartDevice/DHT_temp", temp); // MQTT broker한테 "smartDevice/DHT"이라는 Topic에 메시지를 publish할 때 사용.
     client.publish("smartDevice/DHT_humid", humid);
     delay(15000);
}
```

![image](https://github.com/attain0912/save/assets/100738584/68e05153-8a23-4fd7-b7e6-b199334bae27)

![image](https://github.com/attain0912/save/assets/100738584/79df8eae-6e28-4f6f-bc7c-0e97c9b82490)

![image](https://github.com/attain0912/save/assets/100738584/01979425-23b5-4ce7-8e5f-6864bb13e5d2)



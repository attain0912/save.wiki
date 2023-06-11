### MQTT란 무엇이며 특징은 무엇인가?

* MQTT란  낮은 대역폭의 소형 디바이스에 최적화된 메시징 프로토콜이다.

위의 사항에 의해 ESP32같이 소형 디바이스에서 사용이 적합하기에 이번 실습에서 사용 할 것이다.

***

esp32와 연결할 MQTT사이트 주소: https://www.hivemq.com/demos/websocket-client/?fbclid=IwAR0BcrMLb13Doq5yrz-6aAo9PyMYH7btV8tD_bY11Olu12yRnScyu7G23xw

1. 아두이노 IDE의 라이브러리에서 "EspMQTTCLient..."를 설치한다.

![image](https://github.com/attain0912/save/assets/100738584/af58eae1-68c5-4000-a945-a9cae700c903)

2. MQTT 사이트 설정

![image](https://github.com/attain0912/save/assets/100738584/fbf65e67-4d71-4286-9f2c-fc275c5f664e)

위 사이트에 들어가서 아래 코드의 EspMQTTClient client() 내부에 들어가는 값들을 설정해 준 뒤 connect를 눌러서 연결해 준다.

3. subscriptionS 추가

![image](https://github.com/attain0912/save/assets/100738584/afd8d45c-6357-4944-8cc3-5dd5dea7a7fb)

그 다음 connectiong 아래의 subscriptions의 "add new topic subscription"을 눌러서 코드 최 하단의 두개의 주석의 내용을 적어 총 두개를 생성해준다.

4. 코드

```
 #include "EspMQTTClient.h"
 #include "DHT.h"
 DHT dht(13, DHT11); // dht11의 data선을 esp32의 13번 포트에 연결

EspMQTTClient client(
  "AndroidAPab88", //wifi 이름
  "a123456788", //wifi 비밀번호
  "mqtt-dashboard.com", //MQTT host name
  "rudanr0302", //MQTT Username
  "c92335312426", //MQTT Password
  "esp32"// 보드 종류
);

 char temp[10];
 char humid[10];

 float tem;
 float hum;

 void setup() {
     Serial.begin(9600);
     dht.begin();
     client.enableDebuggingMessages();
     client.enableLastWillMessage("smartDevice/info", "I am going offline");
 }

 void loop() {
     client.loop();

     tem = dht.readTemperature();
     hum = dht.readHumidity();

     sprintf(temp, "%.1f", tem);
     sprintf(humid, "%.1f", hum);

     Serial.print("Temperature : "); Serial.print(tem); Serial.println("*C");
     Serial.print("Humidity : "); Serial.print(hum); Serial.println("%");

     client.publish("temp", temp); // ""안의 내욜을 "add ~~~"에 붙여넣기
     client.publish("humid", humid); // ""안의 내욜을 "add ~~~"에 붙여넣기
     delay(2000); // 2초 간격으로 최신화
}
```

5. 업로드

연결이 되었으면 아두이노 IDE의 시리얼 모니터에서와 MQTT사이트에서의 모습이 각각 아래의 사진처럼 나오게 된다.

![image](https://github.com/attain0912/save/assets/100738584/a79c5173-d0c6-4c24-a1cd-3d08405d0ad5)

# 실습으로 알게 된 점

정말 이걸 하면서 몇 시간 동안이나 해결하지 못 하여서 실패로 보고서를 작성하려고 하였으나, 그럼에도 이렇게 노력을 했음에도 남들도 다 본 겨로가를 실패로 하기에는 내키지 않아서 계속하다보니 결국에는 해냈기며 이러한 일련의 과정이 있었기에 이 보고서에 나온 내용 만큼을 잘 잊지 못 할 것 같다.

# 어려웠던 점과 해결방식

사실 다른 학생들이 한 것을 그대로 실행하였을 때에는 정말 잘 안됬다. 특히나 MQTT와의 연결이 가장 문제였는데, 이 부분은 외국 GITHUB 작성자의 내용을 도움을 해결을 하였다.(EspMQTTClient client() 내부 코드)
사실 위의 방법이 가장 깔끔한 것 같다.  -> GITHUB 주소(https://github.com/plapointe6/EspMQTTClient)
윈도우 + R을 누른 뒤 cmd를 기입한후 엔데터를 누르면 cmd창이 켜지면 "ipconfig"를 치고 엔터를 누르면 나오는 ipv4 주소의 xxx-xxx=xxx=xxx를 기억해주어야 한다.(아래사진 참고)

![image](https://github.com/attain0912/save/assets/100738584/672fe43e-601f-46be-84d0-7ecbf55c78f7)

그 후 다시 cmd창을 켜준뒤 node-red를 기입하고 나오는 문장의 마지막 부분의 htttps://~~~부분을 chrome 등의 검색창에 붙여널기를 해서 들어가준다.

그 뒤 사이트 좌측에 있는 블럭칸의 블럭을 이용해 다음 사진의 모양을 완성해 준다. 

![image](https://github.com/attain0912/save/assets/100738584/5b9453e1-4499-4e45-8b84-fa31ad7ac176)
(http in 블럭과 dehug  블럭 사용)

http in 블럭을 더블클릭후 나오는 오른쪽 창의 url 부분에 "/원하는 단어"를 기입 후 새로운 검색 창을 띄운다.

그 검색창에 "http://ipv4 주소:1880/http in 주소기입한 내용?temperature=30"을 기입후 엔터를 누르면 아래와 같은 화면이 나온다.

![image](https://github.com/attain0912/save/assets/100738584/b8d67700-ae35-4d57-ba88-d2b10cd91127)

그 뒤 다시 node-red로 가서 

![image](https://github.com/attain0912/save/assets/100738584/d51fe1ba-9502-47e0-a257-76f131d6567e)

위의 사진대로 우측 상단의 !가 눌러져 있는걸 지뢰모양을 눌러 이의 화면대로 나오는지 확인한다.

그 다음 function이라는 새로운 블럭을 http in과 연결해 준뒤 더블클릭하여 다음 내용을 기입한다.

"msg.payload\msg.payload.temperature;"(아래사진)

![image](https://github.com/attain0912/save/assets/100738584/c36c3d6a-d201-4450-9744-d7775f5674e2)

그 후 우측 상단의 배포하기를 눌러 debug가 재대로 연결되었는지 확인한다.(아래사진 참조)

![image](https://github.com/attain0912/save/assets/100738584/fa96c088-95ee-4857-90d8-2abbfaf9295d)

![image](https://github.com/attain0912/save/assets/100738584/41baa27b-e3e0-4fbc-86c0-818fe16193f8)

그 뒤 우측 상단의 아래화살표를 눌러 dashboard를 누른뒤 layout을 새로 만든후 그 안의 group도 새로 만든다.

그리리고 아래의 사진대로 text와 gauge 블럭을 function과 연결후 각각 더블클릭해서 그 안의 그룹을 새로 만든 그룹으로 바꿔준다. 

![image](https://github.com/attain0912/save/assets/100738584/43f7b8ef-1bf1-4fb4-bb5f-5e3d66d0c5fa)

그 뒤 우측의 layout이 있는 목록의 네모와 화살표가 있는 그림을 눌러주면 아래의 화면을 확인할 수 있다. 
![image](https://github.com/attain0912/save/assets/100738584/841a9430-da7e-482b-8434-48d4fc5a81f4)


![image](https://github.com/attain0912/save/assets/100738584/04f0ca02-4f5a-456f-ab89-055e3c961918)

그 뒤 http in블럭을 function과 연결 후 상태코드를 200으로 기입후 재 배포를 한뒤 데이터를 보내는 사이트에 정상적으로 30이 출력되는 모습을 볼 수 잇다.

![image](https://github.com/attain0912/save/assets/100738584/bf83ff31-27da-414c-b03a-497275e4ce3e)

---추가---

추가로 thingspeak와 esp32, 그리고 dht11을 연결하여 작동하는 것을 간단하기 올리겠다.

```
#include <WiFi.h>
#include <WiFiClient.h>
#include <DHT.h>

#define WIFI_SSID "KT_GiGA_5G_Wave2_FDB0"
#define WIFI_PASSWORD "4dhdbgx204"
#define DHT_PIN 13 // DHT11 센서 연결 핀
#define DHT_TYPE DHT11

#define THINGSPEAK_SERVER "api.thingspeak.com"
#define THINGSPEAK_API_KEY "7OWWUL25WGUBU610"
#define THINGSPEAK_CHANNEL_ID 2153944

DHT dht(DHT_PIN, DHT_TYPE);

WiFiClient client;

void setup() {
  Serial.begin(115200);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }

  Serial.println("Connected to WiFi!");

  dht.begin();
}

void loop() {
  float temperature = dht.readTemperature(); // 온도 읽기
  float humidity = dht.readHumidity(); // 습도 읽기

  if (isnan(temperature) || isnan(humidity)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" °C, Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  if (client.connect(THINGSPEAK_SERVER, 80)) {
    String data = String("field1=") + String(temperature) +
                  "&field2=" + String(humidity);

    String request = String("POST /update HTTP/1.1\n") +
                     "Host: " + String(THINGSPEAK_SERVER) + "\n" +
                     "Connection: close\n" +
                     "X-THINGSPEAKAPIKEY: " + String(THINGSPEAK_API_KEY) + "\n" +
                     "Content-Type: application/x-www-form-urlencoded\n" +
                     "Content-Length: " + String(data.length()) + "\n\n" +
                     data;

    client.print(request);

    Serial.println("Sending data to ThingSpeak...");

    delay(2000); // ThingSpeak 서버에 전송을 위해 충분한 지연 시간

    client.stop();
  }
  else {
    Serial.println("Failed to connect to ThingSpeak!");
  }

  delay(5000); // 5초마다 전송
}
```

코드는 위의 코드를 사용하되 esp32와 dht11의 data의 연결은 13번 포트로 해야한다.

잘 기입한 후 업로드 후 thingspeak의 모니터를 보면 정상적으로 작동하는 모습을 볼 수 있다.

![image](https://github.com/attain0912/save/assets/100738584/5d213f1e-2c14-4d6c-a655-b2e88d12c66e)

---------------------------------------------------------------------------------------------------------------------------------------------------------
후기: 하고 난뒤 생각해도 그렇게 쉽지는 않았던 것 같지만 그래도 해냈다는 것에 의의를 둬야겠다.
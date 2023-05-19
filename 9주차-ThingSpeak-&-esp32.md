![image](https://github.com/attain0912/save/assets/100738584/0892b0cb-d8be-4b70-88ff-63fddbf2a0f5)

위 사이트(https://thingspeak.com/)에 접속하여 회원가입 후 이동되는 다음 페이지(아래 사진)에서 "New Channel"을 눌러 새 채널을 만든다.

![image](https://github.com/attain0912/save/assets/100738584/12d784c0-136b-4858-8a2e-af5af6af7de9)

![image](https://github.com/attain0912/save/assets/100738584/63573dcf-7da5-482b-b419-3f983f86a125)

이후 위의 사진대로 화면이 이동된다면 채널생성은 끝이다.

또한 위 사진에서의 채널이름 아래의 channel ID:xxxxxxxxx의 x(숫자)부분과 API의 "Write API Key"의 key를 기억해야 한다.

```
#include <WiFi.h>
#include <ThingSpeak.h>

const char* WifiID = ;//와이파이 ID
const char* WifiPass = ;//와이파이 비밀번호

WiFiClient client;
const long chanID = ;//thingspeak의 채널 ID
const char* WriteKey = ;//thingspeak의 Write API key

void setup() {
    Serial.begin(9600);
    delay(10);
    initWiFi();
    ThingSpeak.begin(client);
}

void loop() {
    for(int i = 0; i < 4; i++) {
        ThingSpeak.writeField(chanID, 1, i, WriteKey);
        delay(15000);
    }
}

void initWiFi() {
    WiFi.begin(WifiID, WifiPass);
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.println(".");
    }
}
```

코드의 경우 그대로 사용하는데 주석으로 된 내용을 바탕으로 4개의 값을 입력한 후 사용하여야 한다.

```
#include <WiFi.h>
#include <ThingSpeak.h>

const char* ssid = "[WIFI 이름]";
const char* password = "[WIFI password]";
WiFiClient client;
unsigned long ch1_ID = 2154528;
const char* ch1_WriteKey = "I2FS3AJV7RE8BQAY";

void setup() {
  Serial.begin(115200);
  delay(10);
  initWiFi();
  ThingSpeak.begin(client);
}
void loop() {
  int i;
  for (i = 0; i < 4; ++i) {
    ThingSpeak.writeField(ch1_ID, 1, i, ch1_WriteKey);
    delay(2000);
  }
}
void initWiFi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println(".");
  }
}
```
## "Thing Speak"이 무엇인가?

* 사용자가 데이터를 업로드하고 다른 사용자와 고융할수 있는 다양한 오픈 소스 기능을 제공하는 인터넷상으 iot 플랫폼이다.
 
* MATLAB를 이용한 데이터 분석도 가능하며, 이를 통해 사용자는 IoT장치에서 수집한 데이터를 쉽게 분석하고, 다양한 분야에서 활용할 수 있다.


***


![image](https://github.com/attain0912/save/assets/100738584/0892b0cb-d8be-4b70-88ff-63fddbf2a0f5)

위 사이트(https://thingspeak.com/)에 접속하여 회원가입 후 이동되는 다음 페이지(아래 사진)에서 "New Channel"을 눌러 새 채널을 만든다.

![image](https://github.com/attain0912/save/assets/100738584/12d784c0-136b-4858-8a2e-af5af6af7de9)

![image](https://github.com/attain0912/save/assets/100738584/63573dcf-7da5-482b-b419-3f983f86a125)

이후 위의 사진대로 화면이 이동된다면 채널생성은 끝이다.

또한 위 사진에서의 채널이름 아래의 channel ID:xxxxxxxxx의 x(숫자)부분과 API keys의 "Write API Key"를 기억해야 한다.

해당작업은 노트북으로 진행하는 것이 쉽다.

```
#include <WiFi.h>
#include <ThingSpeak.h>

const char* ssid = "wifi 이름";
const char* password = "wifi 비밀번호";
WiFiClient client;
unsigned long ch1_ID = thingspeak 채널 id;
const char* ch1_WriteKey = "write api key";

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

코드의 경우 그대로 사용하는데 주석으로 된 내용을 바탕으로 4개의 값을 입력한 후 사용하여야 한다.

또한 와이파이의 경우 핸드폰의 핫스팟을 켜서 핫스팍 이름과 비밀번호로 기입을 해주면 되다.

노트북에 핫스팟을 연결해 주고 위 코드의 wifi 이름과 비밀번호에 기입하면 된다.

esp32에 코드 업로드 이후 thinspeak의 채널화면에 들가면 그래프가 아래의 사진과 같이 작성되는 것을 볼 수 있다.

![image](https://github.com/attain0912/save/assets/100738584/4aa12e0c-ff10-4f05-9f8c-61b73450fa0f)

또한 add widgets을 통해 다양한 상태를 업로드 할 수있다.

![image](https://github.com/attain0912/save/assets/100738584/42a7a117-b088-475a-a493-e1896f802be5)

---------------------------------------------------------------------------------------------------------------------------------------------------------

후기: 와이파이 이름만 틀리지 않게 기입했으면 일찍 끝났을 테지만 그래도 할만했다.

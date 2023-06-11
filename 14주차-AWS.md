AWS란 Amazon Web Services의 약자로 아마존이 제공하는 클라우딩 컴퓨팅 플랫폼이다. AWS는 다양한 사용자를 대상으로 쉽게 IT 인프라를 구성하여 사용할 수 있도록 지원을 한다.

### 클라우딩 컴퓨팅이랑 무엇이가?

클라우딩 컴퓨팅은 사용자의 직접적인 관리 없이도 데이터 스토리지와 컴퓨팅 파워와 같은 컴퓨터 시스템 리소스를 사용자가 필요할 때마다 제공하는 것을 말하는데 확장성, 고

가용성, 유연성, 비용절감 면에서 일반인이 개인적으로 인프라를 구성하는 것 보다 훨씬 더 가성비적인 구성이 가능하며 자원 활용 면에서도 상당한 절약이 가능하다.

### AWS의 장점

아무래도 아마존이라는 대기업에서 제공하는 서비스인 만큼 안전성과 신뢰성이 탄탄하며, 다양한 사람을 대상으로 한 서비스인 만큼 확장성과 유연성에서 보다 나은 서비스를 

제공해준다. 또한 AWS에서 제공하는 다양한 데이터베이스, 인공지능, 인터넷 등을 사용 가능하여, 가장 중요한 비용면에서 효율적인 사용이 가능하다.

### AWS의 단점

사실 무엇이든 처음 하는 사람에게는 복잡하다는 단점과 함께 이것을 사용하면 이 서비스들에 대한 의존석이 강해저서 다른 플랫폼으로의 이전이 쉽지가 않게 된다.


---------------------------------------------------------------------------------------------------------------------------------------------------------



먼저 위의 사이트에 접속을 하여 로그인 후 AWS IOT 콘솔로 이동한다.

사물등록에서 새 사물을 등록 후 인증서 -> 인증서 생성으로 생성한 인증서를 다운로드 후 "사물 정책 생성"을 선택하여 사물 정책을 생성한다.

### 코드

```
#include <pgmspace.h>
#include "secrets.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include "WiFi.h"

#define SECRET
#define THINGNAME "Mtest"
// The MQTT topics that this device should publish/subscribe
#define AWS_IOT_PUBLISH_TOPIC   "outTopic"
#define AWS_IOT_SUBSCRIBE_TOPIC "inTopic"

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);
const char WIFI_SSID[] = "i2r";
const char WIFI_PASSWORD[] = "00000000";
const char AWS_IOT_ENDPOINT[] = "*****************.iot.us-east-2.amazonaws.com";

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);
const char WIFI_SSID[] = "i2r";
const char WIFI_PASSWORD[] = "00000000";
const char AWS_IOT_ENDPOINT[] = "*****************.iot.us-east-2.amazonaws.com";

void connectAWS()
{
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  
  // Wi-Fi 연결을 수행합니다.
  // Wi-Fi가 연결될 때까지 연결 상태를 확인합니다.

  // Configure WiFiClientSecure to use the AWS IoT device credentials
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);
  
  // AWS IoT의 장치 인증서와 개인 키를 사용하여 WiFiClientSecure를 구성합니다.

  // MQTT 브로커에 연결합니다.
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);
  
  // 메시지 처리기를 생성합니다.

  // AWS IoT에 연결을 시도합니다.
  while (!client.connect(THINGNAME)) {
    delay(100);
  }
  
  // AWS IoT에 연결되면 구독을 수행합니다.
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);
}

void publishMessage()
{
  // 센서 데이터를 JSON 형식으로 만듭니다.
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["sensor_a0"] = analogRead(0);
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // print to client

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);

//  StaticJsonDocument<200> doc;
//  deserializeJson(doc, payload);
//  const char* message = doc["message"];
}

void setup() {
  Serial.begin(9600);
  connectAWS();
}

void loop() {
  publishMessage();
  client.loop();
  delay(1000);
}


```


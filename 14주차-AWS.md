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
#include "secrets.h"  // WiFi 네트워크 이름과 암호를 정의하는 secrets.h 파일을 포함합니다.

#include <WiFiClientSecure.h>

#include <MQTTClient.h>

#include <ArduinoJson.h>

#include "WiFi.h"

#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"  // MQTT로 게시할 토픽을 정의합니다.

#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"  // MQTT로 구독할 토픽을 정의합니다.

WiFiClientSecure net = WiFiClientSecure();  // 안전한 WiFi 클라이언트를 생성합니다.

MQTTClient client = MQTTClient(256);  // MQTT 클라이언트를 생성합니다.

void connectAWS()

{

  WiFi.mode(WIFI_STA);  // WiFi를 Station 모드로 설정합니다.

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);  // WiFi 네트워크에 연결합니다.

  Serial.println("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED) {  // WiFi 연결이 완료될 때까지 대기합니다.

    delay(500);

    Serial.print(".");

  }
  
  net.setCACert(AWS_CERT_CA);  // AWS IoT 장치 자격 증명을 설정합니다.

  net.setCertificate(AWS_CERT_CRT);

  net.setPrivateKey(AWS_CERT_PRIVATE);

  client.begin(AWS_IOT_ENDPOINT, 8883, net);  // AWS IoT 엔드포인트 및 포트로 MQTT 클라이언트를 설정합니다.

  client.onMessage(messageHandler);  // 메시지 핸들러를 등록합니다.

  Serial.print("Connecting to AWS IoT");

  while (!client.connect(THINGNAME)) {  // AWS IoT에 연결합니다.

    Serial.print(".");

    delay(100);

  }
  
  if (!client.connected()) {  // 연결이 실패한 경우 처리합니다.

    Serial.println("AWS IoT Timeout!");

    return;

  }

  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);  // 토픽을 구독합니다.

  Serial.println("AWS IoT Connected!");

}

void publishMessage()

{

  StaticJsonDocument<200> doc;

  doc["time"] = millis();

  doc["sensor_a0"] = analogRead(0);

  char jsonBuffer[512];

  serializeJson(doc, jsonBuffer);  // JSON 문서를 직렬화하여 문자열로 변환합니다.

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);  // MQTT 토픽에 메시지를 게시합니다.

}

void messageHandler(String &topic, String &payload)

{

  Serial.println("incoming: " + topic + " - " + payload);

  // JSON 메시지를 처리하는 추가적인 로직을 여기에 추가할 수 있습니다.

}

void setup()

{

  Serial.begin(9600);  // 시리얼 통신을 시작합니다.

  connectAWS();  // AWS IoT에 연결합니다.

}

void loop()

{

  publishMessage();  // 메시지를 게시합니다.

  client.loop();  // MQTT 클라이언트를 처리합니다.

  delay(1000);
}
```


2~4주차에 LED와 저항을 사용하여 실습을 하였다면, 이번 5주차는 I2C LCD Display 과 DHT11를 사용하였다.

![KakaoTalk_20230331_155105826](https://user-images.githubusercontent.com/100738584/229045105-d581ed04-ce0c-4460-b0a8-21c6b29841d9.jpg)

사진은 그 2개를 촬영한 것이며 좌측이 I2C LCD Display, 우측이 DHT11이다.

필자는 이번 실습에서 DHT11로 온도와 습도의 정보를 얻은 뒤 I2C LCD Display에서 그 정보를 나타내는 작업을 하였다.

처음으로는 DHT11로 온도와 습도를 정상적을 감지하게 하는 코드를 사용하였으며, 두번째로는 간단한 문구를 I2C LCD Display에 나타냈으며 마지막으로

DHT11에서 받은 정보를 I2C LCD Display에 나타내는 작업을 하였다. 

오늘 이 실습정리지에는 위의 순서대로의 작업에 대하여 정리하겠다.

# 1. DHT11의 작동

DHP11을 ESP32에서 원활한 사용을 위해서는 먼저 라이브러리를 설치를 해야하므로 먼저 이것부터 하겠다.

## 1-1. library 추가

arduino IDE를 켠후 -> SKETCH -> include library -> manage libraries.. -> "dht sensor library"검색 -> "DHT sensor library by Adafruit"를 install(설치)한다.

![image](https://user-images.githubusercontent.com/100738584/229047731-bb6df2e6-ecba-41c1-bc09-f319af24992b.png)

위 사진을 참고하면 더 쉬울 것이다.

## 1-2. DHT11 회로도

![image](https://user-images.githubusercontent.com/100738584/230638286-d73b04e1-4731-4451-a57a-9d2109e3124d.png)

다음은 회로도 구성인데 위의 그림대로 ESP32와 DHT11을 구성한다.

## 1-3. 코드

```#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN,DHTTYPE);
void setup(){
  Serial.begin(9600);
  dht.begin();
}
void loop(){
  Serial.print(F("Hum: "));
  Serial.print(dht.readHumidity());
  Serial.print(F(" % "));
  Serial.print(F("Temp: "));
  Serial.print(dht.readTemperature());
  Serial.println(F(" *c "));
  delay(2000);
}
```

코드는 위의 코드를 사용한다.

위의 간단한 과정을 거치고나면 DHT11에 불빛이 나오며 arduino IDE -> tool -> serial moniter 로 들어가면 DHT11로부터 받은 

온도 및 습도의 정보를 위의 코드에서 작성한대로 나타내며 아래의 영상과 같이 나타난다.

https://user-images.githubusercontent.com/100738584/229052234-0cd36139-b90d-4999-8ef3-7d9e668b28f7.mp4

(위 영상에는 확실한 가시성을 위하여 인위적으로 온도와 습도를 조절하였다.)

# 2. I2C LCD Display를 키다.

이번 실습을 하면서 가장 난해하였던 부분을 뽑으라면 이 장치를 정상적으로 작동하느 것이였다.

거두절미하고 바로 들어가 보겠다.

## 2-1. library 추가

DHT11과 마찬가지로 I2C LCD Display를 사용하기위해서는 새로운 라이브러리를 설치를 해야 하는데 

설치부터 시작한 후 이어나가도록 하겠다.

설치 방법은 ###1-1과 동일하며 검색을 "LiquidCrystal"라 한후 제일 제일위에 것을 설치해주면 된다.

![image](https://user-images.githubusercontent.com/100738584/230639255-e723833c-d399-4978-b42a-80e3458774ea.png)

위 사진을 참고하면 더 쉬울 것이다.

## 2-2. I2C LCD Display 회로도

![image](https://user-images.githubusercontent.com/100738584/230638078-043961c1-fd0b-4c54-a9c6-7a8643a6eb75.png)

다음은 회로도 구성인데 위의 그림대로 구성을 하면 되되 LCD판이 보이는 것을 기준으로 선을 연결해야 하니 주의가 필요하다.

## 2-3. 코드

```
#include <LiquidCrystal_I2C.h>
LiquidCrystal_I2C lcd(0x27, 16, 2);
void setup() {
  lcd.init();
  lcd.backlight();
}
void loop() { 
  lcd.setCursor(0,0);
  lcd.print("hello, world!");
  delay(1000); 
  lcd.clear();  
  lcd.setCursor(0,1);
  lcd.print("Hello, world!");
  delay(1000);
  lcd.clear();
}
```

코드는 위의 코드를 사용한다.

이번에는 DHT11과 다르게 LCD자체에서 정보가 나오므로 따로 serial moniter를 켤 필요가 없다.

위 코드를 사용하고 나면 화면의 긴 가로를 중심으로 위 아래롤 "HELLO, WORLD"라는 문구가

1초 간격으로 점멸할 것이며 아래 영상을 참고하면 된다.

https://user-images.githubusercontent.com/100738584/230639812-d98d5637-6b09-42ce-b2f3-130eb42de644.mp4

# 3. 마무리

이제 오늘의 목표의 허들을 넘응 준비는 다 됐다.

이제 위에서 했던 2개의 과정을 모두 집합하여 오늘 최종적으로 하고자 하는 목표를 이루어보자.

## 3-1. 최종 회로도

![image](https://user-images.githubusercontent.com/100738584/230638116-8acce500-9cff-4623-8f65-ec84d34fbbb3.png)

위 사진에서 보면 알 수 있듯이 사실 위의 두 과정에서 선이 달라진 것은 없고 그저 두개를 합친 형태이다.

즉 ##2-2에서 구성한 회로에 ##1-2의 것을 추가로 넣기만 하면된다.

## 3-2. 코드 + 마무리

이제 코드로 넘어가보자.

회로도 뿐만 아니라 코드에서 또한 겹치는 부분이 있지만, 아무래도 두개를 합친 것이다 보니 그대로 사용을 할 수는 없고

어느정도의 정리는 필요하다.

아래의 코드를 봐보자.

```
#include "DHT.h"
DHT dht(13,DHT11);

#include <LiquidCrystal_I2C.h>
unsigned long delayTime;

LiquidCrystal_I2C lcd(0x27, 16, 2);
void setup() {
  Serial.begin(9600);
  lcd.init();
  lcd.backlight();
  dht.begin();
}

void loop() { 
 delay(1000); 
 a();
 }

void a(){
  lcd.setCursor(0,0);
  lcd.print(F("HUM: "));
  lcd.print(dht.readHumidity());
  lcd.print(F(" %"));
  lcd.setCursor(0,1);
  lcd.print(dht.readTemperature());
  lcd.print(F(" *c "));
  delay(1000);
  lcd.clear();
}
```

위의 2개의 과정에서의 코드와 비교를 해보면 

#include 에서부터 void setup(){}까지는 그대로 붙여넣기를 하여 작성이 되었으니 논 외로 하고

void loop(){}에 보면 delay(1000); 아래에 a();가 적혀있는데 이는 "a라는 이름의 리턴함수의 정보를 여기에 띄어라"라는 것인데,

이같은 작성을 할때는 리턴함수 하나에 코드를 주저리주저리 작성을 하는 것보다는 몇개의 리텀함수에 있는 내용을 필요 할때마다

불러와서 사용하는 것이 결과적으로 최종적으로 적힌 코드의 해석에 더 편하다는 것과 나중에 고치기가 쉽다는 잡점이 있다.

각설하고 위에서부터 순서대로 "첫줄에 HUM: 쓰고, 습도 받아와서 쓰고, %를 쓰며,

두번째 줄에 온도를 받아와서 쓰고, *C를 쓰는 과정 후 1초간 띄어라"가 a(){}의 내용이고,

이것이 void loop(){}안에 a();형태로 있기에 void loop(){}기준 1초 기다렸다가 a의 냐용을 불러오고,

또 1초 기다리다 a의 내용을 작성하게 하는 것이 loop문이기에 계속 해서 반복하게 되는 것이다.

이 코드의 작동영상을 마지막으로 글을 마무리 하겠다.

https://user-images.githubusercontent.com/100738584/230367784-f07d4c6d-a1ef-4a38-a902-a406d675a6a9.mp4

후기: 지난번까지와는 다르게 완전히 새로운 2개의 장치를 사용하다보니 난해한 상황이 좀 있었지만 무사히 끝냈다는 점에서 다행으로 여긴다.
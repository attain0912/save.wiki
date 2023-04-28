완성을 조금 미뤄야겠다. (4/28만으로 좀 부족했음 할것도 있어서)

이번에는 내가 작성한 코드에 근거하여 작동하는 것이 아닌, 나의 의지에 의해서 작동하게 만들어 보겠다.

그러기위해서 핸드폰의 블루투스기능을 사용하여 ESP32와 연결하여 특정 메세지를 보내었을 때 어떠한 작동을 할 수 있도록 하겠다.

가장 간단한 방법인 LED를 사용한 방식으로 진행하겠다.

# 1. 진행

## 1-1. 회로도

![image](https://user-images.githubusercontent.com/100738584/233630268-61302bad-9295-4549-9c0c-3d97a4373f1c.png)

LED의 -부분을 ESP32의  GNE에, +부분을 저항을 통한 22번 포트에 연결을 해준다.

## 1-2. 코드

```
#include "BluetoothSerial.h"  
#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif
BluetoothSerial SerialBT;  
#define LED2 22    
void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32_Mnsung"); 
  Serial.println("The device started, now you can pair it with bluetooth!");
  pinMode(LED2, OUTPUT);   
}
void loop() {
  if (Serial.available()) {       
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {      
    char txt = SerialBT.read();     
    Serial.write(txt);               
    if(txt == 'a'){                  
    
        digitalWrite(LED2, HIGH);  
    }
    else if(txt == 'b'){     
        digitalWrite(LED2, LOW);
    }
  }
  delay(20);
}
```
위의 코드의 경우 LED가 a를 누를경우 켜지고 b를 누를 경우 꺼지는 형식으로 되어있다.

## 1-3. 블루투스 사용을 위한 앱 설치

핸드폰의 구글 플레이에서 serial bluetooth termianl을 설치한다.

![image](https://user-images.githubusercontent.com/100738584/233631889-384fa854-575a-4f67-aaaf-ca57fb509b4f.png)

실행해서 들어가면 아래의 사진대로 들어가지는데 위의 코드를 ESP32에 업로드 한 후 아래의 {}의  connect를 눌러서 연결을 해 준다.

![image](https://user-images.githubusercontent.com/100738584/233632031-42573e43-f8d0-47cf-be47-f2b2af87de0b.png)

이후 a와 b를 각각 입력하면 LED가 순서대로 켜졌다. 꺼졌다를 반복하게 된다.

후기: 컴퓨터가 오래되기도 하고 시스템적으로도 다른 거 할때도 오류가 조금씩 생기더라고요, 그래서 실습보고서 대부분은 학교 강의실 컴퓨터로 진행했는데 이거는 집에서 하다보니까 arduino ide와 esp32가 연결도 안되고 해서 영상이 없습니다. 이는 4월 28일에 학교에서 따로 진행하겠습니다.
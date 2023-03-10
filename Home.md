코드: 아두이노-file-examples-01.baics-blink사용

여러시도 후 성공 그 사이에 있던 문제 해결방법:
1. 연결포트가 기본으로 com1만이 덨었다. 이는 인터넷을 통한 CP210x_Windows_Drivers의 설치를 통해 연결을 인식 시킨후 해결함
2. 위의 기본 코드 사용만으로는 여러줄의 오류 코드와 함께 사용이 안되었다. 이는 가장 윗줄에 int LED_BUILTIN=2;라는 코드를 추가하였을 때 해결함
이 부분이 가장 오래 결렸던 것이 이것의 작성 해야함을 듣지 못하고 시돠였기에 때문이다. 또한 설명으로 올라온 사이트에 이것에 대한 따로 언급이 없었던 것 또한 한몪하였다.


최종결과로 나온 코드:
int LED_BUILTIN=2;
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}
void loop() {
  digitalWrite(LED_BUILTIN, HIGH); 
  delay(1000);                 
!

  digitalWrite(LED_BUILTIN, LOW);   
  delay(1000);                      
}

이대로 사용하면 된다.

후기: 파란불빛의 반짝이는 속도가 자동차 좌우측 깜박이 속도의 절반 정도인것 같다.

[20230310_162315](https://user-images.githubusercontent.com/100738584/224250486-a8275651-6681-46d4-b94a-3c3903db8bba.jpg)
사진만 올리겠다.
지난 3주차에 저항과 LED 한개를 사용하여 점멸을 하는 것을 목표로 하였다면 이번 4주차에는 각각 2개씩을 사용하여 각각의 점멸을 보이도록 하겠다.

# 1, 저항 계산

![KakaoTalk_20230324_163821058](https://user-images.githubusercontent.com/100738584/227455510-ec81d39e-5a88-4440-bf03-1ffdc9020b77.jpg)

위 사진의 2개의 물체는 저항(resist)라고하는데 이는 지난 3주차에서 설명하였으며, 추가적인 설명을 덫붙이자면

위의 갈색저항은 12옴, 파란색 저항은 770옴으로 당연히 숫자가 높은 저항이 더 강한 저항인 것이며, 전류를 보다 덜 흐르게 조절한다.

저항에 대하여 보다 더 많이 설명을 하자면 정항의 몸통(색이 있는 부분)을 보면 몇개의 띠로 선인 둘러져 있는 모습을 볼 수 있는데 이를

"밴드"라고 지칭하며, 이 밴드의 개수에 따라 "N밴드 저항"이라고 한다.

![image](https://user-images.githubusercontent.com/100738584/232179469-9fb7b587-84f2-4dc4-9976-1a23c6c04133.png)

위의 사진의 경우 3밴드 ~ 6밴드 까지의 저항의 옴의 계산에 대하여 나타내었는데 옴이란 그 저항의 저항이며 이것이 높을수록 높은 더 적은 전류를 흘러보내게 된다.

저항을 자세히보면 유난히 밴드의 간격이 넓게 띄어진 밴드가 있는데 이를 오른쪽방향으로 두고 왼쪽에서 부터 순서대로 읽어나가는 것이 그 저항의 옴을 계산하는 방법이며

계산은 위 그림대로 각 위치에 지정된 표의 숫자를 순서대로 작성하여 읽게 된다.

그렇다면 제일 위의 사진에서 나온 두개의 저항의 옴을 계산해보자.

갈색 저항의 경우 순서가 좌에서 우로 갈빨갈금의 색으로 되어있으며, 이는 12*10 10(%)==120 5(%)로 이는 이 저항은 120옴이며 5%의 오차를 가지고 있다는 뜻이다.

파란색 저항의 경우 마찬가지로 보보검검갈로 되어있으며, 이는 770 *1 1%로 정항은 770옴이며 1%의 오차를 가지고 있는 것이다.

# 1. 회로도 구성

![image](https://user-images.githubusercontent.com/100738584/232180577-ba5dedaa-9260-42cf-9d49-8c9f589c8cbe.png)

esp32에서 케이블중 2개는 22와 23번 포트에 연결하여 각각 위의 그림대로 저항에 연결하며 그 저항은 LED의 -극에 연결한뒤 +극은 ESP32의 GND에 연결을 하면 된다.

더불어 저항으 경우 파란색인 770옴을 사용하였다.

# 2. 코드

```
int LED_BUILTIN22=22;
int LED_BUILTIN23=23;
void setup() {
  pinMode(LED_BUILTIN22, OUTPUT);
  pinMode(LED_BUILTIN23, OUTPUT);
}
void loop() {
  digitalWrite(LED_BUILTIN22, LOW);
  digitalWrite(LED_BUILTIN23, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN22, HIGH);
  digitalWrite(LED_BUILTIN23, LOW);   
  delay(3000);
}
```

위의 코드의 경우에는 VOID loop(){} 내의 코드를 보면 알수 있듯이 처음에는 붉은색 LED(22번)가 1초가 켜져있다가 초록색 LED(23번)가 3초간 켜져있는 것이

반복되는 코드이다.

https://user-images.githubusercontent.com/100738584/227470014-c3068a54-af07-4bea-ad16-ac597a50b662.mp4

# 3. 결과와 저항 비교

사실 지난주랑 비교해서는 그저 LED하나를 추가했을 뿐이지 별 다를게 없을만 했기에 저항의 교체로 변화를 주었다.

아무래도 저항 자체가 지난 주차와 비교를 해서 

영상에서 볼 수 있듯이 저항은 파란색2개를 사용하였으며 서로간의 정해진 간격을 두고 점멸을 하는 형태이다.

3주차 때의 영상을 봤다면 알 수 있듯이 이 영상에서는 전과 다른 저항인 파란색 저항을 사용하였다. 

인터넷으로 저항에 대하여 검색한 결과 갈색은 12옴, 파란색은 770옴의 결과가 나오는데, 그렇다면 두개의 차이가 어느정도일지

한번 알아보도록 하겠다.

https://user-images.githubusercontent.com/100738584/227470077-5549c01e-3fd8-4dfa-9d80-8f4df64f919d.mp4

위의 영상의 경우 두개의 LED가 동시에 1초 간격으로 첨멸하도록 코드를 구성하여 작동을 시킨것이다. 

물론 파란색 저항의 사용한 경우와의 비교를 우해 갈색 저항을 사용하였다.

하지만 따로따로 있는 영상을 비교하기는 어려우니 아래의 사진을 보자.

![image](https://user-images.githubusercontent.com/100738584/227483657-41a34f9a-4d7b-4a9b-b80a-24eacedffdb6.png)

위의 사진의 경우에 왼쪽의 LED가 파란색, 오른쪽의 LED가 갈색 저항을 사용한 경우이다.

카메라 렌즈의 특성상 푸른계열의 색을 더 밝게 촬영되는 특징이 있기에 붉은색이 아닌 초록색 LED를 놓고 구별해 

보면 뚜렸하게그 차이가 나타난다.

사진에서 나타나듯 갈색 저항은 파란색 저항 보다 옴이 낮기에 저 많은 전력을 흘려보낼수 있기에 결국에넌 더 밝은 빛을 발산하는 것이다.

# 4.정리

그럼 다시 본론으로 돌아와서 위 영상에 사용된 코드들을 봐보자

2주차때와는 다르게 LED_BUILTIN=23이 추가되었으며  void seup과 void loop에서 모두

23과 관련된 동일한 코드가 한개씩 추가가 되었는데 이는 그저 2개의 포트에서의 전류의 흐름을 조절하기 위함이다.

또한 void loop에서 digitalWrite라는 코드는 LED의 ON/OFF를 담당하는 코드인데

이때 LOW는 OFF, HIGH는 ON을 담당한다.

위 코드에서는 위아래로 LOW와 HIGH를 다르게 설정함으로서 각각의 딜레이인

1000과 3000만큼의 지연후 점멸하도록 설정이 되었다.

만일 위아래에서 LOW와 HIGH를 같게금 또한 지연시간을 1000으로 같게하면,

```
int LED_BUILTIN22=22;
int LED_BUILTIN23=23;
void setup() {
  pinMode(LED_BUILTIN22, OUTPUT);
  pinMode(LED_BUILTIN23, OUTPUT);
}
void loop() {
  digitalWrite(LED_BUILTIN22, HIGH);
  digitalWrite(LED_BUILTIN23, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN22, LOW);
  digitalWrite(LED_BUILTIN23, LOW);   
  delay(1000);
}
```

처럼 되고 LED의 불이 아래의 영상과 같이 점멸하게 되며

https://user-images.githubusercontent.com/100738584/227492475-27722269-45fa-4b16-9c6a-f3d4fe192ae3.mp4

1초 간격으로 두개의 LED가 모두 점멸을 하게 된다.

후기: LED가 2개로 늘어난 만큼 코드에서 신경을 써야할 부분이 있었지만 다 하고 나닌 나름 할만했던것 같다.
진행하기 전에 11주차에서 하던 내용을 그대로 이어서 진행함.

### 1. node-red에 접속한다.

### 2. node-red의 화면에 다음 사진과 같이 구성한다.

![image](https://github.com/attain0912/save/assets/100738584/3226e084-47ef-4d69-a67c-5735fb3d0e9d)

### 3. MQTT IN블럭 설정

![image](https://github.com/attain0912/save/assets/100738584/f124fc2b-6741-465f-b0ac-0575bbe249de)

![image](https://github.com/attain0912/save/assets/100738584/006813d0-1209-4193-b7b8-506a197291a1)

MQTT IN 블럭을 더블클릭하고 들어가면 첫번째 사진이 보이며 "서버" 우측의 버튼을 누르면 두번째 사진의 화면으로 이동한다.

먼저 첫번째 사진에서 토픽을 TEMP(전 11주차 참고, 이 부분은 아두이노 DIE 코드 최하단 주석 2대의 ""안의 내용중 하나이다.) 라고 하고

두번째 화면으로 넘어가서 이름에는 MQTT의 Client name을, 서버에는 Host의 내용에 ": 8884"를 추가한다. 그리고 세큐리티란에서 유저 ID와 비밀번호를 기입한다.(User name과 Password)

### 4. 온*습도 블럭 설정

text와 gauage 부분의 설정을 해줄 것인데 아래의 사진대로 Label에는 temp를(온도계), Group에는 새 그룹을 만들어서 설정해준다.

![image](https://github.com/attain0912/save/assets/100738584/a9ffe24d-4d5f-47d2-823f-682be0ef3473)

그룹의 경우에는 node-red의 우측 상단 "석 삼"자 밑의 역삼각형을 눌러 나오는 Dashboard를 누르고 나오는 Layout에서 "+tab"을 누르고 아래에 생긴 것의 우측에 "+group"을 누르면 생성된다.

![image](https://github.com/attain0912/save/assets/100738584/31e210a4-6398-4504-85ed-943bcd5bb0c3)

위의 temp와 마찬가지로 gauge 블럭에 경우에도 Group을 temp와 돌잏란 그룹으로 설정해주고, Label에는 gauae-humid라고 적었다. 

temp와 gauae블럭 둘다 Label의 경우에는 어떠한 글자를 넣어도 상관없다. 그저 가시성이 좋게 적었을 뿐이다.

### 5. 배포 및 확인

MQTT IN과 temp, gauge의 설정을 다 하였다면 node-red의 우측 상단의 배포하기 버튼을 눌러 배포를 해 준 뒤

![image](https://github.com/attain0912/save/assets/100738584/51c6a3cb-665a-45cf-b715-36d449faa1ed)

위 사진의 Layout 우측의 angua!~~에 겹쳐있는 사각형안의 화살표가 있는 버튼을 눌러주면 아래 사진의 새 창이 뜨게 된다.

![image](https://github.com/attain0912/save/assets/100738584/caafc982-7049-49fe-8a88-660ef6c09b0b)

위 사진에서 처럼 MQTT가 아두이노 IDE에게서 받아서 MASSAGES에 표기하던 내용일 node-red를 통해 정상적으로 나타는 것을 알 수 있다.

## 알게 된 점

내가 손으로 만져지는 그것에서 얻어진 정보가 컴퓨터 내의 화면에 나타낼 수 있을 뿐더러 그것을 그래프의 형식으로도 볼 수 있음이 "이런식으로도 가능하구나"를 알게 되었다.

## 후기
사실 11주차에 아두이노 IDE의 정보를 MQTT로 보내는게 어려웠지 그걸 node-red에 나타내는 것은 꽤 쉬웠기에 생각보다 할만했다.
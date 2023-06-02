1. node-red에 접속한다.



2. node-red의 화면에 다음 사진과 같이 구성한다.

![image](https://github.com/attain0912/save/assets/100738584/3226e084-47ef-4d69-a67c-5735fb3d0e9d)

3. MQTT IN블럭 설정

![image](https://github.com/attain0912/save/assets/100738584/f124fc2b-6741-465f-b0ac-0575bbe249de)

![image](https://github.com/attain0912/save/assets/100738584/006813d0-1209-4193-b7b8-506a197291a1)

MQTT IN 블럭을 더블클릭하고 들어가면 첫번째 사진이 보이며 "서버" 우측의 버튼을 누르면 두번째 사진의 화며으로 이동한다.

먼저 첫번째 사진에서 토픽을 TEMP(전 11주차 참고, 이 부분은 아두이노 DIE 코드 최하단 주석 2대의 ""안의 내용중 하나이다.) 라고 하고

두번째 화면으로 넘어가서 이름에는 MQTT의 Client name을, 서버에는 Host의 내용에 ": 8884"를 추가한다. 그리고 세큐리티란에서 유저 ID와 비밀번호를 기입한다.(User name과 Password)

4.

![image](https://github.com/attain0912/save/assets/100738584/caafc982-7049-49fe-8a88-660ef6c09b0b)

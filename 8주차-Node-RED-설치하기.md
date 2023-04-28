(4월 28일 완성예정)

# 1. Node RED 설치하기

단순히 설치하는 과정이기에 그저 길게 나열하도록 하겠다.

https://nodejs.org/en/download의 주소에 드러가면 아래의 사이트로 이동이 되는데(바뀔 수 있음)

![image](https://user-images.githubusercontent.com/100738584/233620958-4d076272-598d-48c7-9f15-f22c0a8aa16f.png)

자신의 os와 비트에 알맞은 것으로 다운로드한다.

다운로드한 파일을 열러 설치를 마무리 해준다.

![image](https://user-images.githubusercontent.com/100738584/233622089-b77eac06-4762-43b7-9c82-36011e78cfb8.png)
(설치중)

다운로드 후 윈도우 검색에서 "cmd"를 검색해 준 뒤 마우스 우클릭을 해 "관리자 권한으로 실행"을 한다.

열린 cmd 화면에 "npm install -g --unsafe-perm node-red"를 ""를 제외하고 붙여넣기를 한뒤 엔터를 누른다.

![image](https://user-images.githubusercontent.com/100738584/233622974-6a7bb3b5-968a-4342-863a-d591acd833cd.png)
(cmd 입력과 결과)


그 뒤 여러 오류로부터 보호하기 위해 "windows-build-tools"

![image](https://user-images.githubusercontent.com/100738584/233623060-8dbd347a-8b8b-45df-a9c1-2ed38ceb6075.png)
(cmd 입력과 결과)


그후 보안을 위해 웹에디터의 관리자 비밀번호 생성을 위한 "npm install -g node-red-admin"을 입력한다.

![image](https://user-images.githubusercontent.com/100738584/233623206-fc8cbf3e-2d92-4a3c-9e27-e90a8e190075.png)


위 의 상황까지 다 왔으면 이제 키보드의 ctrl+c를 누른후 "node-red-admin hash-pw"를 작성후 원하는 패스워드를 입력한뒤 엔터를 누른다.

![image](https://user-images.githubusercontent.com/100738584/235054436-e4673640-497b-4108-8955-6cdda38f39cc.png)

그러면 pasword아래에 뭔 글자들이 막 적혀있는데 저걸 복사해 준 뒤 c:: 사용자/의파일에서 .node-red가 들어있는 파일을 찾은뒤 들어가서

settings라는 파일을 찾은뒤 연결프로그램으로 메모장을 선택후 들어간다.

그 뒤 ctrl+f를 한뒤 password라고 적은뒤

![image](https://user-images.githubusercontent.com/100738584/235054831-60dda113-69f7-43cf-a4ce-a2240362d132.png)

사진에 나온곳에 가서 위의 커서로 가르켜진부분에 붙여넣기를 한다. ""안에는 무조건 복사한값 이외는 있으면 안된다.

그리고 그 위의 user name은 기억해두자

다시 cmd로 가서 "node-red"라고 적은뒤 그 밑부분에서 

![image](https://user-images.githubusercontent.com/100738584/235055106-aee116ac-fd04-495b-9b8a-76d6f2352384.png)

http://  의 주소를 복사한 후 크롬 혹은 엣지에 붙여넣기를 한 후 이동하면

![image](https://user-images.githubusercontent.com/100738584/235055236-df3ca42a-474b-4762-9462-04c7bcd9422c.png)

위의 사진대로 이동하는데 방금 입력한 해시값을 얻기위해 적은 password와 username을 써서 로그인 한다.

![image](https://user-images.githubusercontent.com/100738584/235055326-aa663779-5936-4625-a532-4f04120d0235.png)

그러면 이 페이지로 넘어가게 된다.




# 2. node-red 기초("Hello World!" 출력)

## 2-1. "플로우 1"에 좌측의 common의 "inject"와 "debug"를 갖다 놓는다.

![image](https://user-images.githubusercontent.com/100738584/235055741-3d939458-0121-49ed-9b5a-172c9f1ed685.png)

## 2-2. 플로우 창에 놓아진 inject을 더블 클릭해 "timestamp"을 "string"으로 바꾸고 "Hello World!"라고 입력한다.

![image](https://user-images.githubusercontent.com/100738584/235055896-22850cb9-8724-47b5-95a6-b33fb19f819b.png)

## 2-3. inject의 우측 중앙의 네모를 debug의 좌측과 연결한다.

![image](https://user-images.githubusercontent.com/100738584/235056076-7ad35ca3-7916-4f83-8b01-463d22999945.png)

그 뒤 inject 좌측의 튀어나온것을 눌러 배포를 해준다.

이제 디버그 창에 문자가 뜨는 걸 확인한다.

# 3. dashboard 설치하기

## 3-1. 우측 상단의 석 삼자 무늬를 누른후 "팔렛트 관리"를 누른다.

![image](https://user-images.githubusercontent.com/100738584/235056625-c2d74182-5aee-48d2-a6ea-3b29f4ba51fd.png)

## 3-2. dashboard를 검색 후 "node-red-dashboard"를 설치한다.

![image](https://user-images.githubusercontent.com/100738584/235056838-812c8109-bbd9-45d0-9bcf-a21e4bafaaac.png)

이제 좌측 항목에 dashboard가 추가 되었다.

![image](https://user-images.githubusercontent.com/100738584/235057123-e86f6e15-dfe0-4673-b19b-ca6367508808.png)

후기: 집에서 안됬지만 학교에서 시도하니 성공하였다에 큰 의의를 둔다. 교수님 이렇게까지 이걸 하는데 큰 의미가 있으면 좋겠습니다.

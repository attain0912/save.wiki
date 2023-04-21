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

![image](https://user-images.githubusercontent.com/100738584/233624227-417e9ffc-391e-457e-bf26-750e5863945f.png)

위의 사진의 경우 패스워드를 적었는데 아래의 글자와 겹친 모습을 볼 수 있다.

여기서부터 이상한데 영상에 나온데로 정상적으로라면 .node-red라는 사용자가 생성되어 있어야 하는데 이상하게 나의 경우에는 없다.

이 이상하면 컴퓨터에 어떤 문제가 생기거나 꼬일수 있다 판단되기에 더이상 진행은 어려울 것 같고 돌아오는 4월 28일날 늘 앉는 강의실 자리의 컴퓨터에서 다시 시도해 보겠다.

후기: 이거 안했던 상태로 되돌리는 방법은 없나요? + 4월 28일에 강의실에 갔을 때 업데이트 하겠습니다.
## Git 시작
1. local 저장소 복사  
`git clone ____서버 주소___`

2. 파일 업로드   
`git add *`  
`git commit -m '__메시지___'`   ex- Add createPattern function By Jisoo  
`git push` ---> 서버(github) 확인  

3. 파일 다운로드  
`git pull` ---> 파일 다운로드 받았는지(local repository) 확인  

4. 같은 파일에 작업해서 제가 생김(conflict)
* 한 명이 먼저 push(add -> commit -> push)
* 다른 한 명이 수정 후 (add -> commit -> push(error) -> pull(conflict) -> 수정 -> add -> commit -> push)

## 공통 참고 사항
#### 1. Layout 도면 만들기 및 요소에 이름 붙이기
![Layout Example](https://user-images.githubusercontent.com/31773146/69438003-b3697380-0d87-11ea-9fb2-7a7d7c2be90a.PNG)


#### 2. 함수 이름 지정
* 소문자 시작/대문자로 단어 구분
* 주석 달기 (인자, 리턴값 설명)
* 함수 이름은 2형식/3형식의 동사 원형
* 함수 1개에는 이름에 충실한 기능만!!
![Function Example](https://user-images.githubusercontent.com/31773146/69438586-a436f580-0d88-11ea-9681-826ec79973bc.PNG)


#### 3. 파일 커지면 여러 파일로 나누기
index.html , index.css, index.js  
music_select.html, music_select.css, music_select.js


#### 4. 변수 이름 
* 소문자 시작/대문자로 구분  
`musicSelected = Null`   
`perfectCount = -1`
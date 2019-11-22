## Git 시작
1. local 저장소 복사  
`git clone ____서버 주소___(파일 확인)`

2. 파일 업로드 
`git add *`  
`git commit -m '__메시지___'   ex- Add createPattern function By Jisoo`  
`git push` ---> 서버(github) 확인  

3. 파일 다운로드
`git pull` ---> 파일 다운로드 받았는지(local repository) 확인  

4. 같은 파일에 작업해서 제가 생김(conflict)
* 한 명이 먼저 push(add -> commit -> push)
* 다른 한 명이 수정 후 (add -> commit -> push(error) -> pull(conflict) -> 수정 -> add -> commit -> push)

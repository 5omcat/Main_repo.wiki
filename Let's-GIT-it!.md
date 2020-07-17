<html>
<body>


# Distribute Version Control 'GIT'

## ref. site is :  
> https://www.youtube.com/watch?v=JZJQ4_8XoPM&t=7s  
> https://readystory.tistory.com/146?category=786243




## Git 기본 명령어(Command)

+ 저장소 생성 :
```
git init
```  
> 아무곳에나 init을 해줘선 안된다. submodule로 인식되기 때문.  
> clone으로 최상위 폴더가 자동 init되어 있다면 이 명령어는 잘안쓰게된다.  



+ 저장소에 파일 추가 :
```  
git add <filename>
```  


+ 저장소에 변경 내용 반영 :
```  
git commit
```  


+ 저장소 상태 확인 :  
```  
>git status

```  

+ 연결된(remote) 깃허브로 파일 보냄
```  
>git push [remote 이름] [브랜치 이름]  
```

+ 깃허브 repo로부터 바뀐 내용만 로컬로 받기
```  
>git fetch [remote 이름] [브랜치 이름]  
```
> fetch는 로컬의 파일들이 바로 바뀌지 않는다. fetch_head라는 익명의 브랜치가 정보를 갖고 들어오기 때문에 checkout해서 열람만 할수도있고,  
fetch_head브랜치를 merge시킬수도 있다.  
  
+ 깃허브 repo를 로컬로 받아서 덮어쓰기
```  
>git pull [remote 이름] [브랜치 이름]  
```
> fetch와 다르게 곧바로 repo의 최신 파일들로 모두 덮어씌워진다.  

+ commit한 기록들을 조회
```  
>git log
```  


+ 브랜치 조회
```
>git branch  
```  
> *가 붙은 브랜치가 현재 선택되어있는 브랜치.


+ 브랜치 생성
```  
>branch [브랜치 이름]
ex)branch pikachu1  
```  
> pikachu1이라는 브랜치가 만들어짐. git branch로 조회가능.


+ 브랜치 시점 변경
```  
>git checkout [브랜치 이름]  
ex)git branch pikachu1  
```  
> pikachu1 브랜치로 현재 선택된 브랜치가 바뀜. Switched to branch 'pikachu1'이라고 나온다.  
> git branch를 통해 *가 pikachu1 에 붙어있는것을 확인할 수 있다.

+ 브랜치 합치기
```  
>git merge [브랜치 이름]  
ex)git merge pikachu1  
```  
> pikachu1브랜치의 모든 commit들이 'master 브랜치'에 합쳐진다.

+ 브랜치 삭제
```  
>git branch -d [브랜치 이름]  
ex)git branch -d pikachu1  
```  
> 브랜치 삭제전, 다른 브랜치로 checkout하고 삭제할것. 필요없어진 브랜치는 이처럼 delete할 수 있다.  
> 만약, 깃허브에 이 브랜치를 생성했다면 따로 삭제해주어야 한다.  


+ 깃허브 브랜치 삭제  
```  
>git push origin :[브랜치이름]  
ex)git push origin :pikachu1  
```  
> 깃허브의 pikachu1 브랜치가 삭제된다.   


+ 깃허브에 브랜치 만들기  
step1)

```  
git checkout -b [브랜치명] 또는 git branch [브랜치명]  
ex1)git checkout -b bn01  
ex2)git branch bn01  
```  
> checkout방식으로 만들면 생성과 동시에 시점이동이 된다.  
> 깃에서 로컬 브랜치를 새로 만들어준다(이후에 깃허브에서 만들 브랜치명이 로컬 브랜치 이름을 따른다)  
  

step2)

``` 
git push [remote명] [브랜치명]  
ex)git push origin bn01  
```  
> 현재 위치 origin의 remote 깃허브 주소에 bn01 브랜치가 추가된다.  
  

step3)

```
git branch --set-upstream-to [remote명]/[브랜치명]  
ex)git branch --set-upstream-to origin/bn01  
```  
> 깃허브의 bn01브랜치에 로컬bn01를 연결한다(이제 bn01브랜치로 push하면 깃허브의 bn01브랜치로 업데이트된다).  


+ log를 더 편리하게 확인하는 방법  
```  
>gitk  
```  
> UI가 있는 프로그램으로 log(commit 정보 등)를 확인할수있다. commit된 내용들까지 확인가능.


+ 해당 디렉토리를 업로드할 깃허브 주소 연결  
```  
> git remote add [만들 remote 이름] [URL]  
ex) git remote add upstream https://github.com/Test-Hoenir01/pjtlearn.git  
```  
> clone해온 디렉토리에서는 기본적으로 remote주소가 clone한 깃허브 주소로 연결되어있다. 추가도 가능(깃허브에서 따로 관리를 원한다면).  

+ 해당 디렉토리의 원격 연결정보 확인  
```  
> ex1)git remote  
> ex2)git remote -v  
```  
> git remote -v는 연결주소까지 디테일하게 나온다.  
> 아무것도 안나오면 remote정보가 없는 디렉토리다.  

+ 깃 파일 삭제(추천 방법)
```  
> git rm [파일명]  
ex)git rm plist.txt  
```  
> 실제 파일과 함께 Git관리에서 해당 파일을 삭제. 삭제된 파일은 staging영역으로 자동 add(삭제정보가 추가됨)된 상태(초록색으로 표시됨)가 됨.  
> commit을 추가적으로 진행해줘야 Git에서 완전히 삭제됩니다.  

+ 깃 파일 삭제2
```  
rm [파일명]  
ex)rm hlist.txt  
```  
> 이 커맨드는 git의 커맨드가 아닌 기본 command창의 커맨드.  
> 삭제정보가 저장되려면 추가적으로 삭제된 파일을 add 및 commit 해줘야됩니다.  


***
## 그외 기본 커맨드

+ 메모장으로 파일 만들기 /수정하기 
```  
notepad [파일명]  
ex)notepad test.txt  
```  
> 메모장이 켜지며 파일을 만들겟냐는 알림창이 나오거나, 현재 디렉토리에 있는 test.txt파일을 열어줍니다.  
> 수정한 뒤에 저장하고 닫으면 다시 Git으로 돌아옵니다.  
> *주의할점 : 이처럼 깃으로 메모장을 켜면 켜져있는동안에는 Git command가 딜레이됩니다.  
> 메모장을 닫으면 다시 Git으로 돌아오기 때문에 밀려있던 Git command들이 차례대로 처리됩니다.


+ 디렉토리에 들어있는 파일들 조회
```  
dir  
ls  
```  
> dir은 directory를 의미 / ls는 list를 의미  


+ 숨김처리된 파일까지 모두 조회
```
ls -a
```


+ 디렉토리를 만들기
```  
mkdir [디렉토리 이름]
>ex) mkdir myfolder
```  
> 해당 위치에서 myfolder라는 디렉토리를 만듬.  


+ 디렉토리로 이동
```  
+ cd [디렉토리 이름]
ex1)cd myfolder  
```  
> myfolder 디렉토리로 이동.


+ 상위 위치로 이동

``` 
cd ..  
ex)cd ..  
```  
> 현 위치의 디렉토리에서 한 단계 상위 디렉토리로 이동 


자동완성  
```  
+ Tap  
```  
> Tap키를 누르면 키워드(폴더 이름 등) 자동완성.  


***

## 무작정 따라해보기
> 준비된 셋팅 : 먼저 깃허브 프로젝트 원본 페이지에 master브랜치와 developer브랜치를 셋팅해준다.  

> 사용할 구조 : push(merge)권한은 관리자 1인만 갖고 나머지 팀원은 fork 및 pull request를 이용한다.  


각 팀원은 깃허브의 팀 페이지에 접속해 프로젝트를 fork한다. fork하면 팀 그룹의 TeamA/PjtPos01이라는 repo루트처럼 개인용으로 복사된 repo를 갖게된다.  
ex)Hoenir/PjtPos01이라는 repo가 생긴다. 이 개인 repo에 들어가서 code탭의 초록색 버튼 code를 눌러 url를 clone한다.  
깃허브 개인 repo는 각자 본인에게 push권한이 있다. fork한 repo에는 디폴트인 master브랜치와 미리 만들어놓은 developer브랜치가 있다.  
이제 로컬로 셋팅을 준비한다.  


```
git config --global user.name "Hoenir_Kim"  
git config --global user.email "hoenir92@naver.com"
//깃허브 계정을 연결. 


mkdir myFolder  
//프로젝트 디렉토리를 담을 MyFolder라는 폴더를 만들어주고  
cd myFolder  
//방금 만든 myFolder 디렉토리로 이동.  
git clone https://github.com/Hoenir-Kim/pjtlearn.git  
//포크해서 가져온 개인 repo의 clone url을 위처럼 코드에 넣는다.   
//그럼 이제 myFolder에 repo 사본이 통째로 들어가 있다. (여기 clone에선 pjtlearn 폴더가 생김).  
cd pjtlearn
//클론해온 프로젝트 디렉토리로 이동한다.
git status
//하위 파일들도 들어와 있는 것을 확인할수있다.  
git checkout developer
//대개 developer브랜치로 개발한다.  이후 검증이 끝나면 master브랜치로 merge.  
//깃허브에 따로 분산 관리할 저장소를 하나 파준다. AwayFarm으로 만들었음.  
git remote add upstream https://github.com/Hoenir-Kim/AwayFarm.git  
//upsteam이라는 이름으로 AwayFarm 저장소와 연결된 remote를 만든다.  
git push upstream developer  
//AwayFarm에 developer브랜치를 추가해줌.  
git branch --set-upstream-to upstream/developer  
//developer 브랜치와 upstream을 연결시켜줌.  
//원격저장를 여러개 두어서 관리할 수도 있다.  

```

## Merge, 충돌 해결이 필요하다.  
동시작업은 반드시 '동시성오류'를 수반한다. 병합의 이슈가 생긴다는 말로도 쓰인다. 잘 merge하는 방법, 처리 중요.

ex)
> 완전히 같은 A파일을 가지고 있는 B,C브랜치가 있다. 
> B branch로 파일 A를 수정한다. add commit까지.  
> C branch로도 A를 다르게 수정한다. add commit까지.  
> 그리고 C에 B branch를 merge한다. >> 동시성 오류 발생
conflicts(충돌) 내용과 함께 빨간색으로 both modified: 파일명이 뜬다.  

그럼 다시 해당 파일을 열어보면 < < HEAD > > >하는 형식으로 수정이 필요한
부분을 표시된 것을 볼수있다. 수정을 완료한뒤 git add 와 commit을 해준다.
> fatal: cannot do a partial commit during a merge.이라는 메시지가 뜨면서 commit이 안된다면,  
-m 메시지 없이 ```git commit```만으로 진행될수있다. 버그인거같기도함.
동시성오류 제거하고 병합작업 끝!  


ex2) 원격 주소에 바뀐 내용이 업데이트 된 상태에서 push를 하려니 reject 오류가 나오는 경우.  
일단 ```git fetch [remote명] [브랜치명]```으로 fetch정보를 받아온다.  
그러면 FETCH_HEAD라는 깃허브에서 내려온 정보를 가진 익명 브랜치가 주어진다.  
```git checkout FETCH_HEAD```로 들어가서 ```git log```나 ```gitk``` 커맨드로 바뀐내용을 확인한다.  
다시 연결된 브랜치로 checkout하고나서 ```git merge FETCH_HEAD```해준다. 완료되면 현재 브랜치에 수동 병합처리를 유도하는 표시가 들어간다.  
status로 변경된 부분을 확인하고 add & commit해준다. 그리고 해당 파일들을 열어 수정해준다. 그리고 최종 수정한 내용을 add & commit해준다.   

===========================================

## Pull request

다른 사람의? 저장소를 수정하기 위해서는 원칙적으로
contribute로 등록되어있어야하지만 모든 사람들을 등록하기는 어렵다.

그 대안으로 나온것이 fork를 사용하는 방법.
다른 repo에서 'fork'하면 내 깃허브 개인 저장소에 해당 repo 사본을 통째로 가져오게됨
제안을 하고 싶으나 권한이 없는 경우를 타파하기 위해 사용되는 것.

fork한 것을 clone해서 로컬 repo를 생성한뒤, 작업을 하고 push해서 
다시 깃허브의 개인 repo에 적용함. 
그리고 그 내용을 원본 소유주에게 제안해보는 것이 'pull request'.

제안을 받은 원본 소유주는 pull request를 받으면 검토를 하고 merge를 통해 승인하거나 close(reject) 처리를 하게된다.


## 개념 잡기!  

### Tracked / Untracked 
Working directory(깃이 관리하고 있는 디렉토리.git init 햇던 작업 디렉토리를 의미)  

working directory에 있는 파일들은 두 분류로 나뉜다.
#### Tracked / Untracked  
'Tracked 파일'은 기존에 Git이 인지한 파일.  
Git add로 Stage area로 보내져 Git이 인지하고 있는 파일이거나  
기존에 Commit된 파일들을 의미.

'Untracked 파일'은 워킹 디렉토리에 새롭게 만들어진 파일로  
add되지도, 기존에 commit되지도 않은 파일.  
즉, Git이 인지하지 못하고 있는(관리하지 않는)  파일.  

clone해서 가져온 모든 파일의 상태는 Tracked이고 unmodified.


### 아무말이나 그냥 틀어  

+ 일단 파일명을 한글로 하면 안됨. 파일을 저장할때 utf-8로 인코딩처리해도 파일 인식할 때 파일명 자체에서 외계어를 만나게된다.  

+ branch는 global이다.

+ add 및 commit은 파일의 위치나 상위 디렉토리에서 가능하다.  

+ ```git init```은 git으로부터 관리받도록 만든다. 주의할 것은 clone되어온 디렉토리(최상위 디렉토리에 자동으로 git init되어 있음 >> .git파일이 존재)에서 하위 폴더에 추가로 init하면 submodule로 인식된다는 것. repo를 분할해서 관리하는 복잡한 구조로 관리할 것이 아닌 이상 하위디렉토리에 init을 추가하지 말자.  

+ 수시로 ```git status```를 확인해보자. 빨간색으로 파일명이 표시되는 것은 staging 영역에 올라가지않은 untracted 파일. add해주면 초록색으로 표시된다. commit되면 status에 나타나지 않는다.  

+ --global은 설정을 하나의 프로젝트뿐만 아니라 전체에 적용되도록 한다.  

+  Git에서 폴더를 만들어서 뭔가를 넣고싶다면 ```mkdir [폴더명]``` 커맨드로 폴더를 만들수있다. 빈폴더는 add할수없다. 만든 폴더 안에 파일을 넣어주면 폴더도 통쨰로 add 가능하다. 방법 같음. ```git add [폴더명]``` 이렇게. 폴더를 add나 commit을 하면 해당 폴더의 파일요소들이 하나 하나 add나 commit된다.   

+ 프로젝트 디렉토리(하위 디렉토리 포함)에서만 git 명령어가 작동한다(git init이 적용되어있기떄문).  

+ 최초에 clone해서 repo 사본을 가져왔다면, 기본 remote(원격 저장소)가 origin이라는 이름으로 clone url로 설정되있다.  

+ 흔히 보이는 origin/master는 저장소명/브랜치명을 뜻한다. 

+ 아무반응 없으면 잘 추가된 것. 에러가 없다는 것. 기분나빠하지말자  

+ git commit만 치고 메시지를 안쓰고 엔터쳣다면, VIN이라는 편집기가 뜸.
윗 공간에 메시지를 작성하고 ex) Add test.txt ESC를 눌러 커맨드에서 빠져나옴. 하단에 커서가 생기면 :wq 를 써주고 엔터치면 다시 git command창으로 빠져나온다. 

+ readme.md를 열어서 수정한 뒤 저장할때 주의사항. 다른이름으로 저장해서 인코딩을 ANSI에서 UTF-8로 바꿔줘야 한글입출력에 문제가 없을 것.

+ git log를 찍어보면 commit된 기록들이 나옴. master뿐만 아니라 병합된 branch에서의 commit기록도 함께 나옴.  

+ gitk 커맨드를 입력하면 UI가 있는 프로그램으로 확인가능하다. 좌상단 브랜치를 눌러보면 우측 시간기록과 하단에 내용을 확인할수있다.  


### .gitignore파일 만들기
```
notepad .gitignore
```
파일 내용은 https://github.com/github/gitignore/blob/master/Java.gitignore 에 접속해 복붙해 넣고 저장한다.  
+추가적으로 파일확장자를 써줘도 된다. 여기에 쓰여진 형식파일은 push되지 않으니 공유를 염두해 주의해야한다.  

### .gitignore가 add되지 않을때  
warning: LF will be replaced by CRLF in .gitignore.  
The file will have its original line endings in your working directory  
> 줄바꿈 문자열 인식에 대한 에러다.
//이같은 메시지가 뜨면 아래와 같이 처리해주면 된다.  
``` 
git config --global core.autocrlf true  
```

### 기본 메시지 정복  
```  
Everything up-to-date  
//추가로 업데이트할 것이 없다는 의미  
 
nothing to commit, working tree clean  
commit할 것이 없다는 의미.  

```
</body>
</html>
***

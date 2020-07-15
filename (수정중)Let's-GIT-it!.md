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
대개 developer브랜치로 개발한다.  이후 검증이 끝나면 master브랜치로 merge.  
git remote add upstream https://github.com/Hoenir-Kim/AwayFarm.git  
upsteam이라는 이름으로 다른 저장소


```

git status
>>해당 디렉토리에 변경사항 등을 알 수 있음
빨간색으로 새로 생성한 파일이 뜬다
>>빨간색으로 뜬것은 변경된 것이 아직 추가가 안됐다는 것을 나타냄.

git add test.txt
>>test.txt파일을 저장소에 추가

아무반응 없으면 잘 추가된 것.
에러가 없다는 것.

git status
>>add 한 뒤 다시 status 명령을 해보면,
초록색으로 파일이 뜬다. 추가가 된것을 의미

git commit
>>확정할때 사용하는 명령어
메시지 없이 commit 햇을때는 VIN이라는 편집기가 뜸
메시지를 작성하고 
ex) Add test.txt
ESC를 눌러 커맨드에서 빠져나옴
하단에 커서가 생기면 :wq 를 써주고 엔터
>>write & quit을 의미

>>하지만 이건 번거로워서 보통 git commit -m "messege" 이런식으로 씀

commit이 다 됐으면 다시 git status 햇을떄
nothing to commit. working tree clean이라고 나옴

파일을 수정한 후에 git status 쳐보면
빨간줄로 modified: 파일명이 나옴
그럼 다시 git add를 해주면 status에
초록색으로 modified:파일명이 나오고
마찬가지로 수정이 끝났다면 commit해준다
ex) git commit -m "Update test.txt"

git log
>>commit한 기록들을 볼수있음
지금까지 두번의 commit이 메시지, 날짜 정보와 함께 나옴

해당 commit 지점으로 rollback도 가능하다 >> 나중에 공부






#branch
별 다른 설정 없이 할 경우, 기본적으로 master branch에서
작업이 진행됨.
>>branch(가지)라는 뜻
가장 기본이되는 메인 줄기에서 commit commit 등 작업하고 있엇음
혼자 작업할때는 상관없지만, 동시 작업자 등이 있을땐 불편함이 있음

가지치기 형식으로 master branch를 중심으로 가지(branch)들이 펼쳐짐
각 브랜치에 소속된 여러개의 commit들이 생기게 되고
브랜치가 괜찮은 것은 관리자가 master branch에 merge 결정을 하게됨

git branch
>>master브랜치 옆에 *이 떠있는 것은 현재 선택된 브랜치를 의미

git branch test1
>>test1이라는 브랜치를 만듬

다시 git branch를 쳐보면
test1이 추가된 것을 확인 가능

git checkout test1
>>Switched to branch 'test1'이라고 나오면서 test1브랜치로 현재 선택된
브랜치가 바뀜.
git branch를 통해 *가 test1에 붙어있는것을 확인할 수 있다.

다시 파일을 수정하고 add한뒤 commit을 해본다
>>test1브랜치의 해당 파일은 수정됐지만
다시 master브랜치로 checkout한뒤 파일을 확인해보면 수정되지 않은것이
확인된다.
test1으로 따로 떨어져나와서 작업한 것이기 때문.

master브랜치에 합치기 위해서는
git merge test1 이라는 커맨드로
test1브랜치를 master브랜치로 합친다.
합쳐진 것을 확인한 뒤 필요없어진 test1 브랜치는
git branch -d test1 커맨드로 test1브랜치를 delete할 수 있다.


===========================
동시작업은 반드시 동시성오류를 수반한다.
병합의 이슈가 생긴다. 잘 merge하는 방법. 처리 중요.


#Merge, 충돌 해결




 -m "Edit test.txt in Test Branch"

branch를 새로 만들어 파일 A를 수정한다. add commit까지.
master branch로 다시 넘어와 A를 수정한다. add commit까지.
그리고 새로만든 branch를 merge한다. >> 동시성 오류 발생
conflicts(충돌) 내용과 함께 빨간색으로 both modified: 파일명 이라고 뜸

그럼 다시 해당 파일을 열어보면 <<HEAD >>>하는 형식으로 수정이 필요한
부분을 표시해 주고 수정을 완료한뒤
다시 git add 와 commit을 해준다.
>>병합작업 완료

git log를 찍어보면 commit된 기록들이 나옴. master뿐만 아니라
병합된 branch에서의 commit기록도 함께 나옴

gitk 커맨드를 입력하면 UI가 있는 프로그램으로 확인가능하다.

좌상단 브랜치를 눌러보면 우측 시간기록과 하단에 내용을 확인할수있다


===========================================
깃허브

네트워크를 통해 공유하는 모델의 필요성
Distribute Version Control


개인 repo를 만들어준다.

readme.md는 소통으로 사용된다

add gitignore
소스관리에 필요없는 것들을 무시하는것
실행파일 같은 것 등등?

초록색 버튼 'clone or download'를 누르면
주소를 복사할수있다. 이것을 복사하면 깃허브 'repo를' 똑같이
로컬에 만들어내서 그곳에서 작업할 수 있다.

명령창에서 cd .. 커맨드로 상위위치로 이동가능
그리고 cd Documents 커맨드로 Documents로 이동

git clone 뒤에 복사한 주소를 붙여넣고 엔터

cd GitTest
>>복사된 repo로 들어가서.
dir 커맨드를 치면 내용물을 볼수있다.

notepad README.md
>>메모장으로 해당 파일을 열람

해당 파일을 수정해보자.

그리고 notepad hello.md 커맨드를 치면 메모장이 만들어진다
내용을 만들어서 저장해보자.

git status를 확인해보면
수정된 것과
만들어진 것 총 두개가 뜰것.
git add * 커맨드로 두개를 한꺼번에 add할수있다
그리고 commit해준다

로컬에서만 commit 된 상태
깃허브에 적용시키려면 git push 커맨드를 쳐준다

아이디 인증창이 나올수있음.
>>인증해주면 push됨

깃허브 repo에 가서 새로고침하면 push된 것이 repo에 적용되어 있다.


==============================================
#Pull request

clone
>>remote repo의 내용을 로컬로 복제
push
>>로컬저장소의 파일을 remote repo로 보냄
pull(당기다)
>>remote repo에 있는 내용을 가져옴
fetch
>>remote repo에서 변경된 내용만 가져옴


다른 사람의? 저장소를 수정하기 위해서는 원칙적으로
contribute로 등록되어있어야하지만 모든 사람들을 등록하기는 어렵다.

fork를 사용.
다른 repo에서 'fork'하면 내 깃허브 개인 저장소에 가져오게됨
제안을 하고 싶으나 권한이 없는 경우를 타파하기 위해 사용되는 것

fork한 것을 clone해서 로컬 repo를 생성한뒤 작업을 하고 push해서 
깃허브 개인 repo에 적용함.

내용을 제안하는 것이 pull request다.

제안을 받은 repo계정주는 merge를 통해 승인을 하게됨.
reject도 가능


fork하면 깃허브 개인 공간에 사본repo가 만들어진다

경로설정 

dir

clone

cd

dir

readme.md를 열어서 수정한 뒤 저장할때 주의사항
다른이름으로 저장해서 인코딩을 ANSI에서 UTF-8로 바꿔줘야
한글입출력에 문제가 없을 것이다.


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

통상적인 프로세스 구조는 깃허브 Main repo에 master,develop branch를 두고,  
관리자 외에는 push권한을 모두 제한해둔다. >> fork와 pull request 이용  
fork해서 가져간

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

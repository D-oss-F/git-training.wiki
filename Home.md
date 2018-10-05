### 1)Git/Github PR로 이름쓰기 실습

-실습과정설명 글 및 후기(소감)
처음 HOME경로에서 새로운 폴더를 만들어 touch로 README 파일을 만든다.
```
# mkdir git-training
# touch README
```
pull Request를 하기 위해 clone을 하고 add, commit, push를 한다.
```
# git clone https://github.com/yes527/git-training-2.git
# cd git-training-2
# notepad README
# git add README
# git commit -sm "test pull request"
# git status
# git checkout -b develop
# git add README 
# git commit -sm "test full request"
# git push origin develop
```
그 다음 본인 계정의 repositories에 들어가서 해당 branch에서 new pull request를 눌러준다.
다음 이름을 merge하는 과정에서 충동 발생 -> rebase를 통해 새로운 내용을 갱신시켜준다.
```
# git remote add upstream https://github.com/D-oss-F/git-training.git
# git fetch upstream master
# git rebase upstream/master
```
rebase 해주고
```
# git add README
# git commit -sm "test pull request2"
# git push origin develop2
```
다시 pull request해주고 merge

## 후기
새로운 툴을 다뤄볼 수 있어서 좋았고 오픈소스에 대해 새롭게 알게 된것에 대해 흥미로웠습니다.
오픈소스를 사용하여 다른 개발자분들이 어떻게 협업해나가는지에 대한 과정을 알기 쉽게 설명해주셔서 
짧은 시간이었지만 어느정도 오픈소스에 대한 지식이 생긴 것 같습니다.

-troubleshooting 사례 설명 (문제해결사례)
1.
branch에서 충돌이 생겼다고 해서 새로 branch 생성하고 rebase->pull request->merge
```
# git checkout -b develop2
# git remote add upstream https://github.com/D-oss-F/git-training.git
# git fetch upstream master
# git rebase upstream/master
# git add README
# git commit -sm "test pull request2"
# git push origin develop2
```
2.
fetch과정에서 문제가 생긴 것 같은데 해결하지 못함.

### 2)uftrace 프로젝트 소개
=uftrace란?
uftrace 도구는 C/C++로 작성된 프로그램의 실행을 추적 및 분석하는 것입니다. 
Linux 커널(특히 기능 그래프 추적기)의 ftrace 프레임워크에 의해 
크게 영감을 받았고 사용자 스페이스 프로그램을 지원합니다. 
다양한 명령과 필터를 지원하여 프로그램 실행 및 성능 분석을 지원합니다

=virtualbox + ubuntu server 세팅법
공개sw에 있는 파일을 설치합니다
처음에 4096을 적고, next를 계속 누르다가 20으로 수정하고
자신의 이름과 비밀번호를 설정합니다.
화면이 나오면
$ sudo apt-get install build-essential git libelf-dev
$ sudo apt-get update && sudo apt-get-y upgrade
$ mkdir git && cd git
$ git clone https://github.com/namhyung/uftrace.git
를 적습니다

=uftrace 설치방법
$ sudo apt-get install build-essential git libelf-dev
$ sudo apt-get update && sudo apt-get-y upgrade
$ mkdir git && cd git
$ git clone https://github.com/namhyung/uftrace.git

=uftrace 사용법
uftrace는 코드를 개발한다기보다 분석을 하는데 잘 쓰여지는 것 같다.
그래서 nmap이라던지 chrome의 코드를 데이터로 저장해서 report라던지 graph 등의 명령어로 분석한다.

### 3)uftrace osseu17 실습 설명 (몇개case)
1. nmap
수많은 포트와 서비스를 효과적으로 확인하고 관리하기 위해서 필요하다.

-uftrace info
info는 프로그램버전을 비롯한 cmdline, 커널버전 등을 보여준다.
따라서, 포트의 시스템정보를 열람할 수 있다.

-replay
replay는 깊이와 함수를 설정할 수 있어서, 원하는 부분의 과거 실행과정을
보여준다.
예를 들어, -D 3 -F main의 경우 main함수만을 깊이3으로 보여지게 된다.

2. chrome tracing
chrome tracing은 크롬내부에서 제공해주는 기능으로 함수의 활동과 시간을 추청할 수 있다.
특징은 처리과정이 그래프화되어 보여지기 때문에 전체적인 과정을 한 눈에 볼 수 있으며, 더 세부적인 부분은 그래프를 늘려서 볼 수 있다.

3. process_Lifecycle
pdf 파일에 있는 내용 따라해보았습니다.

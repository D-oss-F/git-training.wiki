## 1)Git/Github PR로 이름쓰기 실습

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



(Push하는방법, Pull Request 방법, rebase을 쓰는이유와 방법 포함)

-troubleshooting 사례 설명 (문제해결사례)

(다양한 문제상황들 써주시면 더 좋습니다!)
## uftrace 프로젝트 소개
## uftrace osseu17 실습에 대한 설명
01. merge단계에서의 충돌
2번째 조원 과정
처음 그룹을 만든 팀장이 자신의 계정을 merge하였고,
그 다음 팀원이 merge 하려는 도중에 충돌이 일어났습니다.
그래서 rebase를 해서 각 팀원의 파일을 merge하려고 했습니다.
2번째 조원인 저는 성공했습니다.
git remote add upstream https://github.com/D-oss-F/git-training.git
git fetch upstream master
git rebase upstream/master
git add README
git commit -sm "test pull request2"
git push origin develop
git checkout -b develop2
git add README
git commit -sm "test pull request2"
git push origin develop2
complete merge를 누르고, 계정을 만든 사람이 그것을 승인 하였습니다.

3번째 조원은 실패하였습니다.
위와 같은 방법으로 하는 도중
2번째 조원과 달리 fetch를 하는 과정에서 2번째 조원은 develop으로 fetch를 해서 merge까지 성공했지만,
3번째 조원은 fetch를 develop3(자신이 만든 브랜치)로 하는 과정에서 rebase와 pull request를 실패했다고 추측됩니다.

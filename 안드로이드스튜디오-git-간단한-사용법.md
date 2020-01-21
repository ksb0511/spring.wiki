Welcome to the ksb0511_Android wiki!

<h2>- 처음 git에 올리기</h2>

1. 먼저 repository를 만든다.
1. 작업한 파일에서 VCS -> Enable Version Control Integration 을 누른다.
1. 창이 뜨는데 해당 창에서 Git을 선택하고 OK 버튼을 누른다. -> 이 때 안드로이드 스튜디오 창에 맨 하단부에 Git:master가 생겼는 지 확인
1. 다시 VCS를 누르고 Commit을 한다.(git에 올릴 파일들을 선택하는 과정)
1. 창이 뜨면 자신이 올릴 파일들을 선택한다. 보통은 Unversioned Files 전체를 선택하면 될 것. 그리고 git에 올라갈 Commit Message를 입력한다. 그 후 Commit! (Error 발생 시 Review를 누르고 Error를 없앤 뒤 다시 Commit)
1. VCS -> Git -> push 누르고 푸쉬를 한다.
1. 창이 뜰 경우 처음이면 master -> Define remote라고 뜨는데 여기서 Define remote를 더블 클릭한다.
1. 그리고 URL 부분에 자신이 만든 repository의 url을 입력하고 ok
1. 그리고 push를 누르면 git에 올리기 끝


<h2>- branch 파서 git에 올리기</h2>

1. master를 checkout한 상태에서 맨 하단부에 있는 Git:master를 누르고 +New Branch를 클릭.
2. Branch 이름을 생성한다.
3. Branch에서 작업을 하고 git에 올릴 때에는 일단 자신의 remote branch에 commit -> push를 한다.
4. 그 후 local master에 checkout을 한다. (혹시 remote master에서 변경사항이 있을 경우 꼭 update Project 혹은 pull을 꼭 하고 merge Change를 한다.) 
5. merge Change 버튼을 눌러 창이 뜨면 내 해당 origin branch와 merge를 시킨다.
6. 오류를 전부 해결한 뒤 merge를 시킨다.
7. merge가 끝났으면 내 git에 올리기 위해 commit -> push 과정을 다시 한 번 거친다.
7. 끝이 났으면 전에 있던 local branch를 삭제하고 다시 만들어 작업한다.
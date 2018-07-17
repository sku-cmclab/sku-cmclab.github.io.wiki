# 깃허브 데스크탑(GitHub Desktop) 사용
## 1. 개요
작업이 완료된 홈페이지를 배포하기 위하여 깃허브 데스크탑을 사용합니다. 

물론 터미널을 이용하여 멋지게 `git push origin master`를 입력할 수도 있겠지만 어렵고 최악의 경우 저장소 내용이 날아가게 만들 수도 있습니다. 
## 2. 목차
순서는 다음과 같습니다. 
* 깃허브 데스크탑(GitHub Desktop) 설치
* 저장소(Repository) 가져오기(Clone)
* 커밋(Commit)과 푸시(Push)
## 3. 내용
### 3-1. 깃허브 데스크탑(GitHub Desktop) 설치
![Download GitHub Desktop](https://user-images.githubusercontent.com/41100745/42792855-42a65834-89b2-11e8-9bc5-8bc1dbe33d41.png)
[여기](https://desktop.github.com/)를 들어가서 깃허브 데스크탑을 설치합니다. 

깃허브 데스크탑은 명령어를 타이핑하는 대신 사용자가 마우스 몇 번 클릭으로 깃 서버에 업로드하는 것을 도와줍니다. 
### 3-2. 저장소(Repository) 가져오기(Clone)
깃허브 데스크탑에서 저장소를 사용하기 위해서는 해당 저장소를 가져와야 합니다(Clone). 방법은 두 가지가 있습니다. 
#### (1) 깃허브 홈페이지에서 클론하기
![GitHub Homepage](https://user-images.githubusercontent.com/41100745/42793003-f2aad566-89b2-11e8-9303-eae216cc8ca3.png)
위의 사진처럼 **Clone or download** > **Open in Desktop**을 순서대로 누르고,

![Accept or Decline](https://user-images.githubusercontent.com/41100745/42793053-3493b9d4-89b3-11e8-9086-f22a050cc0a7.png)

이런 창이 뜬다면 왼쪽 버튼을 클릭하면 됩니다. 

![GitHub Desktop](https://user-images.githubusercontent.com/41100745/42794873-3333370a-89bc-11e8-97ac-0a3e1be5f3bf.png)

이후 별 다른 설정 없이 `Clone`을 클릭하면 준비가 완료됩니다. 
#### (2) 깃허브 데스크탑에서 클론하기
위에것 쓰니깐 너무 귀찮아져서 나중에 심심하면 작성하겠습니다. 
### 3-3. 커밋(Commit)과 푸시(Push)
#### (1) 커밋(Commit)
깃(Git)은 소스 코드 관리를 위한 분산 버전 관리 시스템입니다. 여러분이 파일을(여기에서는 HTML이나 CSS 파일이 되겠지요) 수정한다면 그 기록이 깃허브 데스크탑에 남게 됩니다. 이때 이 기록을 저장하는 것을 커밋(Commit)이라고 할 수 있습니다. 

깃에는 브랜치(branch)라는 것이 있는데, 일종의 가지이며 각각은 독립적으로 사용될 수 있습니다. 현재 홈페이지는 `master` 브랜치의 내용이 적용되어 있으며, 나중에 수정/보완이 필요할 경우 개인 브랜치를 만들어 작업 후 커밋/푸시 한 뒤 `merge`하는 것이 더욱 효율적일 수 있습니다. 마찬가지로 이 내용 역시 심심하면 작성하겠습니다. 

기억해야 할 것은 상단 중앙 즈음에 현재 브랜치인 `Current branch`가 `master`로 되어 있고, 그 후 `Fetch origin`을 클릭하여 서버와 현재 로컬 상태를 동기화해 주는 것입니다. 이 후 파일을 수정한 뒤 깃허브 데스크탑을 보면 다음 그림과 같이 되어 있을 것입니다. 

![File Changes](https://user-images.githubusercontent.com/41100745/42796853-653570dc-89c7-11e8-8cf6-bc8083c26635.png)

초록색 부분은 추가된 것이고, 사진에는 없지만 붉게 변한다면 삭제된 것입니다. 

확인 후 커밋(Commit)하기 위한 정보를 왼쪽 아래 `Summary`와 `Description`를 작성합니다. `Summary`는 수정한 내용의 제목을 간단하게, `Description`은 수정한 내용을 항목별로 정리해서 작성하면 좋습니다. 정보를 작성한 후 아래의 `Commit to master` 버튼을 클릭합니다. 

별 이상 없이 커밋이 완료되었습니다. 하지만 아직 서버에는 업로드되지 않아 내용이 적용되지는 않았습니다. 
#### (2) 푸시(Push)
앞서 커밋을 했는데, 이는 변경 내용을 저장한 것에 불과합니다. 변경 내용을 사용자들과 공유하기 위하여 서버에 업로드 해야하는데 이걸 푸시(Push)라고 설명합니다. 

![Pushing](https://user-images.githubusercontent.com/41100745/42797271-5f7693c2-89c9-11e8-84e7-fa2ed301e160.png)

상단 브랜치 선택 버튼 오른쪽에 `Push origin`으로 바뀌었습니다. 현재 서버로 업로드하지 않은 변경 내용(커밋) 한 개가 있으며 이를 업로드 할 준비가 되어 있는 상태입니다. 

그냥 간단하게 `Push origin`을 클릭하면 서버로 업로드가 됩니다. 이로써 변경 내용이 적용되고 우리는 바뀐 내용을 확인할 수 있게 됩니다. 
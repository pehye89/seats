# 자리배치

강당 부서별 자리배치도를 만들고, 여러 날의 배치도를 비교하는 웹 프로그램입니다. `index.html` 파일 하나로 동작해요.

## GitHub에 올려서 쓰기

1. GitHub에서 새 저장소를 만들고 `index.html`을 올립니다.
2. 저장소 **Settings › Pages**에서 *Deploy from a branch*, 브랜치 `main`, 폴더 `/ (root)`를 고르고 저장합니다.
3. 잠시 뒤 `https://<내아이디>.github.io/<저장소이름>/` 주소로 열 수 있어요.

> 무료 계정에서는 GitHub Pages를 쓰려면 저장소가 공개여야 해요. 그러면 같은 저장소에 저장한 부서 인원과 배치도도 누구나 볼 수 있어요. 공개가 곤란하면 페이지용 공개 저장소와 데이터용 비공개 저장소를 따로 만들고, 프로그램에는 비공개 저장소를 적으세요.

## 어느 PC에서나 이어서 작업하기 (GitHub 동기화)

부서·연합 설정과 모든 배치도 정보를 저장소의 JSON 파일 하나(`seating-data.json`)에 저장해요. 이미지는 저장하지 않아요.

### 처음 PC에서

1. 오른쪽 위 **GitHub 연결** 버튼을 누릅니다.
2. 저장소(`내아이디/seating`), 브랜치(`main`), 파일(`seating-data.json`), 액세스 토큰을 넣고 **이 PC에 토큰 기억**과 **자동 동기화**를 켭니다.
3. **지금 저장**을 누릅니다.

### 다른 PC에서

1. 같은 페이지(GitHub Pages 주소)를 엽니다.
2. **GitHub 연결**에서 같은 저장소와 토큰을 넣고 **GitHub에서 불러오기**를 누릅니다.

### 그다음부터

- 무언가 바꾸면 몇 초 뒤 자동으로 GitHub에 저장돼요. 오른쪽 위 버튼이 *저장 대기 → 저장 중… → 저장됨 21:30*으로 바뀌어요.
- 페이지를 열거나 다른 창에 있다 돌아오면 GitHub의 최신 내용을 불러와요.
- 두 PC에서 동시에 고쳐 내용이 엇갈리면 버튼이 **확인 필요**로 바뀌어요. 눌러서 *GitHub 내용 불러오기* 또는 *이 PC 내용으로 덮어쓰기*를 고르세요.
- 인터넷이 끊겨도 이 PC에는 계속 저장되고, 다음에 연결되면 GitHub에 올라가요.
- 저장할 때마다 커밋이 하나씩 쌓여서, 예전 상태는 GitHub의 파일 기록(History)에서 볼 수 있어요.

### 토큰 만들기

1. GitHub › **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**
2. *Repository access*에서 **Only select repositories**를 고르고 저장할 저장소 하나만 선택
3. *Permissions › Repository permissions*에서 **Contents**를 **Read and write**로
4. 만든 토큰을 프로그램의 *액세스 토큰* 칸에 붙여넣기

토큰은 GitHub로만 보내지고, *이 PC에 토큰 기억*을 켰을 때만 그 브라우저에 남아요. 공용 PC에서는 끄세요. 공개 저장소는 토큰 없이 불러오기만 할 수도 있어요.

## 그 밖의 저장 방법

- **기본 설정 › 백업 › 데이터 파일 저장:** `seating-data.json`과 같은 형식의 파일을 내 컴퓨터에 저장
- **이미지로 저장 / 비교 이미지 저장:** PNG를 내 컴퓨터에 저장
- **파일로 불러오기:** 저장소의 `seating-data.json`이나 백업 파일을 **기본 설정 › 백업 › 파일 열기**로 열기

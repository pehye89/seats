# 자리배치

강당 부서별 자리배치도를 만들고, 여러 날의 배치도를 비교하는 웹 프로그램입니다. `index.html` 파일 하나로 동작해요.

## GitHub에 올려서 쓰기

1. GitHub에서 새 저장소를 만들고 `index.html`을 올립니다.
2. 저장소 **Settings › Pages**에서 *Deploy from a branch*, 브랜치 `main`, 폴더 `/ (root)`를 고르고 저장합니다.
3. 잠시 뒤 `https://<내아이디>.github.io/<저장소이름>/` 주소로 열 수 있어요.

> 무료 계정에서는 GitHub Pages를 쓰려면 저장소가 공개여야 해요. 그러면 저장한 배치도와 부서 인원도 누구나 볼 수 있어요. 공개가 곤란하면 비공개 저장소를 따로 만들어 데이터 저장용으로만 쓰세요. 이 경우 `index.html`은 내 컴퓨터에서 열면 돼요.

## [GitHub] 버튼으로 저장하기

오른쪽 위 **GitHub** 버튼을 누르고 아래를 채웁니다. 저장소, 브랜치, 폴더는 다음에 열 때 기억돼요.

| 칸 | 예시 | 설명 |
| --- | --- | --- |
| 저장소 | `내아이디/seating` | 데이터를 저장할 저장소 |
| 브랜치 | `main` | 없으면 새로 만들어요 |
| 폴더 | `seating` | 저장소 안에서 파일이 들어갈 폴더 |
| 액세스 토큰 | `github_pat_…` | 아래에서 만든 토큰 |

### 토큰 만들기

1. GitHub › **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**
2. *Repository access*에서 **Only select repositories**를 고르고 저장할 저장소 하나만 선택
3. *Permissions › Repository permissions*에서 **Contents**를 **Read and write**로
4. 만든 토큰을 프로그램의 *액세스 토큰* 칸에 붙여넣기

토큰은 GitHub로만 보내지고, *이 브라우저에 토큰 기억*을 켰을 때만 이 브라우저에 남아요. 공용 PC에서는 끄세요.

### 저장되는 파일

[GitHub에 저장]을 누를 때마다 아래 파일이 하나의 커밋으로 올라가요. 예전 버전은 커밋 기록에 남아 있어요.

```
seating/
├─ seating-data.json   부서·연합 설정과 모든 배치도 (불러오기용)
├─ 1일차.png            배치도마다 한 장 (부서명만)
├─ 2일차.png
├─ 비교.png             모든 배치도를 나란히
└─ README.md           저장 시각과 이미지 미리보기
```

이름을 바꾸거나 삭제한 배치도의 예전 PNG는 다음 저장 때 지워져요.

## 불러오기

- **GitHub에서:** GitHub › **GitHub에서 불러오기**. 공개 저장소는 토큰 없이도 불러올 수 있어요.
- **파일로:** 저장소에서 `seating-data.json`을 내려받은 뒤 **기본 설정 › 백업 › 파일 열기**를 누르세요.

불러오면 지금 화면의 내용이 바뀌어요. 바로 전 상태로 돌아가려면 되돌리기(↶)를 누르세요.

## 그 밖의 저장 방법

- **기본 설정 › 백업 › 데이터 파일 저장:** `seating-data.json`과 같은 형식의 파일을 내 컴퓨터에 저장
- **이미지로 저장 / 비교 이미지 저장:** PNG를 내 컴퓨터에 저장
- 작업 내용은 쓰고 있는 브라우저에 자동으로 저장돼요.

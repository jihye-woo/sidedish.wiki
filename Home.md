###
## WTS 멤버 소개

### Tree [@choitree](https://github.com/choitree)
> 메인 코더 
### Woody [@jihye-woo](https://github.com/jihye-woo)
> 서브 코더 
### Sienna [@Seohyoung](https://github.com/Seohyoung)
> 코드 래퍼
### Tami [@ink-0](https://github.com/ink-0)
> 비주얼 코더(그 비주얼 아님) 

## 컨벤션

### 이슈 컨벤션
 - 작업 제목
 - BE/FE 라벨 (BE/FE)
 - 이슈 타입 라벨 (feature/refactor)

### 브랜치 컨벤션
 - BE/feature/issue_num/{작업내용}
 - FE/refactor/issue_num/{작업내용}

### 커밋 메시지 컨벤션
- 커밋 구조
```
[#issue_number] feat: commit message
 - body 내용 1
 - body 내용 2
 ( footer는 옵션 ) 
```

- 커밋 타입
```
feat : 새로운 기능 추가
fix : 버그 수정
docs : 문서 수정
style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
refactor : 코드 리팩토링
test : 테스트 코드
chore : 빌드 업무 수정, 패키지 매니저 수정
```
- 참조 링크 : https://doublesprogramming.tistory.com/256

### API 컨벤션
- 반찬 서비스 [Mock API](https://docs.google.com/spreadsheets/d/1Z1EHT3meGchLY4FB0DBFqXmol_P4nteoNdMgEyt8IUo/edit#gid=0) 참고하여 진행

## 디렉토리 구조
 - backend와 frontend 디렉토리를 따로 생성해 작업
 - deploy 디렉토리 생성하여 빌드한 jar 파일 추가

## 브랜치 전략
 - 메인 브랜치는 team15
 - 머지용 브랜치 dev 생성
 - 각각 dev-BE, dev-FE 브랜치를 team15에서 생성
 - 백엔드는 dev-BE 아래에서, 프론트는 dev-FE 아래에서 브랜치를 issue 별로 생성해 작업
 - dev-BE, dev-FE 각각 PR 요청을 한 뒤 dev 브랜치로 머지

## 스크럼 시간
- 오전 : BE, FE 전체 스크럼
- 오후 : BE / FE 각각 스크럼

## 용어 정리
- 주어진 [반찬서비스  Mock API 데이터 형태](https://docs.google.com/spreadsheets/d/17oBM74XKAAJdk0NhxQp54gz19tC-P-DY_K3KOiR5GjE/edit#gid=771863556) 필드명으로 준용함

## 참조 링크 정리용 notion
- https://www.notion.so/W-T-S-Wordclass-Team-sidedish-515622919c7143f5b31f2a84327761d8

 
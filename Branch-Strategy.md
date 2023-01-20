## Branch Strategy

`Version 1.0` 까지 git flow 와 github flow 의 일부를 취하여 간소화 하여 사용한다

- main → develop
    - 작업시작시 :  develop → feat/{#이슈번호}-{간단한 설명}
    - 작업완료시 :  feat/{#이슈번호}-{간단한 설명} → develop
    - 배포 완료시 : main 에 develop 병합 후 release tag

```swift
main
develop
	|_ feat/이슈번호-작업요약
	|_ fix/이슈번호-작업요약
	|_ docs/
	|_ hofix/
```

### 브랜치 네이밍

```swift
{태그이름}/{#이슈번호}-{간단한 설명}
```

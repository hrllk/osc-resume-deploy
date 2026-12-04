# osc-resume-deploy

오픈소스컨설팅 CI/CD 기술인터뷰 — **배포 설정 저장소**.
Argo CD 가 이 저장소를 바라보고 클러스터를 Git 선언에 맞춘다.

- 소스: [osc-resume](https://github.com/hrllk/osc-resume)
- 공개 URL: https://cv.jgitkins.org

## 왜 저장소를 나눴나

Jenkins 가 빌드 후 여기에 이미지 태그를 커밋한다. 소스와 같은 저장소였다면
그 커밋이 webhook 을 다시 때려 **무한 빌드 루프**가 된다. 저장소를 나누면
구조적으로 차단된다.

## 구조

```
base/                    Deployment · Service · Ingress
overlays/prod/           kustomization.yaml  ← Jenkins 가 이미지 태그를 여기에 쓴다
```

## 사람이 직접 kubectl 을 치지 않는다

클러스터 변경은 전부 이 저장소의 커밋을 거친다. 그래서 "지금 무엇이 떠 있나"의
답이 Git 에 있고, 누가 언제 바꿨는지가 커밋 이력으로 남는다.
되돌리기는 커밋 되돌리기다.

Argo CD Project `osc` 가 적용 범위를 `demo-app` 네임스페이스와
Deployment/Service/Ingress 세 종류로 제한한다. 운영 네임스페이스(`resale`)는
이 저장소에서 건드릴 수 없다.

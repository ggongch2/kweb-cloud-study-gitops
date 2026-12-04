# Week 6: GitOps (파일이 진짜)

지금까지는 `kubectl apply`를 손으로 했습니다. 이번 주엔 **git에 올린 파일이 곧 클러스터의 원하는 상태**가 되게 합니다.
파일을 고쳐 커밋하면, 클러스터 안의 **Argo CD**가 그걸 가져가서 맞춰 줍니다.

```
app/
  kustomization.yaml   ← 이 폴더를 하나로 묶는 목록 (ConfigMap·이미지 태그도 여기서)
  deployment.yaml      ← 5주차와 거의 같음
  service.yaml
  db.yaml
  ingress.yaml         ← host를 내 주소로
application.yaml       ← Argo CD에게 "이 레포를 내 namespace에" 주문하는 파일 (처음 한 번만 손으로)
```

> 파일 수정은 **GitHub 웹에서** 하는 걸 추천합니다 (파일 열기 → 연필 아이콘 → Commit changes).
> 레포 페이지에서 `.` 키를 누르면 웹 VS Code(github.dev)도 열립니다. 실습 VM에 GitHub 비밀번호를 둘 필요가 없어요.

---

## 미션 0. 내 레포 만들기

1. 이 레포 오른쪽 위 **Use this template → Create a new repository**
   - 이름: `kweb-cloud-study-gitops`, **Public** (Argo CD가 비밀번호 없이 읽어야 함)
2. 내 레포에서 `app/ingress.yaml`의 `kweb-www`를 `kweb-<내 아이디>`로 고쳐 커밋

## 미션 1. Argo CD에게 맡기기

실습 VM에서:

```bash
kubectl get secret db || kubectl create secret generic db --from-literal=password=$(openssl rand -hex 12)
```
(Secret은 git에 넣지 않습니다. 5주차에 만든 게 있으면 그대로)

`application.yaml`을 VM으로 가져와서 `<내 아이디>` 세 곳과 `<내 GitHub 아이디>` 한 곳을 바꾼 뒤:

```bash
GH=<내 GitHub 아이디>
curl -sO https://raw.githubusercontent.com/$GH/kweb-cloud-study-gitops/main/application.yaml
sed -i "s/<내 아이디>/$USER/g; s/<내 GitHub 아이디>/$GH/" application.yaml
cat application.yaml                # 확인
kubectl apply -f application.yaml
kubectl get application -w          # SYNC STATUS: Synced, HEALTH STATUS: Healthy 가 될 때까지
kubectl get all,cm
```
- 이번엔 `deployment.yaml`, `service.yaml`을 하나도 apply 하지 않았습니다. 누가 만들었을까요?
- ConfigMap 이름이 `app-config-xxxxxx` 입니다. 뒤의 글자는 무엇일까요? (`kubectl kustomize`를 쓸 수 있다면 레포를 clone해서 `kubectl kustomize app/`로 미리 볼 수 있음)
- `https://kweb-<내 아이디>.fjey.me` 에 접속해 보세요.
- Argo CD 화면(읽기 전용): **https://kweb-argocd.fjey.me** → 내 아이디 namespace의 `app`을 눌러 트리를 보세요.

## 미션 2. git push = 배포

GitHub 웹에서 `app/kustomization.yaml`의 `GREETING=...`을 아무 문장으로 바꿔 커밋하고:

```bash
kubectl get application -w
kubectl get pods -w                 # 새 Pod으로 교체되는 게 보이나요?
```
- 30초 안에 반영됩니다. 기다리기 싫으면: `kubectl annotate application app argocd.argoproj.io/refresh=normal --overwrite`
- `kubectl get cm`: ConfigMap 이름이 바뀌었나요? 5주차엔 `rollout restart`를 손으로 쳤는데, 이번엔 왜 알아서 됐을까요?

## 미션 3. 손으로 고치면?

```bash
kubectl scale deploy/app --replicas=10
kubectl get pods -w
```
- 10개가 됐다가… 어떻게 되나요? (`selfHeal: true`)
- `kubectl delete svc app` 도 해 보세요.
- 그럼 replicas를 10으로 바꾸고 싶으면? → `deployment.yaml`을 고쳐 커밋

## 미션 4. 망가뜨리고 되돌리기

`app/kustomization.yaml`의 `newTag: latest`를 `newTag: nope`으로 커밋.

```bash
kubectl get application        # HEALTH STATUS는?
kubectl get pods               # 옛 Pod들은?
```
되돌리기: 방금 커밋을 되돌리는 커밋을 하나 더 합니다 (웹에서 `nope`을 다시 `latest`로, 또는 clone해서 `git revert HEAD && git push`).

- 4주차엔 `rollout undo`를 했는데 파일은 `:nope`으로 남아 있었죠. 이번엔?
- 레포의 **커밋 목록**이 곧 배포 기록입니다.

## 미션 5. Probe 맛보기

`app/deployment.yaml`의 컨테이너 아래(`resources:`와 같은 들여쓰기)에 추가해 커밋:

```yaml
          readinessProbe:          # 요청 받을 준비 됐나? 아니면 Service 목록에서 뺌
            httpGet:
              path: /healthz
              port: 3000
            periodSeconds: 5
          livenessProbe:           # 살아 있나? 아니면 컨테이너 재시작
            httpGet:
              path: /healthz
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 10
```
```bash
kubectl get pods -w                       # READY 0/1 → 1/1 이 되는 순간
kubectl describe pod <app Pod> | grep -A2 -i probe
```
- `livenessProbe`의 path를 `/nope`으로 바꿔 커밋하면? `RESTARTS` 열을 보세요. 확인했으면 원래대로.

## 정리 (스터디 끝)

```bash
kubectl delete application app      # Argo CD의 관리만 끊김 (리소스는 남음)
kubectl delete all,ingress,pvc,cm --all
```

---

### 더 해볼 사람
- `app/`을 복사해 `app-staging/`을 만들고 replicas나 GREETING만 다르게 → Application을 하나 더. 같은 파일, 다른 환경 (Kustomize overlay라는 이름으로 찾아보세요)
- 3주차 CI(GitHub Actions)가 이미지를 만든 뒤 `kustomization.yaml`의 `newTag`를 그 sha로 고쳐 커밋하게 하면? → **CI가 이미지, git이 배포**. 이걸 자동으로 해 주는 도구: Argo CD Image Updater
- Secret을 git에 안전하게 넣는 방법: Sealed Secrets, External Secrets

## 막혔을 때

| 증상 | 확인할 것 |
|---|---|
| `kubectl get application`에 STATUS가 비어 있음 | 잠깐 기다리기 (30초). 계속 비면 `kubectl describe application app`의 Conditions |
| `Unknown` / repository not found | `repoURL` 오타, 레포가 **Public**인지 |
| `application destination ... is not permitted` | `namespace`(두 곳)와 `project`가 내 아이디인지 |
| `OutOfSync`인데 안 맞춰짐 | `syncPolicy.automated`가 있는지. Conditions의 에러 메시지 |
| Ingress가 거절됨 (denied) | `app/ingress.yaml`의 host가 `kweb-<내 아이디>.fjey.me`인지 |
| app Pod `CreateContainerConfigError` | Secret `db`가 있는지 (미션 1 첫 줄) |
| 커밋했는데 안 바뀜 | 30초 기다리거나 refresh 어노테이션. `kubectl get application -o wide`의 REVISION이 최신 커밋인지 |

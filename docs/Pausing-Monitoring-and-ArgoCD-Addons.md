# 모니터링·ArgoCD 부가 컴포넌트 일시 중지 (2026-12-23)

## 배경
새 사업 프로젝트(side-business)를 올릴 메모리를 확보하려고, 꼭 필요하지 않은 워크로드를 내린다.
남기는 것은 personal-kg(neo4j + MCP), bunpuri(Vercel 공개 서비스의 백엔드), ArgoCD 핵심, Traefik, CoreDNS, metrics-server(`kubectl top`·k9s용)다.

중지 전 메모리: master 2041Mi (69%) / worker1 840Mi (57%) / worker2 1283Mi (75%)

## 내린 것

### 1. monitoring 앱 전체 (git, ArgoCD가 반영)
이전 중지 때처럼 `selfHeal: true`라서 git으로 내렸다.

| 파일 | 변경 |
|---|---|
| `apps/monitoring/prometheus-deployment.yaml` | replicas 1 → 0 |
| `apps/monitoring/grafana-deployment.yaml` | replicas 1 → 0 |
| `apps/monitoring/kube-state-metrics-deployment.yaml` | replicas 1 → 0 |
| `apps/monitoring/headlamp-deployment.yaml` | replicas 1 → 0 (k9s로 대체) |
| `apps/monitoring/node-exporter-daemonset.yaml` | `nodeSelector: homelab/paused: "true"` 추가. 이 라벨을 가진 노드가 없어서 파드가 0개가 된다 |

PVC(`grafana-pvc`, `prometheus-pvc`), ConfigMap, Service, RBAC는 그대로 두었다.

### 2. ArgoCD 부가 컴포넌트 (kubectl, git 밖)
ArgoCD 본체는 ArgoCD Application이 관리하지 않기 때문에(`kubectl apply`로 설치) `kubectl scale`로 내려도 되돌아가지 않는다. 단, 설치 매니페스트를 다시 apply하면 1로 돌아온다.

| Deployment | 내린 이유 |
|---|---|
| `argocd-dex-server` | SSO 미사용 (`argocd-cm`에 dex/oidc 설정 없음) |
| `argocd-notifications-controller` | 알림 설정 없음 |
| `argocd-applicationset-controller` | ApplicationSet 리소스 0개 |
| `argocd-image-updater-controller` | 대상이 target-tracking-service·threat-intel-ai-service뿐인데, 둘 다 이미 replicas 0 |

남긴 것: `argocd-server`, `argocd-repo-server`, `argocd-application-controller`, `argocd-redis` (sync에 필요)

## 복구
```bash
# monitoring
git revert <이 커밋>
git push origin main

# ArgoCD 부가 컴포넌트
kubectl -n argocd scale deploy argocd-dex-server argocd-notifications-controller \
  argocd-applicationset-controller argocd-image-updater-controller --replicas=1
```

# Loki 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `loki_port` | 3100 | 호스트에 게시하는 포트입니다. |
| `loki_home` | /app/loki-docker | Compose 프로젝트 경로입니다. |
| `loki_image` / `loki_ver` | grafana/loki / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `loki_data` | /data/loki | 컨테이너 /tmp/loki와 연결합니다. |
| `container_name` | loki | 같은 호스트의 다른 컨테이너 이름과 겹치지 않게 합니다. |
| `use_traefik_tls` | false | Traefik 라우팅을 사용할 때 TLS 라벨을 추가합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[기본 변수](../defaults/main.yml) · [경로 변수](../vars/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)

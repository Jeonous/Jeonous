# 전도영 (Do Yeong Jeon)

Agentic AI System을 설계하고, 개발과 운영 프로세스를 구축하는 SW 엔지니어입니다. 대학원에서 강화학습 기반 SW 시스템을 연구했고, 이후 AI 모델 서빙 플랫폼과 K8s·GPU 인프라를 설계하고 운영해 왔습니다.  
Software engineer designing agentic AI systems and the processes that take them to production. I researched reinforcement learning-based software systems in graduate school, and have since designed and operated AI model serving platforms and Kubernetes/GPU infrastructure.

업무 코드와 대학원 연구 코드는 각각 회사와 연구실 저장소에 있어 공개되어 있지 않습니다.  
Work and graduate research code live in company and lab repositories and are not public.

**기술 / Skills**
- SW Design: UML · SRS · C4 · ADR
- Backend: Python · FastAPI · SQLAlchemy · MariaDB · PostgreSQL
- Infra: Kubernetes · Helm · NVIDIA GPU Operator · DRA · Prometheus · GitLab CI/CD · GCP · Cilium
- Serving·MLOps: vLLM · TEI · Kubeflow Training Operator · MLflow

**오픈소스 이슈 보고 / Open source issues**
- kubernetes-sigs/dra-driver-nvidia-gpu [#1272](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/issues/1272)  
  gpu-kubelet-plugin이 NVML 라이브러리를 찾을 때 같은 이름의 디렉터리를 선택해 재시작을 반복하는 문제를 보고했고, 수정 PR [#1275](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1275)가 머지됐습니다.  
  Reported an NVML library discovery bug in gpu-kubelet-plugin; fixed by the merged PR #1275.  
  같은 탐색 코드를 쓰던 NVIDIA/go-nvlib [#108](https://github.com/NVIDIA/go-nvlib/pull/108)과 NVIDIA/k8s-device-plugin [#2025](https://github.com/NVIDIA/k8s-device-plugin/pull/2025)에도 같은 수정이 머지됐습니다. 수정 PR은 모두 다른 기여자가 작성했습니다.  
  The same fix was also merged into NVIDIA/go-nvlib #108 and NVIDIA/k8s-device-plugin #2025, which share the same discovery code. All fix PRs were written by other contributors.
- stablyai/orca [#11496](https://github.com/stablyai/orca/issues/11496)  
  Windows 사용자 이름에 한글 같은 비ASCII 문자가 있으면 Claude Code 훅이 빠른 경로 대신 PowerShell 경로로 실행돼 호출마다 약 3배 느려지는 문제를 측정과 함께 보고하고, 수정 PR [#11497](https://github.com/stablyai/orca/pull/11497)을 올렸습니다. 메인테이너가 진단을 확인했고, 같은 문제를 함께 해결한 더 넓은 수정이 먼저 반영되어 PR은 머지되지 않고 closed 됐습니다.  
  Reported, with measurements, that Claude Code hooks fell back to a roughly 3x slower PowerShell launcher on Windows profiles with non-ASCII names, and opened fix PR #11497. The maintainer confirmed the diagnosis; a broader fix landed first, so the PR was closed without merging.

**연락 / Contact**  
[LinkedIn](https://www.linkedin.com/in/do-yeong-jeon)

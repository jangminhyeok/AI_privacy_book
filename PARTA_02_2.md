# Windows에서 NVIDIA 드라이버 확인하고 설치하기

『AI 시대의 프라이버시와 보안』 부록 A 2절 ‘로컬 LLM: 나만의 AI 만들기’에서 소개한 NVIDIA GPU 가속을 쓰기 위해, Windows에서 NVIDIA 그래픽카드 드라이버를 확인하고 설치·업데이트하는 방법입니다.

> 확인: 2026년 12월 · Windows · Ollama·NVIDIA 공식 문서 기준
> 서비스 화면은 예고 없이 바뀔 수 있습니다. 화면이 다르면 메뉴 이름을 기준으로 찾아 주세요.

## 책 출간 뒤 바뀐 점

책의 설명과 같습니다.

## 따라 하기

Windows : NVIDIA 그래픽카드와 드라이버가 갖춰져 있으면 Ollama가 자동으로 GPU를 감지하여 사용하므로 별도의 설정은 필요 없습니다. 먼저 내 그래픽카드의 모델과 연산 능력(Compute Capability)을 확인합니다. Ollama는 연산 능력 5.0 이상의 GPU를 지원하고, Windows에서는 드라이버 551.61 이상이 필요합니다. 연산 능력이 5.0~6.2인 GPU(GTX 750, GTX 900·1000 시리즈 등)는 드라이버 570 이상이 필요합니다. 드라이버가 설치되어 있지 않거나 이보다 오래되었다면 NVIDIA 공식 드라이버 페이지에서 내 그래픽카드에 맞는 드라이버를 내려받아 설치합니다. Ollama 공식 문서는 별도의 CUDA 툴킷 설치를 요구하지 않습니다.

### 1. 그래픽카드와 드라이버 확인하기

① 명령 프롬프트나 PowerShell에서 `nvidia-smi -L`을 입력해 컴퓨터에 있는 NVIDIA GPU 목록 확인하기. Ollama 공식 문서에서 GPU 이름과 고유 번호(UUID)를 확인할 때 안내하는 명령입니다. ([Ollama 하드웨어 지원](https://docs.ollama.com/gpu))

② NVIDIA 제어판을 열고 도움말(Help) 메뉴 또는 제어판 왼쪽 아래의 시스템 정보(System Information) 클릭, 그다음 설치된 그래픽카드와 드라이버 정보 확인하기 ([NVIDIA 제어판 도움말](https://www.nvidia.com/content/Control-Panel-Help/vLatest/en-gb/mergedProjects/nvcplENG/Get_information_about_your_program_and_computer.htm))

③ NVIDIA의 [CUDA GPU 목록](https://developer.nvidia.com/cuda-gpus)에서 내 그래픽카드 모델을 찾아 연산 능력 확인하기

④ 연산 능력과 드라이버 버전이 아래 조건에 맞는지 확인하기 ([Ollama Windows 요구 사항](https://docs.ollama.com/windows))

| 연산 능력 | Windows에서 필요한 드라이버 |
|---|---|
| 5.0~6.2 (GTX 750, GTX 900·1000 시리즈 등) | 570 이상 |
| 그 밖의 지원 GPU(5.0 이상) | 551.61 이상 |

### 2. 드라이버 설치·업데이트하기

⑤ NVIDIA 공식 드라이버 페이지(https://www.nvidia.com/drivers)에서 제품 카테고리, 제품 시리즈, 제품, 운영체제, 언어, 드라이버 종류를 차례로 고르고 [Find Drivers] 클릭하기

⑥ 검색 결과에서 드라이버 버전이 ④의 조건 이상인지 확인, 그다음 드라이버를 내려받아 실행해 설치하기

같은 페이지에서 안내하는 NVIDIA App을 설치하면 드라이버를 최신 상태로 유지하는 데 도움을 받을 수 있습니다.

### 3. Ollama가 GPU를 쓰는지 확인하기 (선택)

⑦ Ollama에서 모델로 대화를 시작한 뒤, 명령 프롬프트나 PowerShell에서 `ollama ps`를 입력하고 PROCESSOR 항목 확인하기. 공식 문서에 따르면 `100% GPU`는 모델이 모두 GPU에 올라간 상태, `100% CPU`는 모두 시스템 메모리에 올라간 상태, `48%/52% CPU/GPU`처럼 나뉘어 표시되면 GPU와 시스템 메모리에 나뉘어 올라간 상태입니다. ([Ollama FAQ](https://docs.ollama.com/faq))

```
ollama ps
```

공식 문서에 실린 출력 예시는 다음과 같습니다. PROCESSOR가 `100% GPU`이면 GPU 가속이 제대로 작동하고 있는 것입니다.

```
NAME        ID            SIZE    PROCESSOR   UNTIL
llama3:70b  bcfb190ca3a7  42 GB   100% GPU    4 minutes from now
```

## 알아 두기

- GPU가 없어도 CPU만으로 Ollama를 실행할 수 있지만, 응답 속도가 상당히 느려집니다.

---

[책 QR 문서 목록으로 돌아가기](README.md)

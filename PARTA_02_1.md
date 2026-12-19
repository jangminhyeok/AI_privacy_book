# macOS에 Ollama 설치하고 첫 로컬 모델 실행하기

『AI 시대의 프라이버시와 보안』 부록 A 2절 ‘로컬 LLM: 나만의 AI 만들기’에서 소개한 Ollama를 macOS에 설치하고, 로컬 모델을 내려받아 첫 대화를 나누는 화면입니다.

> 촬영: 2026년 12월 · macOS 26.6.1 · Safari 26.6 · Ollama 0.40.24(영어 화면)
> 서비스 화면은 예고 없이 바뀔 수 있습니다. 화면이 다르면 메뉴 이름을 기준으로 찾아 주세요.

## 책 출간 뒤 바뀐 점

- **macOS 내려받기 링크**: 책에서는 [macOS]를 골라 dmg 파일을 내려받는다고만 설명했지만, 지금은 [macOS] 탭의 [Download manually] 링크를 눌러 내려받습니다. 같은 화면에 터미널 설치 명령도 함께 표시됩니다. ([Ollama macOS 다운로드](https://ollama.com/download/mac) · [Ollama macOS 문서](https://docs.ollama.com/macos))
- **모델 선택 버튼**: 책에서는 [Select a model] 버튼을 누른다고 설명했지만, 전에 쓴 모델이 있으면 버튼에 그 모델 이름(그림에서는 gemma3:1b)이 표시됩니다.
- **모델 검색창**: 모델 목록 위쪽에 [Find model...] 검색창이 있어 모델 이름으로 찾을 수 있습니다.

## 따라 하기

macOS : https://ollama.com 에서 사이트 우측 상단의 [Download] 버튼을 누릅니다. 나타난 화면에서 [macOS]를 고른 뒤 [Download manually]를 눌러 dmg 파일(Ollama.dmg)을 내려받습니다. 같은 화면의 터미널 설치 명령(curl -fsSL https://ollama.com/install.sh | sh)을 써도 되지만, 명령어가 익숙하지 않다면 설치 파일이 편합니다. 내려받은 Ollama.dmg를 열고 Ollama 아이콘을 Applications 폴더로 끌어다 놓으면 설치가 끝납니다. [응용 프로그램] 폴더에서 Ollama를 실행한 뒤, 채팅창 아래의 모델 버튼을 눌러 내려받기 아이콘(↓)이 붙은 로컬 모델을 고릅니다. 채팅창에 질문을 입력하고 보내면 모델을 내려받은 뒤 답변을 시작합니다.

책에서는 deepseek-r1:8b 모델로 시연했지만, 아래 그림은 더 가벼운 llama3.2:3b 모델로 진행했습니다. 모델은 내 컴퓨터 사양에 맞게 아무것이나 골라도 됩니다. 책의 모델 크기 표를 참고하세요.

① Ollama 사이트에서 우측 상단의 [Download] 버튼 누르기

![Ollama 사이트의 Download 버튼](images/PARTA_02_1/01_ollama_home.png)

② 나타난 화면에서 [macOS]를 누르고 [Download manually] 클릭

![Download Ollama 화면의 macOS 탭과 Download manually 링크](images/PARTA_02_1/02_macos_download.png)

③ Safari 우측 상단의 다운로드 버튼을 눌러 내려받은 Ollama.dmg 열기. Finder의 다운로드 폴더에서 파일을 열어도 됩니다.

![Safari 다운로드 목록의 Ollama.dmg](images/PARTA_02_1/03_download_list.png)

④ 열린 창에서 왼쪽의 Ollama 아이콘을 오른쪽 Applications 폴더로 끌어다 놓기

![Ollama 아이콘과 Applications 폴더](images/PARTA_02_1/04_dmg_install.png)

⑤ 전에 설치한 Ollama가 있으면 ‘이름이 ‘Ollama’인 이전 항목이 이미 이 위치에 있습니다’라는 창이 나타납니다. 이때는 [대치] 클릭. 처음 설치한다면 이 창은 나타나지 않습니다.

![기존 Ollama를 대치할지 묻는 창](images/PARTA_02_1/05_replace_existing.png)

⑥ [응용 프로그램] 폴더에서 Ollama를 실행하고 사진과 같은 채팅 화면이 나타나는지 확인. 입력창 아래 모델 버튼에는 [Select a model] 또는 전에 쓴 모델 이름이 표시됩니다.

![Ollama 첫 실행 채팅 화면](images/PARTA_02_1/06_first_launch.png)

⑦ 입력창 아래의 모델 버튼 클릭. 이름이 cloud로 끝나고 구름 아이콘이 붙은 모델은 Ollama 서버에서 실행되는 클라우드 모델이고, 내려받기 아이콘(↓)이 붙은 모델은 내 컴퓨터에서 실행하는 모델입니다.

![모델 목록 창](images/PARTA_02_1/07_model_picker.png)

⑧ 목록 위쪽의 [Find model...] 검색창에 사용할 모델 이름(그림에서는 llama3.2:3b)을 입력하고, 내려받기 아이콘(↓)이 붙은 결과 클릭

![검색창에 llama3.2:3b를 입력한 결과](images/PARTA_02_1/08_select_local_model.png)

⑨ 채팅창에 질문(그림에서는 “안녕하세요? 한 문장으로 인사해 주세요.”)을 입력하고 오른쪽 끝의 원형 보내기 버튼 누르기, 그다음 ‘Downloading model’ 표시와 함께 다운로드 진행 상태가 나타나는지 확인

![Downloading model 진행 화면](images/PARTA_02_1/09_model_download.png)

⑩ 다운로드가 끝나면 사진과 같이 AI 모델이 답변하는지 확인

![로컬 모델의 첫 답변](images/PARTA_02_1/10_local_reply.png)

## 알아 두기

- 이미 Ollama가 실행 중인 상태에서 새 버전을 복사하면 ‘Ollama’ 항목이 사용 중이라는 오류가 나타날 수 있습니다. 이때는 실행 중인 Ollama를 종료한 뒤 다시 복사하세요.
- 책에서 설명했듯이 클라우드 모델과 웹 검색 기능은 Ollama 서버에서 처리되므로 입력 내용이나 검색어가 외부로 전송됩니다. 대화 내용을 내 컴퓨터 안에만 두려면 내려받아 실행하는 로컬 모델을 고르세요.

---

[책 QR 문서 목록으로 돌아가기](README.md)

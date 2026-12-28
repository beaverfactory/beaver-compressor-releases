<h1 align="center">비버집 (BeaverZip)</h1>

<p align="center">광고 없이, 부담 없이. Mac에서 파일을 압축하는 가장 편한 방법을 찾습니다.</p>

<p align="center">
  <a href="https://github.com/beaverfactory/beaver-compressor-releases/releases/latest"><strong>최신 버전 다운로드</strong></a>
</p>

[![비버집 시연 영상 보기](./assets/BeaverZip-YouTube-thumbnail.jpg)](https://youtu.be/OfSCTC2vlK0)

[한국어 시연 영상 보기 · YouTube](https://youtu.be/OfSCTC2vlK0)

## 작은 불편에서 시작했습니다

아이맥에서 평소처럼 7z 파일을 열려다가 압축 프로그램이 파일을 인식하지 못한 일이 있었습니다. 파일 하나를 열기 위해 다시 다른 프로그램을 찾아야 했고, 광고와 불필요한 기능까지 마주치는 것이 번거로웠습니다.

그래서 비버팩토리는 직접 쓰고 싶은 압축 프로그램을 만들기로 했습니다. 파일을 끌어다 놓으면 바로 압축하거나 풀 수 있고, 필요한 파일만 꺼내거나 암호를 설정할 수 있는 도구. 비버집은 그런 작은 불편을 덜기 위해 만들었습니다.

## 비버집에서 할 수 있는 일

- ZIP, 7z 등 다양한 형식의 압축 및 해제
- 압축 파일의 내용 확인, 검색, 필요한 항목만 선택해 풀기
- 암호 압축, 분할 압축 및 무결성 검사
- Finder 끌어다 놓기와 우클릭 메뉴 연동
- 라이트·다크 모드, 작업 진행률과 완료 알림

별도 계정 가입이나 광고, 유료 구독 없이 사용할 수 있습니다. 파일은 Mac에서 직접 처리하며 외부 서버에 업로드하지 않습니다.

## 다운로드 및 설치

현재 버전은 **0.2.0**입니다. Apple Silicon Mac(M1 이상), macOS 15 이상을 대상으로 합니다.

1. [최신 릴리스](https://github.com/beaverfactory/beaver-compressor-releases/releases/latest)에서 DMG 설치 파일을 내려받습니다.
2. 함께 제공되는 SHA-256 파일로 다운로드 무결성을 확인합니다.
3. DMG를 열고 비버집을 응용 프로그램 폴더로 옮깁니다.

> 이 버전은 ad-hoc 서명으로 Apple 공증을 받지 않았습니다. 첫 실행이 차단될 수 있으므로 릴리스의 설치 안내와 파일 해시를 확인해 주세요.

## 지원 형식

| 구분 | 형식 |
| --- | --- |
| 압축·해제 | ZIP, 7z, TAR, TAR.GZ, TAR.BZ2, TAR.XZ |
| 해제 전용 | TAR.ZST, TAR.Z, GZ, BZ2, XZ, RAR, RAR5, LZH, CAB, ISO, CPIO |

ALZ, EGG, XAR, PKG는 지원하지 않습니다. 분할 RAR은 아직 검증되지 않았습니다.


## 문의 및 오류 제보

비버집을 사용하면서 불편한 점이나 개선 아이디어가 있다면 알려 주세요.

- 오류 제보 및 기능 제안: [GitHub Issues](https://github.com/beaverfactory/beaver-compressor-releases/issues)
- 이용 문의: [support@beaverfactory.kr](mailto:support@beaverfactory.kr)

공개 이슈에는 비밀번호, 개인 파일 또는 민감한 정보를 포함하지 말아 주세요.

---

비버집은 비버팩토리가 만드는 무료 Mac 압축 프로그램입니다.

이 저장소는 설치 파일과 릴리스 안내를 제공하는 배포 전용 공간입니다. 앱 자체 소스 코드는 공개하지 않으며, 함께 제공되는 오픈소스 압축 엔진의 라이선스 고지는 설치 파일에 포함되어 있습니다.

# CheatKey — Sulhee CheatKey

**CheatSheet is gone. CheatKey brings it back, and lets you click to run.**

Hold one key to view every app's shortcuts, customize your trigger key, and run any command with a click. English & Korean, built for modern macOS.

CheatSheet showed you every menu shortcut of the app in front of you when you held the Command key. It was discontinued and no longer works on recent macOS versions. CheatKey picks up where it left off — and adds what the original never had: you can **click a shortcut in the sheet to run it**.

Hold a modifier key, and a sheet appears with all the menu keyboard shortcuts of the app you're using. Release the key, and it's gone.

## Features

- **Hold to peek** — hold Command (or Control / Option, your choice) for half a second and the shortcut sheet appears; release to dismiss.
- **Click to execute** — click any item in the sheet and that menu command runs in the front app. The original only showed shortcuts; CheatKey also runs them.
- **Your trigger key** — Command, Option, or Control, with a hold duration you can set from 0.3 to 1.5 seconds.
- **English / Korean UI** — follows your system language, or switch manually in Settings.
- **Launch at login** — optional, off by default.
- **Private by design** — no accounts, no analytics, no network. CheatKey reads menus locally through the macOS Accessibility API and collects nothing.

## Screenshots

<p>
<img src="screenshots/CheatKey_Screenshot_1_Safari.png" width="32%">
<img src="screenshots/CheatKey_Screenshot_2_Finder.png" width="32%">
<img src="screenshots/CheatKey_Screenshot_3_Hover.png" width="32%">
</p>

*Shown with Korean macOS menus — CheatKey mirrors your app's own menu language and supports both EN/KO UI.*

## Requirements

- macOS 14 (Sonoma) or later
- Apple Silicon or Intel

## Install

1. Download `CheatKey-1.0.6.zip` from the [latest release](https://github.com/organist1004/sulhee-cheatkey/releases/latest) and unzip it.
2. Move `CheatKey.app` to your Applications folder and launch it.
3. CheatKey needs the Accessibility permission to read the front app's menus. On first launch it shows a short guide: open **System Settings → Privacy & Security → Accessibility** and turn on CheatKey. It starts working the moment the permission is granted — no restart needed.

Note: this release is signed with an Apple Developer ID and notarized by Apple, so it opens with a double-click — no warnings.

## Privacy

CheatKey collects no data at all. There is no server, no tracking, and no third-party code. See the [privacy policy](https://organist.kr/privacy-cheatkey.html).

## Donationware

CheatKey is free to use. If it saves you time, you can support its development with a voluntary PayPal donation — scan the QR code:

<img src="assets/paypal-qr.png" width="180" alt="PayPal donation QR">

The source code is not published.

---

## 한국어

**단종된 CheatSheet, 클릭 실행까지 더해 CheatKey로 돌아왔습니다.**

키 하나를 길게 눌러 현재 앱의 단축키를 한눈에 확인하세요. 트리거 키 변경, 영어·한국어 지원, 최신 macOS 대응.

Command 키를 길게 누르면 지금 쓰는 앱의 메뉴 단축키를 전부 보여 주던 CheatSheet가 단종됐고, 최근 macOS에서는 동작하지 않아요. CheatKey가 그 빈자리를 잇고, 원조에 없던 것 — **시트에서 항목을 클릭하면 그 명령이 바로 실행되는 기능** — 을 더했어요.

수정자 키를 길게 누르면 지금 앞 앱의 메뉴 단축키 시트가 뜨고, 키를 떼면 사라져요.

### 기능

- **길게 눌러 보기** — Command(또는 Control·Option 중 선택)를 0.5초 누르면 시트 표시, 떼면 닫힘
- **클릭 실행** — 시트의 항목을 클릭하면 앞 앱에서 그 메뉴 명령이 실행돼요 (원조는 보여 주기만 했어요)
- **트리거 키 선택** — Command·Option·Control 중 선택, 홀드 시간 0.3~1.5초 조절
- **영어/한국어 UI** — 시스템 언어를 따르고, 설정에서 직접 바꿀 수도 있어요
- **로그인 시 자동 실행** — 선택 사항, 기본값은 꺼짐
- **데이터 수집 없음** — 계정·분석·네트워크 전송이 전혀 없어요. 메뉴 읽기는 맥 안에서 접근성 API로만 이뤄져요

### 요구 사항

- macOS 14(Sonoma) 이상, Apple Silicon·Intel

### 설치

1. [최신 릴리스](https://github.com/organist1004/sulhee-cheatkey/releases/latest)에서 `CheatKey-1.0.6.zip`을 받아 압축을 풀어요.
2. `CheatKey.app`을 응용 프로그램 폴더로 옮기고 실행해요.
3. 앞 앱의 메뉴를 읽으려면 접근성 권한이 필요해요. 처음 실행하면 안내 창이 뜨니, **시스템 설정 → 개인정보 보호 및 보안 → 접근성**에서 CheatKey를 켜 주세요. 권한이 허용되는 즉시 재시작 없이 동작해요.

### 개인정보

CheatKey는 어떤 데이터도 수집하지 않아요. 서버도, 추적도, 외부 코드도 없어요. [개인정보처리방침](https://organist.kr/privacy-cheatkey-ko.html)

### 도네이션웨어

CheatKey는 무료로 쓸 수 있어요. 도움이 됐다면 PayPal QR 코드로 자발적 후원을 하실 수 있습니다.

<img src="assets/paypal-qr.png" width="180" alt="PayPal 후원 QR">

소스 코드는 공개하지 않아요.

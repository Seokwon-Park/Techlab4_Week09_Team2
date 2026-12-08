# Techlab4_Week09_Team2 — Lua 스크립팅, 헤더 툴, 게임 제작

> 크래프톤 정글 게임테크랩 4기 · 9주차 (2026-10-22 ~ 2026-10-30) · 2팀
> 8주차 엔진의 커밋 이력을 이어받았습니다. 이 저장소에는 8주차 커밋도 함께 들어 있습니다.

## 개요

엔진에 **Lua 스크립팅(sol2)**과 **헤더 툴(HitoriHeaderTool)**을 넣어 게임 코드를 C++ 밖에서 짤 수 있게 하고, 그 위에서 실제 게임을 만들었습니다.
시퀀서·카메라 연출·UI 에디터·사운드·독립 실행 패키징까지 갖춰 에디터 없이 돌아가는 게임을 만드는 것이 목표였습니다.

## 팀

`SeokwonPark`(박석원), `Sanghyeon Kim`, `LEE GIHYUN`, `이경호`

## 주요 기능

- Lua 스크립트(sol2), 핫 리로드, 에디터 안 스크립트 편집
- `HitoriHeaderTool`: `UCLASS` / `UFUNCTION` / `UENUM` 파싱으로 리플렉션 코드 생성
- 시퀀서, 레터박스, 페이드 인·아웃, 비네트, 카메라 셰이크, FOV 펀치
- UI 에디터와 `.widget` 파일, 독립 실행(Standalone) UI 렌더링
- 사운드 시스템, 레벨 이동, `GameInstance` 값
- Standalone 게임 패키징
- 게임: 스테이지 진행, 보스 등장 연출, 시작 시네마틱

## 내가 맡은 부분

- **스크립팅**: sol2·Lua 도입, Lua 바인딩, 핫 리로드, 스크립트 편집·생성
- **헤더 툴**: `HitoriHeaderTool` 추가, `UFUNCTION`·`UENUM` 지원
- **연출**: 시퀀서, 레터박스, 페이드, 비네트, 시네마틱, 시퀀스 제어 Lua 바인딩, PCM 카메라 효과 연결
- **UI·게임 흐름**: UI 에디터, Standalone UI 렌더링, `.widget` 생성, 레벨 이동, `GameInstance` 값
- **기타 엔진**: 사운드 시스템, 감마 보정, Standalone 패키징, 셰이더 컴파일 시간 문제, 저장·불러오기 문제
- **정리**: 엔진 정상화 작업(과제용 임시 코드 제거, 에디터에 있던 렌더 코드 정리), `EndPlay` 콜백 해제

## 구조

```mermaid
flowchart LR
    H["C++ 헤더<br/>UCLASS · UFUNCTION · UENUM"] -->|HitoriHeaderTool| Gen["*.generated<br/>리플렉션 코드"]
    Gen --> Eng[HitoriEngine]
    Eng -->|sol2 바인딩| Lua["Lua 스크립트<br/>(핫 리로드)"]
    Lua --> Game["게임 로직<br/>스테이지 · 연출"]
    Eng --> Seq["시퀀서 · 카메라 모디파이어"]
    Eng --> UI[".widget UI"]
    Eng --> Pkg["Standalone 패키징"]
```

## 빌드 및 실행

1. 서브모듈을 받습니다: `git submodule update --init --recursive`
2. `SlnGenerator.bat`으로 `Hitori.slnx`를 생성합니다.
3. Visual Studio 2022에서 `x64`로 빌드합니다. 독립 실행 게임은 `Package.bat`으로 패키징합니다.

## 저장소 이력

이전: [Week08](https://github.com/Seokwon-Park/Techlab4_Week08_Team7) · 다음: [Week10](https://github.com/Seokwon-Park/Techlab4_Week10_Team3)

---
publish: true
title: 모의해킹 보고서 - lab08
description: nmap으로 포트 스캐닝 후 웹 접속을 해보니 비밀번호가 있었고 개발자 도구에 author 정보가 있었다. xfreerdp3으로 rdp 원격 데스크탑으로 접속. unquaoted service path를 찾아 icacls로 권한 확인. msfvenom으로 페이로드를 만든 후 certutil로 다운해 서비스 재시작, 관리자 그룹에 사용자 들어감을 확인
created: 2026-10-22
modified: 2026-11-30T17:53:24.564Z
published: 2026-10-22
tags:
  - Windows
  - bruteforce
  - cewl
  - hydra
  - xfreerdp
  - unquoted
  - msfvenom
  - certutil
  - icacls
  - localgroup/add
date: 2026-10-22
lab: lab08
---

## 목차

1. [개요](#1-개요)
2. [총평](#2-총평)
3. [정보 수집 대상](#3-정보-수집-대상)
4. [진단결과 요약](#4-진단결과-요약)
5. [모의해킹 수행 내용](#5-모의해킹-수행-내용)
6. [취약점](#6-취약점)

## 1. 개요

본 보고서는 2026년 10월 22일에 진행된 lab08에 대한 모의 해킹 보고서이다.

## 2. 총평

이번 lab08 모의해킹에서는 웹 페이지에 사용자 계정과 비밀번호 노출로 인한 RDP 접속, 이름에 공백이 있고 따옴표로 감싸지 않은 서비스 실행 경로의 취약점의 연계로 Administrator 그룹에 일반 사용자 계정을 추가할 수 있었다. 이는 외부에서 시작된 침해가 서버 전체에 대한 통제권 확보로 확대될 수 있음을 보여준다.

보완을 위해 웹 페이지에 노출된 계정 정보들을 삭제하고 서비스 이름과 실행 경로를 `sc.exe config`로 수정을 해야 한다.

## 3. 정보 수집 대상

개인 실습 서버 lab08을 대상으로 취약점을 점검했다. 대상 서버 lab08의 IP는 자산 보호 차원에서 가려두었다.

## 4. 진단결과 요약

아래 표는 이번 모의해킹 과정에서 발견된 주요 취약점을 요약한 것이다. 각 취약점에 대한 자세한 설명 및 대응 방안은 본 보고서의 '취약점'섹션에서 확인할 수 있다.

| 취약점 이름 | 위험도 | 설명 | 대응방안 |
| :--- | :---: | :--- | :--- |
| 웹 페이지에 사용자 계정과 비밀번호 노출 | 최상 | 노출된 정보로 RDP 접속을 쉽게 성공 | 웹 페이지에 노출된 정보를 삭제 |
| 서비스 이름에 공백이 있고 따옴표로 감싸지 않은 서비스 실행 경로 | 최상 | Windiows가 공백을 기준으로 경로를 잘못 해석해서 다른 파일을 실행 | 서비스 이름 혹은 서비스 실행 경로를 sc.exe config로 수정 |

## 5. 모의해킹 수행 내용 

![[00. Setting/00. 첨부파일/Pasted image 20261109003258.png]]

포트 스캔을 해보니 `HTTP`, `RPC`, `SMB`, `netbios-ssn`, `RDP`, `5985` 총 6개 포트가 나왔다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003302.png]]

웹 페이지를 접속해보니 브루트 포스 공격에 대해 설명하고 있고 가장 많이 쓰이는 비밀번호가 `carolina`라고 강조 되어 있다. 굳이 사실도 아닌 내용을 끼워 넣어놓은 것이 수상하다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003306.png]]

개발자 도구를 열어보니 작자가 `minseok.kim`이라 명시되어 있다. 계정 이름이 `minseok.kim`이고 비밀번호가 `carolina`라고 유추할 수 있다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003310.png]]

![[00. Setting/00. 첨부파일/Pasted image 20261109003314.png]]

유추가 맞을지 `hydra`로 `RDP` 브루트 포스를 해본다. 혹시 비밀번호가 `carolina`가 아닐 수도 있음을 대비해 `cewl`로 웹 페이지의 단어 리스트를 모아 진행한다. 비밀번호가 `carolina`로 일치한다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003318.png]]

![[00. Setting/00. 첨부파일/Pasted image 20261109003321.png]]

원격 데스크탑으로 연결이 되었다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003325.png]]

`administrator` 계정은 잠겨 있다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003329.png]]

폴더 이름에 공백이 있는데 따옴표가 없는 경로가 있다. 취약점 공격이 가능하다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003332.png]]

![[00. Setting/00. 첨부파일/Pasted image 20261109003336.png]]

`msfvenom` 으로 `minseok.kim`을 `Administrator` 로컬 그룹에 추가하는 실행 파일을 만든다. 윈도우 서버로 옮기기 위해 칼리의 서버를 열어준다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003339.png]]

![[00. Setting/00. 첨부파일/Pasted image 20261109003343.png]]

칼리에서 만든 `diskpls.exe` 파일을 `minseok.kim`에게 쓰기 권한이 있는 폴더로 다운 받는다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003347.png]]

서비스를 다시 시작할 때 `minseok.kim` 폴더에 다운 받은 `diskpls.exe`를 실행하길 바랬는데, 로컬 그룹을 확인해보니 여전히 `minsoek.kim`이 안 보인다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003351.png]]

`Disk Management`에 쓰기 권한이 있다. 하위 폴더, 파일에도 동일 적용된다.

![[00. Setting/00. 첨부파일/Pasted image 20261109003354.png]]

직접 원본 파일에 덮어 씌우고 다시 실행해보자. 덮어쓰기가 안 될 땐 서비스를 멈추고 진행하기. 완료 후 `net localgroup Administrators`를 확인해보면 관리자 그룹에 `minsoek.kim`이 들어갔다.

\=> 관리자 권한 탈취 성공

## 6. 취약점

```
CVSS v4.0 점수: 10 / Critical
Macro vector: 000100
Exploitability: High
Complexity: High
Vulnerable system: High
Subsequent system: Medium
Exploitation: High
Security requirements: High
```

### 6.1 웹 페이지에 사용자 계정과 비밀번호 노출

  **6.1.1 설명**

- 웹 페이지 화면과 개발자 도구 페이지에 계정 이름과 비밀번호가 노출되어 있었다.
- RDP 접속을 쉽게 성공했다.

  **6.1.2 조치방법**

- 웹 페이지에 노출된 정보를 삭제한다.

### 6.2 서비스 이름에 공백이 있고 따옴표로 감싸지 않은 서비스 실행 경로

  **6.2.1 설명**

- 서비스 이름에 공백이 있고 (`Disk Pulse Enterprise`) 서비스 실행 경로에 따옴표가 없다.
- Windiows가 공백을 기준으로 경로를 잘못 해석해서 다른 파일을 실행한다.

  **6.2.2 조치방법**

- 서비스 이름 혹은 서비스 실행 경로를 `sc.exe config`로 수정한다.

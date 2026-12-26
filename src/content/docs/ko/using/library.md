---
title: 라이브러리
description: 책, 작가, 시리즈, 그리고 ABM이 그 상태를 추적하는 방식이에요.
---

**Library** 메뉴에는 **Books**, **Series**, **Authors** 세 목록이 있어요. **Add New**와 **Library Import**로 목록을 채워요. **Audible Library**와 **Conversions**는 각자 페이지에서 따로 다뤄요.

## 책

책은 하나씩 개요 줄, 포스터, 표의 한 행으로 보여요(보기 전환은 툴바에 있어요). 책에는 상태가 있어요:

- **Wanted**: 모니터링 중이고 아직 파일이 없어요. ABM이 검색해요.
- **Downloaded**: 디스크에 파일이 있어요.
- **Missing Files**: 다운로드는 했지만 파일이 ABM이 예상하는 자리에 더 이상 없어요.
- **Unmonitored**: ABM이 건드리지 않아요.

Books 필터에는 All, Downloaded, Monitored Only, Unmonitored, Missing, Missing Files, Wanted, Upgradable, Multiple Files가 있고, 컴퓨터와 휴대폰 모두에서 쓸 수 있어요. **Multiple Files**는 오디오 파일이 두 개 이상으로 나뉜 책을 보여줘요. 다른 개수로 거르려면 사용자 지정 필터에서 **Files**를 쓰세요.

책을 열면 상세 페이지가 나와요: 파일, 메타데이터, 기록, ABM이 측정한 품질, 그리고 Refresh & Scan과 편집 대화 상자(아래 참고) 같은 작업이 있어요. [사이드카 파일](/ko/using/sidecars/)을 보세요.

상세 페이지에서는 파일 하나(OPF, NFO, metadata.json), 오디오 태그, 표지 삽입, 또는 **Write All**도 쓸 수 있어요. 휴대폰에서는 Actions 시트의 **Write to folder and files**에 있어요.

Sonarr를 써 봤다면: 책은 에피소드, 시리즈는 시즌과 쇼를 합친 것, 작가는 둘을 묶는 방법이에요. 다른 점은 책 하나가 여러 시리즈에 속할 수 있다는 거예요. 하나를 골라야 할 땐 ABM이 대표 시리즈(순번이 가장 낮은 것)를 써요.

## 시리즈

**Library > Series**에는 모든 시리즈가 보유, Wanted, 파일 없음 개수와 함께 Overview나 Posters로 나와요. 시리즈 페이지에는 내가 갖고 있지 않은 책까지 포함한 전체 카탈로그가 보여요. All, In Library, Not in Library로 거를 수 있어요. **Add Remaining**이나 **Select to Add**로 빠진 책을 Wanted로 들여오고, **Refresh Series**로 카탈로그를 다시 받아 와요. **Monitor New Books**(All 또는 None)로 나중에 나오는 책을 Wanted로 추가할지 정해요. [시리즈 추적](/ko/using/series-tracking/)을 보세요.

## 작가

**Library > Authors**에는 작가가 Overview나 Posters로 나와요. 작가 페이지에는 그 작가의 카탈로그가 시리즈별로 묶여서 나오고, 시리즈마다 다운로드한 수와 전체 수, 그리고 작가의 품질 프로필, 장르, 평점도 보여요. **Refresh Catalog**로 다시 받아 오고, **Search Author**로 그 작가의 Wanted 책을 검색해요. **Monitor New Books**는 시리즈와 똑같이 동작하고, 작가는 None으로 시작해요.

라이브러리에 아직 책이 남아 있는 시리즈나 작가는 지울 수 없어요. 책부터 지우세요.

## 목록으로 돌아가기

책, 시리즈, 작가 페이지에서 뒤로 가면 **Books**, **Series**, **Authors**, **Audible Library**가 떠났던 자리로 돌아가고, 열었던 항목도 같은 위치에 있어요. 모든 보기와 휴대폰에서 똑같아요. 메뉴에서 연 목록이나 새로고침한 목록은 맨 위에서 시작해요.

Ctrl+H와 Ctrl+E는 어느 보기에서든 Books 목록의 맨 위와 맨 아래로 이동해요. `?`를 누르면 모든 키보드 단축키를 볼 수 있어요.

## 품질 프로필 상속

책의 품질 프로필은 이 순서로 정해져요: 책 자체의 지정값, 대표 시리즈, 대표 작가, 그리고 기본 프로필. [프로필](/ko/settings/profiles/)을 보세요.

## 편집 대화 상자

책의 편집 대화 상자는 메타데이터가 아니라 그 책에 대한 ABM 자체 설정을 바꿔요:

- **Monitored**
- **Quality Profile**(여러 개를 편집할 땐 No Change)
- 책 한 권이면 **Path**(다시 계산하는 버튼도 있어요), 여러 개를 선택했으면 **Root Folder**
- **Tags**
- **Audiobookshelf**: **Write All** 상자를 선택하면 아래 상자가 모두 선택돼서, 한 번 저장하면 Audiobookshelf가 읽는 파일을 전부 써요
- **Write to Directories**: cover.jpg, desc.txt, reader.txt, OPF, NFO, metadata.json. OPF와 NFO의 이름은 책의 첫 오디오 파일을 따라가요(예: `Dune.opf`). 오디오가 없으면 책 이름을 따라가요
- **Write to Audio Files**: **Write audio tags**와 **Embed cover art**(표지를 오디오 파일에 써요)

시리즈와 작가에서도 같은 대화 상자가 열리고, 거기 속한 책 하나하나에 적용돼요. 쓰기 옵션은 저장할 때 실행돼요. 책마다 폴더 파일을 먼저 쓰고, 그다음 태그, 마지막으로 표지 삽입을 해요. 책에 쓸 내용이 없는 파일(설명, 내레이터, 표지가 없는 경우)은 건너뛰고 오류로 치지 않아요. 책 한 권이나 여러 권을 선택했을 때는 저장할 때 경고로 보여요. 시리즈나 저자일 때는 조용히 건너뛰어요. 시리즈나 저자일 때는 건너뛰었거나 실패한 파일 쓰기가 작업 로그에 모두 나와요.

## 태그

책, 작가, 시리즈에 태그를 붙일 수 있어요. 태그로 인덱서, 알림, 가져오기 목록, 프로필을 조정하고, 캘린더 피드를 걸러요. [태그](/ko/settings/tags/)를 보세요.

## 선택

줄을 선택하면 여러 개를 한꺼번에 처리할 수 있어요: 모니터링, 검색, 태그, 이름 바꾸기, 삭제. Organize는 모든 이동과 이름 변경을 먼저 미리보기로 보여 줘요. [Book Naming](/ko/settings/media-management/#book-naming)을 보세요. 휴대폰에서는 [휴대폰에서 쓰기](/ko/phone/)를 보세요. Library 작업은 결과를 페이지에 한 줄로 보여 줘요. 책 삭제는 작업으로 실행되고, 실제로 몇 권을 지웠는지를 포함한 결과가 [알림](/ko/system/notifications/)에 기록돼요. Library Import 세션에서 폴더 삭제가 거부되거나 실패하면 이유를 페이지에 한 줄로 보여 주고 [알림](/ko/system/notifications/)에도 기록돼요.

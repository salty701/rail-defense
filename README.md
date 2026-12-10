# 레일 디펜스 (Rail Defense) — 임시 제목

**낮에 쌓고, 밤을 버텨라.** 성벽 위를 도는 열차로 성을 지키는 디펜스 로그라이크.
A train-defense roguelike: build by day, survive the night. Your armed train circles the top of the castle wall.

개발 중인 시험판입니다 (Aveo games). In development.

![제목 화면](screenshots/01_title.png)

## 어떤 게임인가 / What it is

- **밤**: 괴물이 사방에서 성벽으로 몰려온다. 손잡이 하나로 열차를 시계/반시계 방향으로 몰아, 필요한 쪽으로 무기를 데려간다.
  At night monsters come from every side. One lever drives the train clockwise or counter-clockwise to bring your weapons where they are needed.
- **낮**: 열차 칸에 카드를 꽂아 편성하고, 자원 건물을 짓고, 성벽을 넓힌다.
  By day you arrange weapon cards on the train, build resource buildings and expand the wall.
- **조합**: 옆 칸끼리 효과를 주고받는다(탄약·망원·기름+화염 등). 부품카드와 머리·꼬리 기관카드로 열차를 바꿔 나간다.
  Neighbouring cars affect each other; part cards and engine cards reshape the train.
- 30번째 밤을 넘기면 클리어. Survive 30 nights to win.

| 밤 전투 | 열차 편성 |
|---|---|
| ![밤 전투](screenshots/02_night_battle.png) | ![열차 편성](screenshots/03_train_setup.png) |

| 밤 보상 | 낮: 건설 |
|---|---|
| ![보상](screenshots/04_reward.png) | ![건설](screenshots/05_day_build.png) |

![다 넓힌 성의 밤](screenshots/06_big_castle_night.png)

## 만든 방법 / Tech

- Godot 4.7 (GDScript). 화면의 모든 그림은 이미지 파일 없이 코드로 그린다. 나중에 AI로 만든 도트 그림으로 바꿀 예정이다.
  Godot 4.7. Everything on screen is drawn in code for now; AI-generated pixel art will replace it later.
- 640×360으로 그려 정수배로 키운다. Rendered at 640×360 and scaled by whole numbers.
- 스팀 출시를 목표로 하고, 그 뒤 모바일을 생각하고 있다. Targeting Steam first, mobile later.

이 저장소는 소개용이다. 게임 코드는 공개하지 않는다.
This repository is a showcase. The game source is not public.

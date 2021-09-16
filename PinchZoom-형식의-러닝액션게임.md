# 코드 설명서
> 실제 실행화면 MP4로 남김.
## Background
- 구체형 Mesh가 회전하도록 해서 스크롤 형식의 맵 구현
- Background image는 외주

## Obstacle
- 4가지 종류의 장애물로 구성됨. 모든 Random생성 형태로 구성되어 있음.
-> 투명 낙하 장애물
-> 투명 전진형 장애물
-> 낙하 장애물
-> 투명 전진형 장애물

## TouchFlat
- 사용자의 PinchZoom 을 인식하는 대표공간
-> 이 외에도 어떤 공간이던 PinchZoom 이 Input 된다면 인식되도록 조정함

## SizeBar
- 유저가 현재 캐릭터의 크기를 가늠할 수 있는 사이즈바를 구성
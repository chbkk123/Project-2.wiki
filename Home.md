# Boring Tetris
Tetris made with pygame

![](http://postfiles14.naver.net/MjAxNzA2MTFfMTEy/MDAxNDk3MTc0ODY4MzM3.EBXP_7YmC6960HLE69e75aIqG9RfuupGpvBtteBOsmog.nPiIGDex5dCrteibrL8LBaRISwnO-Mct4MBpXSaRGqAg.GIF.chbkk123/playthrough1.gif?type=w3)
![](http://postfiles2.naver.net/MjAxNzA2MTFfNTAg/MDAxNDk3MTc0ODY5MDUz.P_HTHtvUOJOkphxrM9KZqrLLSHCz7Twk0_ZucAkoaZAg.KyTNzbO2jBCOwRuciUAIaZcaXrGf4qsxuQ1mXvQXBWMg.GIF.chbkk123/playthrough3.gif?type=w3)

[실행 영상](https://youtu.be/ZzF_0WL0gog)

## 동작
* 시작 화면
* 블럭 무작위 생성
* 화면
* 레벨
* 블럭 이동/회전 제한
* 블럭 저장(홀드)
* 일시 정지
* 꼭대기에 도달하면 게임 오버
* 배경음악 / 효과음

## 동작하지 않는 것
 저장한 블럭이 없는 상태로 처음 블럭을 저장할때 무작위하게 오류가 발생해 게임이 중단됩니다. 오류 발생 코드를 되짚어가니 처음 블럭을 저장할때 fallingPiece를 savedPiece에 저장하고 fallingPiece를 None으로 만드는데, 그 후 프로그램이 fallingPiece의 현재 위치를 읽는 코드를 먼저 실행하면 오류가 발생해 게임이 중단되는데, fallingPiece가 None이여서 다음 Piece를 가져오는 코드가 먼저 실행된다면 오류가 발생하지 않습니다. 이 부분을 어떻게 수정해야 할지 몰라서 수정하지 못했습니다.

## 추가하고 싶은 것
* T 스핀
* 하이스코어
* 레벨에 따른 배경음 전환

## 스크린샷

## 시작 화면
![](http://postfiles16.naver.net/MjAxNzA2MTFfODgg/MDAxNDk3MTc0ODY3MTM0.qjOj004Ex0nZ0EyN04eZpYFexiYEfJq6G1WuHyffFFcg.mYaoM4NOWs6HANY-XWDsDuR23dt8SYPn3bfYwG7Eimog.PNG.chbkk123/%EC%BA%A1%EC%B2%98.PNG?type=w3)
## 블럭 무작위 생성
 7개의 테트리미노중 하나를 무작위로 생성하고, 그 색을 BLUE, GREEN, RED, YELLOW 중 하나를 무작위로 선택해서 새 블럭을 생성합니다.
<pre><code>COLORS      = (     BLUE,      GREEN,      RED,      YELLOW) </code></pre>

<pre><code>PIECES = {'S': S_SHAPE_TEMPLATE,
          'Z': Z_SHAPE_TEMPLATE,
          'J': J_SHAPE_TEMPLATE,
          'L': L_SHAPE_TEMPLATE,
          'I': I_SHAPE_TEMPLATE,
          'O': O_SHAPE_TEMPLATE,
          'T': T_SHAPE_TEMPLATE}</code></pre>

<pre><code>def getNewPiece():
    shape = random.choice(list(PIECES.keys()))
    newPiece = {'shape': shape,
                'rotation': random.randint(0, len(PIECES[shape]) - 1),
                'x': int(BOARDWIDTH / 2) - int(TEMPLATEWIDTH / 2),
                'y': -2,
                'color': random.randint(0, len(COLORS)-1)}</code></pre>

## 화면
![](http://postfiles10.naver.net/MjAxNzA2MTFfMjgw/MDAxNDk3MTg2MjkxMDE3.XL0WgSihYfDgXCaCbPADsehh3VIQk_dmUiaToNlAnOYg.w_POdAodc1LvNgHaFt3bvW68ee_PxJ_kAs-8WOY9aVIg.PNG.chbkk123/%EC%BA%A1%EC%B2%985.PNG?type=w3)

### 점수
* 현재 점수를 우측 상단에 표기합니다.
### 레벨
* 현재 레벨을 우측 상단, 점수 아래에 표기합니다.
### 안내 문구
* `Press P to pause` 라는 문구로 게임을 일시정지하기 위한 키를 알려줍니다.
### 다음 블록
* 다음에 떨어질 블록을 좌측 상단에 표기합니다.
### 저장된 블록(홀드)
* 홀드에 저장된 블록을 좌측 상단, 다음 블록 아래에 표기합니다.
* 저장된 블록이 없다면 블록은 표기되지 않습니다.
* S를 눌러서 블록을 홀드에 저장할 수 있습니다.
### Tetris!
 테트리스 게임에서 한번에 4줄을 지우는 것을 테트리스라고 부릅니다. 그래서 테트리스를 성공한 경우 화면 상단에 테`Tetris!`라는 축하 문구를 띄웁니다


## 레벨
 현재 점수에 따라서 게임 레벨이 정해지고, 그 레벨에 따라서 블럭이 떨어지는 속도가 정해집니다. 점수 150점마다 레벨이 1씩 올라가게 됩니다.
<pre><code>level, fallFreq = calculateLevelAndFallFreq(score)</code></pre>

<pre><code>def calculateLevelAndFallFreq(score):
    level = int(score / 150) + 1
    fallFreq = 0.27 - (level * 0.02)
    return level, fallFreq </code></pre>


## 블럭 이동/회전 제한
 블럭이 게임판의 좌/우 벽에 도달하면 벽을 넘어서 이동하거나 벽을 뚫고 회전할 수 없도록 제한합니다.
<pre><code>                if (event.key == K_LEFT) and isValidPosition(board, fallingPiece, adjX=-1):
                    fallingPiece['x'] -= 1
                    movingLeft = True
                    movingRight = False
                    lastMoveSidewaysTime = time.time()
                elif (event.key == K_RIGHT) and isValidPosition(board, fallingPiece, adjX=1):
                    fallingPiece['x'] += 1
                    movingRight = True
                    movingLeft = False
                    lastMoveSidewaysTime = time.time()

                elif (event.key == K_UP):
                    fallingPiece['rotation'] = (fallingPiece['rotation'] + 1) % len(PIECES[fallingPiece['shape']])
                    if not isValidPosition(board, fallingPiece):
                        fallingPiece['rotation'] = (fallingPiece['rotation'] - 1) % len(PIECES[fallingPiece['shape']])
                    effect = pygame.mixer.Sound('Sound/swap.wav')
                    effect.set_volume(.3)
                    effect.play()code></pre>

<pre><code>def isValidPosition(board, piece, adjX=0, adjY=0):
    for x in range(TEMPLATEWIDTH):
        for y in range(TEMPLATEHEIGHT):
            isAboveBoard = y + piece['y'] + adjY < 0
            if isAboveBoard or PIECES[piece['shape']][piece['rotation']][y][x] == BLANK:
                continue
            if not isOnBoard(x + piece['x'] + adjX, y + piece['y'] + adjY):
                return False
            if board[x + piece['x'] + adjX][y + piece['y'] + adjY] != BLANK:
                return False
    return True</code></pre>


## 블럭 저장(홀드)
 S키를 누르면, 현재 떨어지는 블록을 빼내서 홀드에 저장합니다. 홀드가 비어있을때 처음으로 저장하면 떨어지는 블록이 저장되고 다음 블록이 떨어지게 되지만, 그 이후 홀드에 블록에 저장되어있을때 S를 누르면, 현재 떨어지는 블록과 홀드에 저장된 블록을 서로 맞바꿉니다.

 단, 한 번 블럭을 홀드에 저장하면, 맞바뀌어 새로 떨어지는 블록이 쌓이고 다음 블록으로 넘어가기 전까지 다시 홀드에 블록을 저장할 수 없습니다.
<pre><code>savedPiece = None
    tempPiece = None
    saveOnce = False</code></pre>

<pre><code>                elif event.key == K_s:
                    if saveOnce == False:
                        effect = pygame.mixer.Sound('Sound/save.wav')
                        effect.set_volume(.3)
                        effect.play()
                    else:
                        effect = pygame.mixer.Sound('Sound/aldsave.wav')
                        effect.set_volume(.3)
                        effect.play()
                    if savedPiece == None and saveOnce == False:
                        savedPiece = fallingPiece
                        fallingPiece = None
                        saveOnce = True
                        break
                    elif savedPiece != None and saveOnce == False:
                        tempPiece = savedPiece
                        savedPiece = fallingPiece
                        fallingPiece = tempPiece
                        saveOnce = True
                        tempPiece = None
                        fallingPiece['y'] = -2
                        fallingPiece['x'] = int(BOARDWIDTH / 2) - int(TEMPLATEWIDTH / 2)
                        level, fallFreq = calculateLevelAndFallFreq(score)
                        break</code></pre>

## 일시 정지
 게임 도중 P를 누르면, 게임을 일시정지합니다. 이때 재생되고있던 배경음악이 멈춥니다. 일시정지 중 아무 자판이나 누르면 게임이 다시 재개되고 배경음악이 처음부터 재생됩니다.
<pre><code>                elif event.key == K_p:        
                    showTextScreen('Paused')  
                    pygame.mixer.music.load('Music/game.mid') 
                    pygame.mixer.music.play(-1,0.0)</code></pre>

<pre><code>def showTextScreen(text):
    if text == 'Paused':
        pygame.mixer.music.stop()
        effect = pygame.mixer.Sound('Sound/pause.wav')
        effect.set_volume(.3)
        effect.play()
    
    titleSurf, titleRect = makeTextObjs(text, BIGFONT, TEXTSHADOWCOLOR)
    titleRect.center = (int(WINDOWWIDTH / 2), int(WINDOWHEIGHT / 2))
    DISPLAYSURF.blit(titleSurf, titleRect)

    titleSurf, titleRect = makeTextObjs(text, BIGFONT, TEXTCOLOR)
    titleRect.center = (int(WINDOWWIDTH / 2) - 3, int(WINDOWHEIGHT / 2) - 3)
    DISPLAYSURF.blit(titleSurf, titleRect)

    pressKeySurf, pressKeyRect = makeTextObjs('Press a key to play.', BASICFONT, TEXTCOLOR)
    pressKeyRect.center = (int(WINDOWWIDTH / 2), int(WINDOWHEIGHT / 2) + 100)
    DISPLAYSURF.blit(pressKeySurf, pressKeyRect)

    while checkForKeyPress() == None:
        pygame.display.update()
        FPSCLOCK.tick()
</code></pre>

## 꼭대기에 도달하면 게임 오버
 블럭이 쌓이다가 보드의 꼭대기에 도달하면, 게임이 끝나고 게임 오버 되었다는 메세지를 띄워줍니다. 이때 아무 자판이나 누르면 게임을 재개합니다.
<pre><code>    while True:

        runGame()
        pygame.mixer.music.stop() 
        pygame.mixer.music.load('Music/gameover.mp3') 
        pygame.mixer.music.play(1,0.0) 
        showTextScreen('Game Over')</code></pre>
<pre><code>def runGame():
    ...
    ...
    while True: #게임이 실행됨
        if fallingPiece == None: 
            fallingPiece = nextPiece
            nextPiece = getNewPiece()
            lastFallTime = time.time()# 떨어지는 블럭이 없으면 다음 블럭을 떨어뜨리고 다음 블럭을 생성

            if not isValidPosition(board, fallingPiece): #블럭이 보드를 벗어나면 게임을 종료 
                return
    ...
    ...</code></pre>

## 배경음악 / 효과음
 타이틀 화면, 게임 진행 중, 게임 오버 시 재생되는 3개의 배경 음악과 블럭 회전, 블럭 쌓음, 블럭 저장, 블럭 저장 실패, 일시 정지, 1줄 지움, 2줄 지움, 3줄 지움, 4줄 지움의 각각의 상황에 따라 재생되는 9개의 효과음이 포함되어 있습니다.

### 배경음
<pre><code>pygame.mixer.music.load('Music/title.mid') </code></pre>
<pre><code>pygame.mixer.music.load('Music/game.mid')</code></pre>
<pre><code>pygame.mixer.music.load('Music/gameover.mp3') </code></pre>


### 효과음
 블럭 회전
<pre><code>efeffect = pygame.mixer.Sound('Sound/swap.wav')
effect.set_volume(.3)
effect.play()code></pre>
 블럭 쌓음
<pre><code>effect = pygame.mixer.Sound('Sound/down.wav')
effect.set_volume(.3)
effect.play()</code></pre>
 블럭 저장
<pre><code>effect = pygame.mixer.Sound('Sound/save.wav')
effect.set_volume(.3)
effect.play()</code></pre>
 블럭 저장 실패
<pre><code>effect = pygame.mixer.Sound('Sound/aldsave.wav')
effect.set_volume(.3)
effect.play()</code></pre>
 일시정지
<pre><code>effect = pygame.mixer.Sound('Sound/pause.wav')
effect.set_volume(.3)
effect.play()</code></pre>
 1줄 지움
<pre><code>effect = effect = pygame.mixer.Sound('Sound/1line.wav')
effect.set_volume(.3)
effect.play()</code></pre>
 2줄 지움
<pre><code>effect = pygame.mixer.Sound('Sound/2line.wav')
 effect.set_volume(.3)
effect.play()</code></pre>
 3줄 지움
<pre><code>effect = pygame.mixer.Sound('Sound/3line.wav')
effect.set_volume(.3)
effect.play()</code></pre>
 4줄 지움(테트리스)
<pre><code>effect = pygame.mixer.Sound('Sound/tetris.wav')
effect.set_volume(.3)
effect.play()</code></pre>


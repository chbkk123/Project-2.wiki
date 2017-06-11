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
![](http://postfiles2.naver.net/MjAxNzA2MTFfMjYx/MDAxNDk3MTc0ODY3NDM1.GOrFccTGAEG_AWRxLY6IbK1JrhM6OS0ZrPDc6ZteymUg.PWN8Act0MouTOvwSO2Mky1EMSqkkf6VeHoMa5oXE1-8g.PNG.chbkk123/%EC%BA%A1%EC%B2%982.PNG?type=w3)

## 레벨
 현재 점수에 따라서 게임 레벨이 정해지고, 그 레벨에 따라서 블럭이 떨어지는 속도가 정해집니다. 점수 150점마다 레벨이 1씩 올라가게 됩니다.
<pre><code>level, fallFreq = calculateLevelAndFallFreq(score)</code></pre>

<pre><code>def calculateLevelAndFallFreq(score):
    level = int(score / 150) + 1
    fallFreq = 0.27 - (level * 0.02)
    return level, fallFreq </code></pre>


## 블럭 이동/회전 제한
 블럭이 게임판의 좌/우 벽에 도달하면 벽을 넘어서 이동하거나 벽을 뚫고 회전할 수 없도록 제한합니다.
<pre><code>if (event.key == K_LEFT) and isValidPosition(board, fallingPiece, adjX=-1):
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
                effect.play()</code></pre>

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

## 일시 정지

## 꼭대기에 도달하면 게임 오버

## 배경음악 / 효과음
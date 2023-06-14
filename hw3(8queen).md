# 習題 3 -- 請選擇下列的任一個搜尋問題實作
八皇后問題:部分code參考自chatgpt並加以修改
八皇后問題是一個經典的問題，要求在一個8x8的棋盤上放置8個皇后，使得它們彼此之間無法互相攻擊，即任意兩個皇后都不在同一行、同一列或同一對角線上。可以使用搜索算法來解決這個問題，以下是一種基於回溯法的解決方案。

算法步驟：

定義一個大小為8x8的棋盤，用一個二維數組表示。初始化所有位置為0，表示空位置。

從第一行開始，逐行放置皇后。

對於當前行，嘗試將皇后放置在該行的每一個位置上。

檢查當前位置是否滿足皇后不被攻擊的條件，即不與已放置的皇后在同一列、同一對角線上。

如果滿足條件，則將皇后放置在當前位置，並標記該位置為1。

遞歸調用自身，處理下一行。

如果下一行返回的結果為真，則返回真，表示找到了解決方案。

如果下一行返回的結果為假，則回溯到上一行，嘗試放置當前行的下一個位置上的皇后。

如果當前行的所有位置都嘗試過仍然無法找到解決方案，則返回假。
# CODE:
```py
def is_safe(board, row, col):

    for i in range(row):
        if board[i][col] == 1:
            return False

    i = row
    j = col
    while i >= 0 and j >= 0:
        if board[i][j] == 1:
            return False
        i -= 1
        j -= 1

    i = row
    j = col
    while i >= 0 and j < 8:
        if board[i][j] == 1:
            return False
        i -= 1
        j += 1

    return True

def solve_queens(board, row):
    if row == 8:
        return True

    for col in range(8):
        if is_safe(board, row, col):
            board[row][col] = 1
            if solve_queens(board, row + 1):
                return True

            board[row][col] = 0

    return False


def print_board(board):
    for i in range(8):
        for j in range(8):
            print(board[i][j], end=' ')
        print()

board = [[0] * 8 for _ in range(8)]

if solve_queens(board, 0):
    print_board(board)
else:
    print("找不到解決方案")
```
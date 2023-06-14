# 習題 3 -- 請選擇下列的任一個搜尋問題實作
八皇后問題:部分code參考自chatgpt並加以修改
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
# suduoku-solver
this is my first project 
def print_board(board):
    """Display the Sudoku board"""
    print("\n" + "="*25)
    for i in range(9):
        if i % 3 == 0 and i != 0:
            print("- - - - - - - - - - - -")
        
        for j in range(9):
            if j % 3 == 0 and j != 0:
                print(" | ", end="")
            
            if j == 8:
                print(board[i][j])
            else:
                print(str(board[i][j]) + " ", end="")
    print("="*25 + "\n")


def find_empty(board):
    """Find an empty cell (0)"""
    for i in range(9):
        for j in range(9):
            if board[i][j] == 0:
                return (i, j)
    return None


def is_valid(board, num, pos):
    """Check if number placement is valid"""
    row, col = pos
    
    # Check row
    for j in range(9):
        if board[row][j] == num and col != j:
            return False
    
    # Check column
    for i in range(9):
        if board[i][col] == num and row != i:
            return False
    
    # Check 3x3 box
    box_row = (row // 3) * 3
    box_col = (col // 3) * 3
    
    for i in range(box_row, box_row + 3):
        for j in range(box_col, box_col + 3):
            if board[i][j] == num and (i, j) != pos:
                return False
    
    return True


def solve(board):
    """Solve Sudoku using backtracking algorithm"""
    empty = find_empty(board)
    
    if not empty:
        return True  # Puzzle solved!
    
    row, col = empty
    
    for num in range(1, 10):
        if is_valid(board, num, (row, col)):
            board[row][col] = num
            
            if solve(board):
                return True
            
            board[row][col] = 0  # Backtrack
    
    return False


def count_solutions(board, count=[0]):
    """Count total number of solutions (for validation)"""
    empty = find_empty(board)
    
    if not empty:
        count[0] += 1
        return
    
    row, col = empty
    
    for num in range(1, 10):
        if is_valid(board, num, (row, col)):
            board[row][col] = num
            count_solutions(board, count)
            board[row][col] = 0
    
    return count[0]


def get_user_puzzle():
    """Get puzzle input from user"""
    print("Enter your Sudoku puzzle (use 0 for empty cells):")
    print("Enter 9 numbers per row, separated by spaces\n")
    
    board = []
    for i in range(9):
        while True:
            try:
                row = input(f"Row {i+1}: ").strip().split()
                if len(row) != 9:
                    print("Please enter exactly 9 numbers!")
                    continue
                row = [int(num) for num in row]
                if all(0 <= num <= 9 for num in row):
                    board.append(row)
                    break
                else:
                    print("Numbers must be between 0 and 9!")
            except ValueError:
                print("Invalid input! Please enter numbers only.")
    
    return board


# Example puzzles for testing
easy_puzzle = [
    [5, 3, 0, 0, 7, 0, 0, 0, 0],
    [6, 0, 0, 1, 9, 5, 0, 0, 0],
    [0, 9, 8, 0, 0, 0, 0, 6, 0],
    [8, 0, 0, 0, 6, 0, 0, 0, 3],
    [4, 0, 0, 8, 0, 3, 0, 0, 1],
    [7, 0, 0, 0, 2, 0, 0, 0, 6],
    [0, 6, 0, 0, 0, 0, 2, 8, 0],
    [0, 0, 0, 4, 1, 9, 0, 0, 5],
    [0, 0, 0, 0, 8, 0, 0, 7, 9]
]

hard_puzzle = [
    [0, 0, 0, 6, 0, 0, 4, 0, 0],
    [7, 0, 0, 0, 0, 3, 6, 0, 0],
    [0, 0, 0, 0, 9, 1, 0, 8, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 5, 0, 1, 8, 0, 0, 0, 3],
    [0, 0, 0, 3, 0, 6, 0, 4, 5],
    [0, 4, 0, 2, 0, 0, 0, 6, 0],
    [9, 0, 3, 0, 0, 0, 0, 0, 0],
    [0, 2, 0, 0, 0, 0, 1, 0, 0]
]


if __name__ == "__main__":
    print("╔═══════════════════════════════════╗")
    print("║   AI SUDOKU SOLVER (Instant)      ║")
    print("╚═══════════════════════════════════╝")
    
    # Choose input method
    print("\n1. Solve Easy Puzzle (Pre-loaded)")
    print("2. Solve Hard Puzzle (Pre-loaded)")
    print("3. Enter Custom Puzzle")
    
    choice = input("\nEnter your choice (1-3): ").strip()
    
    if choice == "1":
        puzzle = [row[:] for row in easy_puzzle]
        difficulty = "EASY"
    elif choice == "2":
        puzzle = [row[:] for row in hard_puzzle]
        difficulty = "HARD"
    elif choice == "3":
        puzzle = get_user_puzzle()
        difficulty = "CUSTOM"
    else:
        print("Invalid choice! Using easy puzzle.")
        puzzle = [row[:] for row in easy_puzzle]
        difficulty = "EASY"
    
    print(f"\n🎯 Original {difficulty} Puzzle:")
    print_board(puzzle)
    
    print("🤖 AI is solving...")
    
    import time
    start_time = time.time()
    
    if solve(puzzle):
        end_time = time.time()
        print(f"✅ Solved in {end_time - start_time:.4f} seconds!")
        print(f"\n🎉 Solution:")
        print_board(puzzle)
    else:
        print("❌ No solution exists for this puzzle!")

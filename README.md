# Tic-Tac-Toe-Game
# The game who played with Human vs AI and Human vs Human. It is developed with python tkinter, messagebox and random.

import tkinter as tk
from tkinter import messagebox
import random

class TicTacToeAI:
    def __init__(self, difficulty="Hard"):
        self.human = 'X'
        self.ai = 'O'
        self.difficulty = difficulty

    def is_winner(self, board, player):
        combos = [(0,1,2),(3,4,5),(6,7,8),
                  (0,3,6),(1,4,7),(2,5,8),
                  (0,4,8),(2,4,6)]
        return any(all(board[i] == player for i in combo) for combo in combos)

    def is_full(self, board):
        return all(cell != " " for cell in board)

    def get_available_moves(self, board):
        return [i for i, cell in enumerate(board) if cell == " "]

    def minimax(self, board, depth, is_maximizing):
        if self.is_winner(board, self.ai):
            return 10 - depth
        if self.is_winner(board, self.human):
            return depth - 10
        if self.is_full(board):
            return 0

        if is_maximizing:
            best_score = -float('inf')
            for move in self.get_available_moves(board):
                board[move] = self.ai
                score = self.minimax(board, depth + 1, False)
                board[move] = " "
                best_score = max(best_score, score)
            return best_score
        else:
            best_score = float('inf')
            for move in self.get_available_moves(board):
                board[move] = self.human
                score = self.minimax(board, depth + 1, True)
                board[move] = " "
                best_score = min(best_score, score)
            return best_score

    def best_move(self, board):
        if self.difficulty == "Easy":
            return random.choice(self.get_available_moves(board))
        elif self.difficulty == "Medium" and random.random() < 0.5:
            return random.choice(self.get_available_moves(board))

        best_score = -float('inf')
        move = None
        for i in self.get_available_moves(board):
            board[i] = self.ai
            score = self.minimax(board, 0, False)
            board[i] = " "
            if score > best_score:
                best_score = score
                move = i
        return move

class TicTacToeGame:
    def __init__(self, root):
        self.root = root
        self.root.title("🎮 Tic Tac Toe")
        self.root.attributes("-fullscreen", True)
        self.root.configure(bg="#ACB6E5")

        self.current_player = 'X'
        self.vs_ai = True
        self.difficulty = "Hard"
        self.ai_player = TicTacToeAI(self.difficulty)
        self.board = [" "] * 9
        self.buttons = []

        self.create_ui()

    def create_ui(self):
        self.bg_canvas = tk.Canvas(self.root, width=self.root.winfo_screenwidth(),
                                   height=self.root.winfo_screenheight(), highlightthickness=0)
        self.bg_canvas.pack(fill="both", expand=True)
        self.create_gradient("#74ebd5", "#ACB6E5")

        title = tk.Label(self.root, text="✨ Tic Tac Toe ✨", font=("Comic Sans MS", 36, "bold"),
                         bg="#ACB6E5", fg="#333")
        self.bg_canvas.create_window(self.root.winfo_screenwidth()//2, 60, window=title)

        settings_frame = tk.Frame(self.root, bg="#ACB6E5")
        self.bg_canvas.create_window(self.root.winfo_screenwidth()//2, 150, window=settings_frame)

        tk.Label(settings_frame, text="🎮 Mode:", bg="#ACB6E5", font=("Helvetica", 14, "bold")).pack(side="left", padx=5)
        self.mode_var = tk.StringVar(value="AI")
        tk.Radiobutton(settings_frame, text="Human vs AI", variable=self.mode_var, value="AI",
                       command=self.change_mode, bg="#ACB6E5", font=("Helvetica", 12)).pack(side="left", padx=10)
        tk.Radiobutton(settings_frame, text="Human vs Human", variable=self.mode_var, value="Human",
                       command=self.change_mode, bg="#ACB6E5", font=("Helvetica", 12)).pack(side="left", padx=10)

        tk.Label(settings_frame, text="🧠 Difficulty:", bg="#ACB6E5", font=("Helvetica", 14, "bold")).pack(side="left", padx=20)
        self.diff_var = tk.StringVar(value="Hard")
        for level in ["Easy", "Medium", "Hard"]:
            tk.Radiobutton(settings_frame, text=level, variable=self.diff_var, value=level,
                           command=self.set_difficulty, bg="#ACB6E5", font=("Helvetica", 12)).pack(side="left", padx=5)

        board_frame = tk.Frame(self.root, bg="#ACB6E5")
        self.bg_canvas.create_window(self.root.winfo_screenwidth()//2,
                                     self.root.winfo_screenheight()//2, window=board_frame)

        for i in range(9):
            btn = tk.Button(board_frame, text=" ", font=("Comic Sans MS", 26, "bold"),
                            width=5, height=2, bg="#E0E0E0", activebackground="#BBDEFB",
                            relief="ridge", borderwidth=4, command=lambda i=i: self.on_click(i))
            btn.grid(row=i//3, column=i%3, padx=10, pady=10)
            self.buttons.append(btn)

        control_frame = tk.Frame(self.root, bg="#ACB6E5")
        self.bg_canvas.create_window(self.root.winfo_screenwidth()//2,
                                     self.root.winfo_screenheight() - 100, window=control_frame)

        tk.Button(control_frame, text="🔁 Restart", width=12, font=("Helvetica", 14, "bold"),
                  bg="#4CAF50", fg="white", command=self.restart_game, relief="ridge", borderwidth=3).pack(side="left", padx=20)
        tk.Button(control_frame, text="❌ Quit", width=12, font=("Helvetica", 14, "bold"),
                  bg="#f44336", fg="white", command=self.quit_game, relief="ridge", borderwidth=3).pack(side="left", padx=20)

    def create_gradient(self, color1, color2):
        width = self.root.winfo_screenwidth()
        height = self.root.winfo_screenheight()
        for i in range(height):
            ratio = i / height
            r1, g1, b1 = self.root.winfo_rgb(color1)
            r2, g2, b2 = self.root.winfo_rgb(color2)
            nr = int(r1 + (r2 - r1) * ratio)
            ng = int(g1 + (g2 - g1) * ratio)
            nb = int(b1 + (b2 - b1) * ratio)
            hex_color = f'#{nr//256:02x}{ng//256:02x}{nb//256:02x}'
            self.bg_canvas.create_line(0, i, width, i, fill=hex_color)

    def change_mode(self):
        self.vs_ai = self.mode_var.get() == "AI"
        self.restart_game()

    def set_difficulty(self):
        self.difficulty = self.diff_var.get()
        self.ai_player = TicTacToeAI(self.difficulty)
        self.restart_game()

    def on_click(self, index):
        if self.board[index] != " ":
            return
        self.board[index] = self.current_player
        self.buttons[index].config(text=self.current_player,
                                   fg="#1976D2" if self.current_player == "X" else "#D32F2F")

        if self.check_winner(self.current_player):
            messagebox.showinfo("🏆 Game Over", f"Player {self.current_player} wins!")
            self.disable_buttons()
            return
        elif " " not in self.board:
            messagebox.showinfo("🤝 Game Over", "It's a draw!")
            return

        self.switch_player()
        if self.vs_ai and self.current_player == self.ai_player.ai:
            self.root.after(500, self.ai_move)

    def ai_move(self):
        move = self.ai_player.best_move(self.board)
        if move is not None:
            self.board[move] = self.ai_player.ai
            self.buttons[move].config(text=self.ai_player.ai, fg="#D32F2F")

            if self.check_winner(self.ai_player.ai):
                messagebox.showinfo("💻 Game Over", "AI Wins! 🤖")
                self.disable_buttons()
                return
            elif " " not in self.board:
                messagebox.showinfo("🤝 Game Over", "It's a draw!")
                return

            self.switch_player()

    def switch_player(self):
        self.current_player = 'O' if self.current_player == 'X' else 'X'

    def check_winner(self, player):
        win_patterns = [(0,1,2),(3,4,5),(6,7,8),
                        (0,3,6),(1,4,7),(2,5,8),
                        (0,4,8),(2,4,6)]
        return any(all(self.board[i] == player for i in pattern) for pattern in win_patterns)

    def disable_buttons(self):
        for btn in self.buttons:
            btn.config(state="disabled")

    def restart_game(self):
        self.board = [" "] * 9
        self.current_player = 'X'
        for btn in self.buttons:
            btn.config(text=" ", state="normal")

    def quit_game(self):
        self.root.attributes("-fullscreen", False)
        self.root.destroy()

if __name__ == "__main__":
    root = tk.Tk()
    game = TicTacToeGame(root)
    root.mainloop()


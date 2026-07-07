# LUDO-IN-PYTHON-TERIMINAL
# IT IS AN LUDO GAME WHICH RUNS IN PYTHON TERIMINAL OF VS CODE
import random
import os
import time
import sys

# ============================================================
# LUDO GAME - Full Featured Terminal Version
# ============================================================

class Colors:
    """ANSI color codes for terminal output"""
    RED = '\033[91m'
    GREEN = '\033[92m'
    YELLOW = '\033[93m'
    BLUE = '\033[94m'
    MAGENTA = '\033[95m'
    CYAN = '\033[96m'
    WHITE = '\033[97m'
    BOLD = '\033[1m'
    UNDERLINE = '\033[4m'
    RESET = '\033[0m'
    BG_RED = '\033[41m'
    BG_GREEN = '\033[42m'
    BG_YELLOW = '\033[43m'
    BG_BLUE = '\033[44m'
    BG_WHITE = '\033[47m'
    DIM = '\033[2m'


class Token:
    """Represents a single token/piece of a player"""
    def __init__(self, player_id, token_id):
        self.player_id = player_id
        self.token_id = token_id
        self.position = -1  # -1 means in home/yard
        self.steps_taken = 0
        self.is_home = True
        self.is_finished = False
        self.is_safe = False

    def __repr__(self):
        return f"T{self.token_id}"


class Player:
    """Represents a player in the game"""
    PLAYER_COLORS = {
        0: ('RED', Colors.RED, Colors.BG_RED),
        1: ('GREEN', Colors.GREEN, Colors.BG_GREEN),
        2: ('YELLOW', Colors.YELLOW, Colors.BG_YELLOW),
        3: ('BLUE', Colors.BLUE, Colors.BG_BLUE),
    }

    START_POSITIONS = {0: 0, 1: 13, 2: 26, 3: 39}
    HOME_ENTRY = {0: 50, 1: 11, 2: 24, 3: 37}
    HOME_STRETCH_START = {0: 51, 1: 64, 2: 77, 3: 90}
    SAFE_POSITIONS = [0, 8, 13, 21, 26, 34, 39, 47]

    def __init__(self, player_id, name="", is_computer=False):
        self.player_id = player_id
        self.name = name if name else f"Player {player_id + 1}"
        self.is_computer = is_computer
        self.tokens = [Token(player_id, i) for i in range(4)]
        self.color_name, self.color, self.bg_color = self.PLAYER_COLORS[player_id]
        self.start_pos = self.START_POSITIONS[player_id]
        self.home_entry = self.HOME_ENTRY[player_id]
        self.home_stretch_start = self.HOME_STRETCH_START[player_id]
        self.finish_count = 0
        self.kills = 0
        self.sixes_rolled = 0
        self.total_rolls = 0
        self.extra_turns = 0

    def get_colored_name(self):
        return f"{self.color}{self.BOLD}{self.name}{Colors.RESET}"

    def all_finished(self):
        return all(t.is_finished for t in self.tokens)

    def get_movable_tokens(self, dice_value):
        movable = []
        for token in self.tokens:
            if token.is_finished:
                continue
            if token.is_home:
                if dice_value == 6:
                    movable.append(token)
            else:
                steps_remaining = 56 - token.steps_taken
                if dice_value <= steps_remaining:
                    movable.append(token)
        return movable

    def get_global_position(self, token):
        if token.is_home or token.is_finished:
            return -1
        if token.steps_taken > 50:
            return self.home_stretch_start + (token.steps_taken - 51)
        return (self.start_pos + token.steps_taken) % 52


class LudoBoard:
    """Handles the visual representation of the board"""

    # Board layout positions mapping
    # The board is 15x15 grid
    # Map global positions (0-51) to grid coordinates
    MAIN_TRACK = {
        # Bottom path (left to right) - row 13, 12 cols 0-5
        0: (6, 1), 1: (6, 2), 2: (6, 3), 3: (6, 4), 4: (6, 5),
        # Going up
        5: (5, 6), 6: (4, 6), 7: (3, 6), 8: (2, 6), 9: (1, 6),
        10: (0, 6),
        # Top right
        11: (0, 7), 12: (0, 8),
        # Going down
        13: (1, 8), 14: (2, 8), 15: (3, 8), 16: (4, 8), 17: (5, 8),
        18: (6, 9),
        # Going right
        19: (6, 10), 20: (6, 11), 21: (6, 12), 22: (6, 13), 23: (6, 14),
        # Bottom right corner
        24: (7, 14), 25: (8, 14),
        # Going left
        26: (8, 13), 27: (8, 12), 28: (8, 11), 29: (8, 10), 30: (8, 9),
        31: (9, 8),
        # Going down
        32: (10, 8), 33: (11, 8), 34: (12, 8), 35: (13, 8), 36: (14, 8),
        # Bottom left
        37: (14, 7), 38: (14, 6),
        # Going up
        39: (13, 6), 40: (12, 6), 41: (11, 6), 42: (10, 6), 43: (9, 6),
        44: (8, 5),
        # Going left
        45: (8, 4), 46: (8, 3), 47: (8, 2), 48: (8, 1), 49: (8, 0),
        50: (7, 0), 51: (6, 0),
    }

    # Home stretch positions for each player
    HOME_STRETCHES = {
        0: {51: (7, 1), 52: (7, 2), 53: (7, 3), 54: (7, 4), 55: (7, 5), 56: (7, 6)},
        1: {64: (1, 7), 65: (2, 7), 66: (3, 7), 67: (4, 7), 68: (5, 7), 69: (6, 7)},
        2: {77: (7, 13), 78: (7, 12), 79: (7, 11), 80: (7, 10), 81: (7, 9), 82: (7, 8)},
        3: {90: (13, 7), 91: (12, 7), 92: (11, 7), 93: (10, 7), 94: (9, 7), 95: (8, 7)},
    }

    # Home/yard positions for tokens
    HOME_YARDS = {
        0: [(2, 2), (2, 4), (4, 2), (4, 4)],  # Red
        1: [(2, 10), (2, 12), (4, 10), (4, 12)],  # Green
        2: [(10, 10), (10, 12), (12, 10), (12, 12)],  # Yellow
        3: [(10, 2), (10, 4), (12, 2), (12, 4)],  # Blue
    }

    def __init__(self):
        self.grid = [[' ' for _ in range(15)] for _ in range(15)]

    def render(self, players, current_player_id=None):
        """Render the complete board"""
        # Initialize grid
        grid = [['  ' for _ in range(15)] for _ in range(15)]

        # Draw the basic board structure
        self._draw_board_structure(grid)

        # Place safe position markers
        self._draw_safe_positions(grid)

        # Place home stretch markers
        self._draw_home_stretches(grid, players)

        # Place tokens on board
        self._place_tokens(grid, players)

        # Draw home yards
        self._draw_home_yards(grid, players)

        # Print the board
        self._print_board(grid, players, current_player_id)

    def _draw_board_structure(self, grid):
        """Draw the basic board track"""
        for pos, (r, c) in self.MAIN_TRACK.items():
            if grid[r][c] == '  ':
                grid[r][c] = '··'

        # Draw center (finish)
        for r in range(6, 9):
            for c in range(6, 9):
                grid[r][c] = '⬡ '

        # Draw home yard borders
        # Red (top-left)
        for r in range(0, 6):
            for c in range(0, 6):
                if grid[r][c] == '  ':
                    grid[r][c] = f'{Colors.RED}░░{Colors.RESET}'

        # Green (top-right)
        for r in range(0, 6):
            for c in range(9, 15):
                if grid[r][c] == '  ':
                    grid[r][c] = f'{Colors.GREEN}░░{Colors.RESET}'

        # Yellow (bottom-right)
        for r in range(9, 15):
            for c in range(9, 15):
                if grid[r][c] == '  ':
                    grid[r][c] = f'{Colors.YELLOW}░░{Colors.RESET}'

        # Blue (bottom-left)
        for r in range(9, 15):
            for c in range(0, 6):
                if grid[r][c] == '  ':
                    grid[r][c] = f'{Colors.BLUE}░░{Colors.RESET}'

    def _draw_safe_positions(self, grid):
        """Mark safe positions with a star"""
        for pos in Player.SAFE_POSITIONS:
            if pos in self.MAIN_TRACK:
                r, c = self.MAIN_TRACK[pos]
                grid[r][c] = '★ '

    def _draw_home_stretches(self, grid, players):
        """Draw home stretch paths"""
        color_map = {
            0: Colors.RED,
            1: Colors.GREEN,
            2: Colors.YELLOW,
            3: Colors.BLUE
        }
        for pid in range(4):
            if pid < len(players):
                for pos, (r, c) in self.HOME_STRETCHES[pid].items():
                    grid[r][c] = f'{color_map[pid]}▸▸{Colors.RESET}'

    def _draw_home_yards(self, grid, players):
        """Draw tokens in home yards"""
        for player in players:
            home_tokens = [t for t in player.tokens if t.is_home]
            for i, token in enumerate(home_tokens):
                if i < len(self.HOME_YARDS[player.player_id]):
                    r, c = self.HOME_YARDS[player.player_id][i]
                    symbol = f'{player.color}{Colors.BOLD}{token.token_id+1} {Colors.RESET}'
                    grid[r][c] = symbol

    def _place_tokens(self, grid, players):
        """Place active tokens on the board"""
        # Collect all token positions
        position_tokens = {}

        for player in players:
            for token in player.tokens:
                if token.is_home or token.is_finished:
                    continue

                global_pos = player.get_global_position(token)

                if token.steps_taken > 50:
                    # Home stretch
                    hs_pos = player.home_stretch_start + (token.steps_taken - 51)
                    if hs_pos in self.HOME_STRETCHES[player.player_id]:
                        r, c = self.HOME_STRETCHES[player.player_id][hs_pos]
                        symbol = f'{player.color}{Colors.BOLD}{token.token_id+1} {Colors.RESET}'
                        grid[r][c] = symbol
                elif token.steps_taken == 56:
                    token.is_finished = True
                else:
                    if global_pos in self.MAIN_TRACK:
                        r, c = self.MAIN_TRACK[global_pos]
                        key = (r, c)
                        if key not in position_tokens:
                            position_tokens[key] = []
                        position_tokens[key].append((player, token))

        # Place tokens, handling stacking
        for (r, c), tokens_list in position_tokens.items():
            if len(tokens_list) == 1:
                player, token = tokens_list[0]
                symbol = f'{player.color}{Colors.BOLD}{token.token_id+1} {Colors.RESET}'
                grid[r][c] = symbol
            else:
                # Multiple tokens on same position - show count or first
                player, token = tokens_list[0]
                count = len(tokens_list)
                symbol = f'{player.color}{Colors.BOLD}{count}×{Colors.RESET}'
                grid[r][c] = symbol

    def _print_board(self, grid, players, current_player_id):
        """Print the rendered board to terminal"""
        clear_screen()

        print(f"\n{Colors.BOLD}{Colors.CYAN}{'═' * 60}")
        print(f"{'LUDO - THE CLASSIC BOARD GAME':^60}")
        print(f"{'═' * 60}{Colors.RESET}\n")

        # Print column numbers
        header = "    "
        for c in range(15):
            header += f"{c:2d} "
        # print(f"{Colors.DIM}{header}{Colors.RESET}")

        for r in range(15):
            # row_str = f"{Colors.DIM}{r:2d}{Colors.RESET}  "
            row_str = "  "
            for c in range(15):
                row_str += f"{grid[r][c]} "
            print(row_str)

        print()

        # Print player info
        self._print_player_info(players, current_player_id)

    def _print_player_info(self, players, current_player_id):
        """Print player status information"""
        print(f"{Colors.BOLD}{'─' * 60}{Colors.RESET}")
        print(f"{Colors.BOLD}  PLAYER STATUS:{Colors.RESET}")
        print(f"{Colors.BOLD}{'─' * 60}{Colors.RESET}")

        for player in players:
            indicator = " ▶ " if player.player_id == current_player_id else "   "
            cpu_tag = f" {Colors.DIM}[CPU]{Colors.RESET}" if player.is_computer else ""

            token_status = []
            for token in player.tokens:
                if token.is_finished:
                    token_status.append(f"{Colors.GREEN}✓{Colors.RESET}")
                elif token.is_home:
                    token_status.append(f"{Colors.DIM}⊙{Colors.RESET}")
                else:
                    token_status.append(f"{player.color}●{token.steps_taken}{Colors.RESET}")

            tokens_str = " | ".join(token_status)
            finished = f"[{player.finish_count}/4]"

            print(f"{indicator}{player.color}{Colors.BOLD}{player.name}{Colors.RESET}"
                  f"{cpu_tag}  Tokens: {tokens_str}  "
                  f"Finished: {finished}  Kills: {player.kills}")

        print(f"{Colors.BOLD}{'─' * 60}{Colors.RESET}")


class LudoGame:
    """Main game engine"""

    def __init__(self):
        self.players = []
        self.current_player_idx = 0
        self.board = LudoBoard()
        self.game_over = False
        self.winner = None
        self.rankings = []
        self.turn_count = 0
        self.dice_history = []
        self.message_log = []
        self.consecutive_sixes = 0
        self.rules = {
            'require_six_to_start': True,
            'extra_turn_on_six': True,
            'triple_six_penalty': True,
            'safe_positions': True,
            'capture_enabled': True,
            'exact_finish': True,
            'block_rule': True,  # Two same-color tokens form a block
        }

    def setup_game(self):
        """Setup game configuration"""
        clear_screen()
        print(f"\n{Colors.BOLD}{Colors.CYAN}{'═' * 60}")
        print(f"{'LUDO - GAME SETUP':^60}")
        print(f"{'═' * 60}{Colors.RESET}\n")

        print(f"  {Colors.BOLD}How many players? (2-4){Colors.RESET}")

        while True:
            try:
                num_players = int(input(f"  {Colors.CYAN}▶{Colors.RESET} Enter number: "))
                if 2 <= num_players <= 4:
                    break
                print(f"  {Colors.RED}Please enter 2, 3, or 4.{Colors.RESET}")
            except ValueError:
                print(f"  {Colors.RED}Please enter a valid number.{Colors.RESET}")

        print()
        color_names = ['RED', 'GREEN', 'YELLOW', 'BLUE']

        for i in range(num_players):
            color = Player.PLAYER_COLORS[i]
            print(f"  {Colors.BOLD}Player {i+1} ({color[0]}):{Colors.RESET}")

            name = input(f"    Name (Enter for 'Player {i+1}'): ").strip()
            if not name:
                name = f"Player {i+1}"

            is_cpu = input(f"    Computer player? (y/n, default: n): ").strip().lower()
            is_computer = is_cpu == 'y'

            player = Player(i, name, is_computer)
            self.players.append(player)
            print()

        # Rules configuration
        print(f"\n  {Colors.BOLD}Configure Rules:{Colors.RESET}")
        print(f"  {Colors.DIM}Press Enter to use defaults (recommended){Colors.RESET}\n")

        rules_questions = [
            ('require_six_to_start', 'Require 6 to leave home?', True),
            ('extra_turn_on_six', 'Extra turn on rolling 6?', True),
            ('triple_six_penalty', 'Penalty for 3 consecutive sixes?', True),
            ('capture_enabled', 'Allow capturing opponent tokens?', True),
            ('exact_finish', 'Require exact roll to finish?', True),
            ('block_rule', 'Two same tokens form a block?', True),
        ]

        customize = input(f"  Customize rules? (y/n, default: n): ").strip().lower()
        if customize == 'y':
            for key, question, default in rules_questions:
                default_str = 'Y' if default else 'N'
                ans = input(f"    {question} ({default_str}): ").strip().lower()
                if ans:
                    self.rules[key] = ans == 'y'
                else:
                    self.rules[key] = default

        print(f"\n  {Colors.GREEN}{Colors.BOLD}Game setup complete! Starting game...{Colors.RESET}")
        time.sleep(1.5)

    def roll_dice(self):
        """Roll the dice with animation"""
        dice_faces = {
            1: ["┌─────┐", "│     │", "│  ●  │", "│     │", "└─────┘"],
            2: ["┌─────┐", "│ ●   │", "│     │", "│   ● │", "└─────┘"],
            3: ["┌─────┐", "│ ●   │", "│  ●  │", "│   ● │", "└─────┘"],
            4: ["┌─────┐", "│ ● ● │", "│     │", "│ ● ● │", "└─────┘"],
            5: ["┌─────┐", "│ ● ● │", "│  ●  │", "│ ● ● │", "└─────┘"],
            6: ["┌─────┐", "│ ● ● │", "│ ● ● │", "│ ● ● │", "└─────┘"],
        }

        player = self.players[self.current_player_idx]

        if not player.is_computer:
            input(f"\n  {player.color}{Colors.BOLD}{player.name}{Colors.RESET}"
                  f" - Press Enter to roll dice... ")

        # Animation
        print()
        for _ in range(8):
            val = random.randint(1, 6)
            face = dice_faces[val]
            sys.stdout.write(f"\033[5A")  # Move cursor up
            for line in face:
                print(f"    {Colors.BOLD}{line}{Colors.RESET}     ")
            time.sleep(0.08)

        # Final value
        value = random.randint(1, 6)
        face = dice_faces[value]
        sys.stdout.write(f"\033[5A")
        for line in face:
            print(f"    {Colors.BOLD}{Colors.CYAN}{line}{Colors.RESET}     ")

        player.total_rolls += 1
        self.dice_history.append((player.player_id, value))

        if value == 6:
            player.sixes_rolled += 1
            self.consecutive_sixes += 1
            print(f"\n    {Colors.GREEN}{Colors.BOLD}🎲 Rolled a SIX! 🎲{Colors.RESET}")
        else:
            self.consecutive_sixes = 0
            print(f"\n    {Colors.BOLD}🎲 Rolled: {value}{Colors.RESET}")

        time.sleep(0.5)
        return value

    def check_triple_six(self):
        """Check for triple six penalty"""
        if self.rules['triple_six_penalty'] and self.consecutive_sixes >= 3:
            player = self.players[self.current_player_idx]
            self.add_message(f"⚠️  {player.name} rolled THREE SIXES! Turn forfeited!")
            self.consecutive_sixes = 0
            return True
        return False

    def get_blockades(self):
        """Get all blockade positions (two same-color tokens on same spot)"""
        blockades = {}
        if not self.rules['block_rule']:
            return blockades

        for player in self.players:
            positions = {}
            for token in player.tokens:
                if not token.is_home and not token.is_finished:
                    gpos = player.get_global_position(token)
                    if gpos not in positions:
                        positions[gpos] = []
                    positions[gpos].append(token)

            for gpos, tokens in positions.items():
                if len(tokens) >= 2:
                    blockades[gpos] = player.player_id

        return blockades

    def is_path_blocked(self, player, token, dice_value):
        """Check if path is blocked by a blockade"""
        if not self.rules['block_rule']:
            return False

        blockades = self.get_blockades()

        for step in range(1, dice_value + 1):
            new_steps = token.steps_taken + step
            if new_steps <= 50:
                check_pos = (player.start_pos + new_steps) % 52
                if check_pos in blockades and blockades[check_pos] != player.player_id:
                    return True
        return False

    def move_token(self, player, token, dice_value):
        """Move a token and handle game logic"""
        if token.is_home:
            # Move out of home
            token.is_home = False
            token.position = player.start_pos
            token.steps_taken = 0
            self.add_message(f"🏠 {player.name}'s Token {token.token_id + 1} leaves home!")

            # Check for capture at start position
            self.check_capture(player, token)
            return True

        old_steps = token.steps_taken
        new_steps = old_steps + dice_value

        # Check exact finish
        if new_steps > 56:
            if self.rules['exact_finish']:
                self.add_message(f"❌ Token {token.token_id + 1} needs exact roll to finish! "
                               f"(Need {56 - old_steps}, rolled {dice_value})")
                return False
            else:
                new_steps = 56

        # Check for blockade in path
        if self.is_path_blocked(player, token, dice_value):
            self.add_message(f"🚧 Path blocked by opponent's blockade!")
            return False

        token.steps_taken = new_steps

        if new_steps == 56:
            # Token reached finish!
            token.is_finished = True
            player.finish_count += 1
            self.add_message(f"🏆 {player.name}'s Token {token.token_id + 1} FINISHED! "
                           f"({player.finish_count}/4)")

            if player.all_finished():
                self.rankings.append(player)
                self.add_message(f"🎉🎉🎉 {player.name} has finished ALL tokens! "
                               f"Rank: #{len(self.rankings)} 🎉🎉🎉")

                if len(self.rankings) == len(self.players) - 1:
                    # Game over - find last player
                    for p in self.players:
                        if p not in self.rankings:
                            self.rankings.append(p)
                    self.game_over = True
            return True

        if new_steps <= 50:
            # On main track
            global_pos = (player.start_pos + new_steps) % 52
            token.position = global_pos

            # Check if on safe position
            token.is_safe = global_pos in Player.SAFE_POSITIONS

            # Check capture
            self.check_capture(player, token)
        else:
            # On home stretch
            token.position = player.home_stretch_start + (new_steps - 51)
            token.is_safe = True  # Home stretch is safe

        self.add_message(f"➡️  {player.name}'s Token {token.token_id + 1} "
                        f"moved {dice_value} steps (total: {token.steps_taken})")
        return True

    def check_capture(self, player, token):
        """Check if current token captures any opponent tokens"""
        if not self.rules['capture_enabled']:
            return False

        global_pos = player.get_global_position(token)

        # Can't capture on safe positions
        if self.rules['safe_positions'] and global_pos in Player.SAFE_POSITIONS:
            return False

        captured = False
        for opponent in self.players:
            if opponent.player_id == player.player_id:
                continue

            for opp_token in opponent.tokens:
                if opp_token.is_home or opp_token.is_finished:
                    continue
                if opp_token.steps_taken > 50:
                    continue

                opp_global_pos = opponent.get_global_position(opp_token)

                if opp_global_pos == global_pos:
                    # Check if opponent has a block (2+ tokens)
                    if self.rules['block_rule']:
                        same_pos_count = sum(
                            1 for t in opponent.tokens
                            if not t.is_home and not t.is_finished
                            and t.steps_taken <= 50
                            and opponent.get_global_position(t) == opp_global_pos
                        )
                        if same_pos_count >= 2:
                            self.add_message(f"🛡️  Can't capture - opponent has a block!")
                            continue

                    # Capture!
                    opp_token.is_home = True
                    opp_token.position = -1
                    opp_token.steps_taken = 0
                    opp_token.is_safe = False
                    player.kills += 1
                    captured = True
                    self.add_message(
                        f"💥 {player.name}'s Token {token.token_id + 1} "
                        f"CAPTURES {opponent.name}'s Token {opp_token.token_id + 1}! "
                        f"Bonus turn! 💥"
                    )

        return captured

    def computer_choose_token(self, player, movable_tokens, dice_value):
        """AI logic for computer player to choose which token to move"""
        if len(movable_tokens) == 1:
            return movable_tokens[0]

        scored_tokens = []
        for token in movable_tokens:
            score = 0

            if token.is_home:
                # Prioritize getting tokens out
                score += 50
                # Check if start position has opponent tokens to capture
                for opp in self.players:
                    if opp.player_id == player.player_id:
                        continue
                    for ot in opp.tokens:
                        if not ot.is_home and not ot.is_finished:
                            opp_gpos = opp.get_global_position(ot)
                            if opp_gpos == player.start_pos:
                                score += 100  # Capture opportunity
            else:
                new_steps = token.steps_taken + dice_value

                # Prioritize finishing
                if new_steps == 56:
                    score += 1000

                # Prioritize entering home stretch
                if token.steps_taken <= 50 < new_steps:
                    score += 200

                # Prioritize advancing tokens that are further along
                score += token.steps_taken * 2

                # Check capture opportunity
                if new_steps <= 50:
                    new_global = (player.start_pos + new_steps) % 52
                    for opp in self.players:
                        if opp.player_id == player.player_id:
                            continue
                        for ot in opp.tokens:
                            if not ot.is_home and not ot.is_finished and ot.steps_taken <= 50:
                                if opp.get_global_position(ot) == new_global:
                                    if new_global not in Player.SAFE_POSITIONS:
                                        score += 150

                    # Prefer safe positions
                    if new_global in Player.SAFE_POSITIONS:
                        score += 30

                # Check if current position is dangerous
                if token.steps_taken <= 50:
                    current_global = player.get_global_position(token)
                    for opp in self.players:
                        if opp.player_id == player.player_id:
                            continue
                        for ot in opp.tokens:
                            if not ot.is_home and not ot.is_finished and ot.steps_taken <= 50:
                                opp_gpos = opp.get_global_position(ot)
                                # Check if opponent is close behind
                                dist = (current_global - opp_gpos) % 52
                                if 1 <= dist <= 6:
                                    score += 40  # Move away from danger

            scored_tokens.append((score, token))

        # Sort by score descending
        scored_tokens.sort(key=lambda x: x[0], reverse=True)

        # Add some randomness for variety
        if len(scored_tokens) > 1 and random.random() < 0.15:
            return scored_tokens[1][1]

        return scored_tokens[0][1]

    def play_turn(self):
        """Execute a single turn"""
        player = self.players[self.current_player_idx]

        if player.all_finished():
            self.next_player()
            return

        self.turn_count += 1
        self.message_log = []

        # Render board
        self.board.render(self.players, player.player_id)

        # Show messages from previous turn
        self.print_messages()

        # Roll dice
        dice_value = self.roll_dice()

        # Check triple six
        if self.check_triple_six():
            self.board.render(self.players, player.player_id)
            self.print_messages()
            time.sleep(1)
            self.next_player()
            return

        # Get movable tokens
        movable = player.get_movable_tokens(dice_value)

        # Filter out tokens blocked by blockades
        valid_movable = []
        for token in movable:
            if token.is_home:
                # Check if start position is blocked by opponent blockade
                blockades = self.get_blockades()
                if player.start_pos not in blockades or blockades[player.start_pos] == player.player_id:
                    valid_movable.append(token)
            else:
                if not self.is_path_blocked(player, token, dice_value):
                    valid_movable.append(token)

        if not valid_movable:
            self.add_message(f"😞 {player.name} has no valid moves!")
            self.board.render(self.players, player.player_id)
            self.print_messages()
            time.sleep(1)

            if dice_value == 6 and self.rules['extra_turn_on_six']:
                self.add_message(f"🎲 {player.name} gets another turn (rolled 6)!")
                return  # Don't change player
            self.next_player()
            return

        # Choose token
        if player.is_computer:
            chosen_token = self.computer_choose_token(player, valid_movable, dice_value)
            self.add_message(f"🤖 {player.name} chooses Token {chosen_token.token_id + 1}")
            time.sleep(0.8)
        else:
            chosen_token = self.human_choose_token(player, valid_movable, dice_value)

        # Move the token
        moved = self.move_token(player, chosen_token, dice_value)

        # Render board after move
        self.board.render(self.players, player.player_id)
        self.print_messages()

        if self.game_over:
            return

        # Check for extra turn
        captured = False
        for msg in self.message_log:
            if 'CAPTURES' in msg:
                captured = True
                break

        extra_turn = False
        if dice_value == 6 and self.rules['extra_turn_on_six']:
            extra_turn = True
        if captured:
            extra_turn = True
            player.extra_turns += 1

        if extra_turn and not self.game_over:
            self.add_message(f"🎲 {player.name} gets an extra turn!")
            self.board.render(self.players, player.player_id)
            self.print_messages()
            time.sleep(1)
            return  # Same player goes again

        time.sleep(0.5)
        self.next_player()

    def human_choose_token(self, player, movable_tokens, dice_value):
        """Let human player choose a token"""
        if len(movable_tokens) == 1:
            print(f"\n  {Colors.DIM}Only one token can move. Auto-selecting "
                  f"Token {movable_tokens[0].token_id + 1}.{Colors.RESET}")
            time.sleep(0.5)
            return movable_tokens[0]

        print(f"\n  {Colors.BOLD}Choose a token to move:{Colors.RESET}")
        for i, token in enumerate(movable_tokens):
            if token.is_home:
                status = "Leave Home → Start"
            else:
                new_steps = token.steps_taken + dice_value
                if new_steps == 56:
                    status = f"Steps: {token.steps_taken} → FINISH! 🏆"
                elif new_steps > 50 and token.steps_taken <= 50:
                    status = f"Steps: {token.steps_taken} → Home Stretch ({new_steps})"
                else:
                    status = f"Steps: {token.steps_taken} → {new_steps}"

                # Check capture possibility
                if new_steps <= 50:
                    new_global = (player.start_pos + new_steps) % 52
                    for opp in self.players:
                        if opp.player_id == player.player_id:
                            continue
                        for ot in opp.tokens:
                            if not ot.is_home and not ot.is_finished and ot.steps_taken <= 50:
                                if opp.get_global_position(ot) == new_global:
                                    if new_global not in Player.SAFE_POSITIONS:
                                        status += f" 💥 Capture {opp.name}!"

            print(f"    {player.color}{Colors.BOLD}[{token.token_id + 1}]{Colors.RESET} "
                  f"Token {token.token_id + 1}: {status}")

        while True:
            try:
                choice = int(input(f"\n  {Colors.CYAN}▶{Colors.RESET} Enter token number: "))
                for token in movable_tokens:
                    if token.token_id + 1 == choice:
                        return token
                print(f"  {Colors.RED}Invalid choice. Choose from available tokens.{Colors.RESET}")
            except ValueError:
                print(f"  {Colors.RED}Please enter a valid number.{Colors.RESET}")

    def next_player(self):
        """Move to the next player"""
        self.consecutive_sixes = 0
        attempts = 0
        while attempts < len(self.players):
            self.current_player_idx = (self.current_player_idx + 1) % len(self.players)
            if not self.players[self.current_player_idx].all_finished():
                return
            attempts += 1

    def add_message(self, message):
        """Add a message to the log"""
        self.message_log.append(message)

    def print_messages(self):
        """Print all messages in the log"""
        if self.message_log:
            print(f"\n  {Colors.BOLD}📋 Game Log:{Colors.RESET}")
            for msg in self.message_log:
                print(f"    {msg}")
            print()

    def show_final_results(self):
        """Display final game results"""
        clear_screen()

        print(f"\n{Colors.BOLD}{Colors.CYAN}{'═' * 60}")
        print(f"{'🏆 GAME OVER - FINAL RESULTS 🏆':^60}")
        print(f"{'═' * 60}{Colors.RESET}\n")

        # Trophy art
        trophy = [
            "       ___________",
            "      '._==_==_=_.'",
            "      .-\\:      /-.",
            "     | (|:.     |) |",
            "      '-|:.     |-'",
            "        \\::.    /",
            "         '::. .'",
            "           ) (",
            "         _.' '._",
            "        '-------'",
        ]

        for line in trophy:
            print(f"  {Colors.YELLOW}{Colors.BOLD}{line}{Colors.RESET}")

        print(f"\n  {Colors.BOLD}{'RANKINGS':^56}{Colors.RESET}")
        print(f"  {'─' * 56}")

        medals = ['🥇', '🥈', '🥉', '4️⃣ ']

        for i, player in enumerate(self.rankings):
            medal = medals[i] if i < len(medals) else f"  {i+1}."
            print(f"  {medal} {player.get_colored_name()}")
            print(f"       Kills: {player.kills} | "
                  f"Sixes: {player.sixes_rolled} | "
                  f"Total Rolls: {player.total_rolls} | "
                  f"Extra Turns: {player.extra_turns}")
            print()

        print(f"  {Colors.BOLD}{'─' * 56}{Colors.RESET}")
        print(f"  Total Turns: {self.turn_count}")
        print(f"  {Colors.BOLD}{'─' * 56}{Colors.RESET}")

        # Winner celebration
        if self.rankings:
            winner = self.rankings[0]
            print(f"\n  {Colors.BOLD}{Colors.GREEN}{'🎉' * 5} "
                  f"CONGRATULATIONS {winner.name.upper()}! "
                  f"{'🎉' * 5}{Colors.RESET}\n")

    def run(self):
        """Main game loop"""
        self.setup_game()

        # Determine who goes first
        print(f"\n  {Colors.BOLD}Determining who goes first...{Colors.RESET}")
        time.sleep(1)

        # Simple: highest roll goes first
        first_rolls = {}
        for player in self.players:
            roll = random.randint(1, 6)
            first_rolls[player.player_id] = roll
            print(f"    {player.get_colored_name()} rolls: {roll}")
            time.sleep(0.3)

        max_roll = max(first_rolls.values())
        first_players = [pid for pid, roll in first_rolls.items() if roll == max_roll]
        first_player = random.choice(first_players)
        self.current_player_idx = first_player

        print(f"\n  {self.players[first_player].get_colored_name()} goes first!")
        time.sleep(1.5)

        # Main game loop
        while not self.game_over:
            # Check if only one player left
            active_players = [p for p in self.players if not p.all_finished()]
            if len(active_players) <= 1:
                if active_players:
                    for p in active_players:
                        if p not in self.rankings:
                            self.rankings.append(p)
                self.game_over = True
                break

            self.play_turn()

        # Show final results
        self.show_final_results()

        # Ask to play again
        again = input(f"  Play again? (y/n): ").strip().lower()
        if again == 'y':
            new_game = LudoGame()
            new_game.run()


def clear_screen():
    """Clear the terminal screen"""
    os.system('cls' if os.name == 'nt' else 'clear')


def show_main_menu():
    """Show the main menu"""
    clear_screen()

    title = [
        "  ██╗     ██╗   ██╗██████╗  ██████╗ ",
        "  ██║     ██║   ██║██╔══██╗██╔═══██╗",
        "  ██║     ██║   ██║██║  ██║██║   ██║",
        "  ██║     ██║   ██║██║  ██║██║   ██║",
        "  ███████╗╚██████╔╝██████╔╝╚██████╔╝",
        "  ╚══════╝ ╚═════╝ ╚═════╝  ╚═════╝ ",
    ]

    print(f"\n{Colors.CYAN}{Colors.BOLD}")
    for line in title:
        print(line)
    print(f"{Colors.RESET}")

    print(f"  {Colors.BOLD}{'The Classic Board Game':^36}{Colors.RESET}")
    print(f"\n  {'═' * 40}")
    print(f"\n  {Colors.BOLD}  [1]{Colors.RESET} Start New Game")
    print(f"  {Colors.BOLD}  [2]{Colors.RESET} Quick Game (2P vs CPU)")
    print(f"  {Colors.BOLD}  [3]{Colors.RESET} How to Play")
    print(f"  {Colors.BOLD}  [4]{Colors.RESET} Exit")
    print(f"\n  {'═' * 40}")

    while True:
        choice = input(f"\n  {Colors.CYAN}▶{Colors.RESET} Choose option: ").strip()
        if choice in ['1', '2', '3', '4']:
            return choice
        print(f"  {Colors.RED}Invalid choice.{Colors.RESET}")


def show_help():
    """Show how to play instructions"""
    clear_screen()
    print(f"""
{Colors.BOLD}{Colors.CYAN}{'═' * 60}
{'HOW TO PLAY LUDO':^60}
{'═' * 60}{Colors.RESET}

{Colors.BOLD}  OBJECTIVE:{Colors.RESET}
  Be the first player to move all 4 tokens from your home
  yard, around the board, and into your finish area.

{Colors.BOLD}  RULES:{Colors.RESET}
  🎲 Roll a 6 to move a token out of your home yard
  🎲 Rolling a 6 gives you an extra turn
  🎲 Three consecutive 6s = turn forfeited (penalty)
  🎲 Land on an opponent's token to send it back home
  🎲 Safe positions (★) protect tokens from capture
  🎲 Two same-color tokens on a spot form a block
     (blocks cannot be passed or captured)
  🎲 Exact roll needed to enter the finish area
  🎲 Capturing an opponent gives a bonus turn

{Colors.BOLD}  TOKENS:{Colors.RESET}
  ⊙  = Token in home yard (not yet on board)
  ●  = Token on the board (with step count)
  ✓  = Token finished (reached the end)

{Colors.BOLD}  BOARD SYMBOLS:{Colors.RESET}
  ·· = Empty track position
  ★  = Safe position
  ▸▸ = Home stretch (colored path to finish)
  ⬡  = Center / Finish area

{Colors.BOLD}  COLORS:{Colors.RESET}
  {Colors.RED}■ RED{Colors.RESET}   {Colors.GREEN}■ GREEN{Colors.RESET}   {Colors.YELLOW}■ YELLOW{Colors.RESET}   {Colors.BLUE}■ BLUE{Colors.RESET}

{'═' * 60}
""")
    input(f"  Press Enter to return to menu...")


def quick_game():
    """Start a quick 2-player game vs CPU"""
    game = LudoGame()

    name = input(f"\n  {Colors.CYAN}▶{Colors.RESET} Enter your name: ").strip()
    if not name:
        name = "Player 1"

    game.players.append(Player(0, name, False))
    game.players.append(Player(1, "Computer", True))

    game.current_player_idx = 0

    print(f"\n  {Colors.GREEN}{Colors.BOLD}Starting quick game...{Colors.RESET}")
    time.sleep(1)

    while not game.game_over:
        active_players = [p for p in game.players if not p.all_finished()]
        if len(active_players) <= 1:
            if active_players:
                for p in active_players:
                    if p not in game.rankings:
                        game.rankings.append(p)
            game.game_over = True
            break
        game.play_turn()

    game.show_final_results()

    again = input(f"  Play again? (y/n): ").strip().lower()
    if again == 'y':
        main()


def main():
    """Main entry point"""
    while True:
        choice = show_main_menu()

        if choice == '1':
            game = LudoGame()
            game.run()
        elif choice == '2':
            quick_game()
        elif choice == '3':
            show_help()
        elif choice == '4':
            clear_screen()
            print(f"\n  {Colors.BOLD}{Colors.CYAN}Thanks for playing LUDO! Goodbye! 👋{Colors.RESET}\n")
            sys.exit(0)


if __name__ == "__main__":
    main()

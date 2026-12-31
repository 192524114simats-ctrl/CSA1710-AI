goal = [[1, 2, 3],
[4, 5, 6],
[7, 8, 0]]
# Heuristic Function (Misplaced Tiles) def heuristic(state):
count = 0
for i in range(3):
for j in range(3):
if state[i][j] != 0 and state[i][j] != goal[i][j]:
count += 1
return count # Find Blank Tile Position def find_blank(state):
for i in range(3): for j in range(3):
if state[i][j] == 0:
return i, j # Generate Child States def generate_moves(state): x, y = find_blank(state) moves = [(-1,0), (1,0), (0,-1), (0,1)] children = [] for dx, dy in moves: nx, ny = x + dx, y + dy if 0 <= nx < 3 and 0 <= ny < 3:
new_state = [row[:] for row in state] new_state[x][y], new_state[nx][ny] = \ new_state[nx][ny], new_state[x][y] children.append(new_state) return children # A* Search Algorithm
def solve(start): pq = PriorityQueue()
pq.put((heuristic(start), start)) visited = [] while not pq.empty(): h, current = pq.get() if current == goal: print("Goal State Reached:") for row in current:
print(row) return visited.append(current) for child in generate_moves(current): if child not in visited:
pq.put((heuristic(child), child)) print("No Solution Found")
# Initial State start = [[1, 2, 3],
[7, 5, 8]] print("Initial State:") for row in start:
print(row) solve(start)

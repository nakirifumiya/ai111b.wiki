# 習題 2 -- 請尋找旅行推銷員問題的一個好的解
# CODE:
```py
import random
import math

def distance(point1, point2):
    return math.sqrt((point1[0] - point2[0]) ** 2 + (point1[1] - point2[1]) ** 2)

def path_length(path, points):
    total_length = 0
    for i in range(len(path) - 1):
        total_length += distance(points[path[i]], points[path[i+1]])
    return total_length

def tsp(points, max_iterations, initial_temperature, cooling_rate):

    path = list(range(len(points)))
    random.shuffle(path)

    current_length = path_length(path, points)
    temperature = initial_temperature
    best_path = path
    best_length = current_length

    for i in range(max_iterations):
        j = random.randint(0, len(points) - 2)
        new_path = path.copy()
        new_path[j], new_path[j+1] = new_path[j+1], new_path[j]
        new_length = path_length(new_path, points)

        delta = new_length - current_length
        if delta < 0 or random.random() < math.exp(-delta / temperature):
            path = new_path
            current_length = new_length

        if current_length < best_length:
            best_path = path
            best_length = current_length

        temperature *= cooling_rate

    return best_path, best_length

points = [(0, 0), (1, 1), (2, 2), (3, 3), (4, 4)]
path, length = tsp(points, 10000, 100, 0.99)
print("Path:", path)
print("Length:", length)
```
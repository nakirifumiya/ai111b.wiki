# 習題 1
### 請寫一個程式可以做線性回歸

### 線性回歸： 給定一些 (x,y) 值，請找出最好的 a,b 值，使得

### y = a+bx

### 與所有點的 y 軸距離總和最小。
---

# CODE:

```py
import matplotlib.pyplot as plt
import numpy as np

x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
y = np.array([1.9, 3.1, 3.9, 5.0, 6.2], dtype=np.float32)

def predict(a, b,  xt):
	return a + b * xt

def MSE(a, b, x, y):
	total = 0
	for i in range(len(x)):
		total += (y[i]-predict(a,b, x[i]))**2
	return total

def loss(a, b):
	return MSE(a, b, x, y)

def optimize():

    p = [0.0, 0.0]
    h = 0.001
    
    while (True):
        if (loss(p[0] + h, p[1]) < loss(p[0], p[1])):
            p[0] = p[0] + h
        elif (loss(p[0] - h, p[1]) < loss(p[0], p[1])):
            p[0] = p[0] - h
        elif (loss(p[0], p[1] + h) < loss(p[0], p[1])):
            p[1] = p[1] + h
        elif (loss(p[0], p[1] - h) < loss(p[0], p[1])):
            p[1] = p[1] - h
        else:
            break
    return p

p = optimize()

# Plot the graph
y_predicted = list(map(lambda t: p[0]+p[1]*t, x))
print('y_predicted=', y_predicted)
plt.plot(x, y, 'ro', label='Original data')
plt.plot(x, y_predicted, label='Fitted line')
plt.legend()
plt.show()
```
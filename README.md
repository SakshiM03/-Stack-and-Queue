#1. stack.py
stack = []

stack.append(10)
stack.append(20)
stack.append(30)

print("Stack:", stack)

removed = stack.pop()

print("Removed:", removed)
print("Stack after pop:", stack)
#2.queue.py
from collections import deque

queue = deque()

queue.append(10)
queue.append(20)
queue.append(30)

print("Queue:", queue)

removed = queue.popleft()

print("Removed:", removed)
print("Queue after removal:", queue)

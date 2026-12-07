n = [1,2,3,4,5]

for i in range(2):
    last = n.pop()
    print(last)

    n.insert(0,last)
print(n)

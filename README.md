# 40.-Write-a-python-program-to-print-first-n-odd-numbers-in-descending-order.
n=int(input("enter the limit "))
if n%2==0:
    for i in range(n-1,0,-2):
        print(i)
else:
    for i in range(n,0,-2):
        print(i)

OUTPUT
enter the limit 26
25
23
21
19
17
15
13
11
9
7
5
3

# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
f = open("story.txt", "r")
count = 0

for line in f:
    if line[0] != 'T':
        count += 1

f.close()

print("Number of lines not starting with 'T':", count)
```
## Output
```
Number of lines not starting with 'T': 2
```

## Result
The Python program to count the lines not starting with 'T' was written and executed successfully. In the sample story.txt, two lines ("A bird sat on a tree." and "Everyone went home.") do not begin with 'T', so the program printed the count as 2.

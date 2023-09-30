LEARN Else After For, Break, Continue

Here's an explanation:

1. Else statements after block for in Python programming languages have a different meaning than the else statement used in block if. The "else clause" after "for" is typically used in the context of the "else clause" in the loop for construction, and it is executed when the loop is completed without interruption (usually by a break statement).

Sample source code;
for i in range(1,7) :
    if i % 2 == 0 :
        print("{} adalah genap".format(i))
    else :
        print("{} adalah bukan genap".format(i))

![fo1](https://github.com/DanielAdless/Python-Minggu-Kedua/assets/145754190/db1fdc40-2bcc-41f1-bca3-a248e4e97e6e)



2. A break statement is one of the various flow control statements in the Python programming language. This statement is used to stop the execution of loops (such as for or while) suddenly, even if the loop conditions are still met.

Sample source code;
for i in "Daniel Adless":
    if i == " ":
        break
    print(i)

![fo2](https://github.com/DanielAdless/Python-Minggu-Kedua/assets/145754190/ba13fed0-2b38-4f3c-84a2-e387bb7acf86)



3. A continuous statement is a flow control statement in the Python programming language. This statement is used to continue loop execution when certain conditions are met, without running the code underneath it in the loop at the time iteration.
Sample source code;
for i in range(1, 6):
    if i == 3:
        continue  
    print("Iterasi ke-", i)

![fo4](https://github.com/DanielAdless/Python-Minggu-Kedua/assets/145754190/9ec295be-5c73-4a79-951b-a76b72b4b29e)





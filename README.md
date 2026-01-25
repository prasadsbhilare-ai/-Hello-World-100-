print("Hello, World!")
print('Hello, World!')
msg = "Hello, World!"
print(msg)
print(str("Hello, World!"))
print(f"Hello, World!")
print("{}{}".format("Hello, ", "World!"))
print("%s" % "Hello, World!")
print("Hello,", "World!")
print("Hello, World!", end="")
print("Hello, World!\n")
21–40: Functions & Classes
def hello():
    print("Hello, World!")
hello()
(lambda: print("Hello, World!"))()
class Hello:
    def say(self):
        print("Hello, World!")
Hello().say()
def hello(msg="Hello, World!"):
    print(msg)
hello()
print((lambda x: x)("Hello, World!"))
def hello(): return "Hello, World!"
print(hello())
class Hello:
    def __str__(self):
        return "Hello, World!"
print(Hello())
callable(print)("Hello, World!")
(getattr(__builtins__, "print"))("Hello, World!")
exec("print('Hello, World!')")
41–60: Modules & Standard Library
import sys
sys.stdout.write("Hello, World!")
import os
os.write(1, b"Hello, World!")
from sys import stdout
stdout.write("Hello, World!")
import logging
logging.warning("Hello, World!")
import pprint
pprint.pprint("Hello, World!")
import json
print(json.dumps("Hello, World!"))
import textwrap
print(textwrap.fill("Hello, World!"))
import platform
print("Hello, World!")
import builtins
builtins.print("Hello, World!")
__import__("sys").stdout.write("Hello, World!")
61–80: Creative / Weird Python
print(*["Hello, World!"])
print("".join(["Hello", ", ", "World!"]))
print(bytes("Hello, World!", "utf-8").decode())
print(chr(72)+"ello, World!")
print("Hello, World!"[::-1][::-1])
print("HELLO, WORLD!".title())
print("hello, world!".upper())
print("Hello, World!".replace("World", "World"))
print("Hello, {}".format("World!"))
print(f"{'Hello'}, {'World!'}")
eval("print('Hello, World!')")
print((True and "Hello, World!"))
print([ "Hello, World!" ][0])
print({"msg": "Hello, World!"}["msg"])
print(next(iter(["Hello, World!"])))
print(min(["Hello, World!"]))
print(max(["Hello, World!"]))
print(sum([[*"Hello, World!"]], []))
print("Hello, World!" if 1 else "")
print((1, "Hello, World!")[1])
print(dict(a="Hello, World!")["a"])
print(set(["Hello, World!"]).pop())
print(list(("Hello, World!",))[0])
print("Hello, World!".encode().decode())
print(open(__file__).read() and "Hello, World!")
try: raise Exception("Hello, World!")
except Exception as e: print(e)
print("Hello, World!" * 1)
print("Hello, World!"[:])
print("Hello, World!"[::1])
print("".join(map(str, ["Hello, World!"])))

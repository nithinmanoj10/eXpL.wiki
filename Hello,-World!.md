Let's run our first program - `hello_world.expl`

Run the following to enter the compilers directory
```
cd xsm_expl/eXpL
```
Inside the `eXpL` directory, you will another directory named `Input_Files`. This is were the all your programs live. The compiler comes with the `hello_world.expl` program already written.
```
int main() {
    begin
        write("Hello World");
        return 1;
    end;
}
```
While still inside the `eXpL` directory, run the following to compile and run `hello_world.expl`
```
./silc hello_world
```
You should get this output
```
⏳ Compiling hello_world.expl

✅ Successfully Compiled: Target code saved in target.xsm
🚀 Running target.xsm
Hello World
Machine is halting.
```
🎉 Yaaay! `hello_world.expl` runs properly and you are all ready to continue using eXpL
There are two primitive types provided by eXpL - integers and string literals

## Integers

Integers are declared using the ```int``` keyword before the variable(s) name inside the ```global decl``` block and the ```local decl``` block.

```
decl
    int num, temp;  // integers num and temp declared globally
enddecl

int main() {
    decl
        int sum;    // integer sum declared locally within main()
    enddecl

    begin
        sum = 10;
        // --- snip ---

        return 1;
    end;
}
```

## String Literals

String variables are declared using the ```str``` keyword.

```
int main() {
    decl
        str message;    // string message declared locally within main()
    enddecl

    begin
        message = "Hello, world!";
        // --- snip ---

        return 1;
    end;
}
```
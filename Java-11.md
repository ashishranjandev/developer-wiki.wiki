Before

```
javac Hello.java
java Hello
```

Now 

```
java Hello.java
```

Execute scripts

Create a file hello (no .java extension needed):

```
#!/usr/bin/java --source 11
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}

or

#!/usr/bin/java --source 11
System.out.println("Hello from Java script!");
```
Run it

```
chmod +x hello
./hello
```



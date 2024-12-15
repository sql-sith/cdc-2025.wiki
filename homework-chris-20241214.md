Put your homework here. Do NOT change the document's title (`homework chris 20241214` in this example). 

If I use Markdown (the default), I can include `inline code` or code blocks like the following Java class I wrote, extra special just for Tristan. However, I think there may be some problems with this class.

```java
public class HelloWorld { 
    public static String message = "Hello, World!"; 

    static { 
        System.out.println("Static block executed!"); 
    }

    public HelloWorld() { 
        System.out.println("Constructor called!");
    }

    public static void main(String[] args) { 
        method HelloWorld hw = new HelloWorld(); 
        hw.printMessage(); 
    }

    public void printMessage() { 
        System.out.println(message); 
    } 
}
```
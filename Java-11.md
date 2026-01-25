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

```mermaid
sequenceDiagram
    participant Client
    participant Server

    note over Client, Server: === TLS 1.2 Handshake (Older) ===
    Client->>Server: 1. Client Hello
    Server->>Client: 2. Server Hello + Certificate
    Client->>Server: 3. Client Key Exchange
    Server->>Client: 4. Server Finished
    Note over Client, Server: 🔒 Secure Connection Established (2 Round Trips)
    Client->>Server: Application Data (Encrypted)

    note over Client, Server: === TLS 1.3 Handshake (New in Java 11) ===
    Client->>Server: 1. Client Hello + Key Share
    Server->>Client: 2. Server Hello + Key Share + Finished
    Note over Client, Server: 🔒 Secure Connection Established (1 Round Trip)
    Client->>Server: Application Data (Encrypted)
```


Thanks for catching that! You are absolutely right—**Local-Variable Syntax for Lambda Parameters (JEP 323)** is a distinct and important feature in Java 11 that I should have included.

Here are your complete, updated notes with that addition integrated.

---

# Java 11: Key Features & Upgrades

## 1. API & Syntax Improvements 💻

### The New HTTP Client (`java.net.http`)

* **Standardized:** Replaces the legacy `HttpURLConnection`.
* **Fluent API:** Uses a builder pattern for cleaner code.
* **Synchronous & Asynchronous:** Supports both `send()` (blocking) and `sendAsync()` (non-blocking).
* **Example:**
```java
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://example.com"))
        .GET()
        .build();
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

```



### Local-Variable Syntax for Lambdas (JEP 323)

* **The Change:** You can now use `var` in lambda parameters.
* **Why?** To allow **annotations** on parameters while maintaining type inference. (You cannot annotate an implicit parameter like `x`, but you can annotate `var x`).
* **Example:**
```java
// Java 11 allows this:
(@Nonnull var x, @Nullable var y) -> x.process(y)

```



### New String Methods

Java 11 added utility methods to `String` to handle whitespace and lines more effectively.

* **`strip()`:** Removes whitespace from both ends. Unlike `trim()`, it is **Unicode-aware** (removes fancy whitespace).
* **`isBlank()`:** Returns `true` if the string is empty or contains only whitespace.
* **`lines()`:** Returns a `Stream<String>` of lines extracted from the text, handling different line endings (`\n`, `\r`, etc.) automatically.

### Single-File Source Code Programs

* You can run a Java file directly without compiling it first.
* **Command:** `java MyScript.java`
* Great for scripting and quick prototyping.

---

## 2. Under the Hood (Internals) ⚙️

### Garbage Collection (Experimental)

* **ZGC (The Z Garbage Collector):** Designed for low latency (sub-10ms pauses) on massive heaps (TB size). Does the work concurrently.
* **Epsilon (The No-Op Collector):** Handles memory allocation but **never** reclaims it. Useful for performance testing or extremely short-lived jobs.

### Java Flight Recorder (JFR) ✈️

* **What is it?** A profiling and monitoring framework built into the JVM.
* **Benefit:** Records events (GC, I/O, Thread latencies) with extremely low overhead (<1%).
* **Change:** Previously commercial, now open-source and free in OpenJDK 11.

### Nest-Based Access Control 🪹

* **Concept:** Allows classes in the same "nest" (like Outer and Inner classes) to access each other's private members without the compiler creating hidden "bridge methods".
* **Benefit:** Cleaner reflection and better security.

---

## 3. Security & Networking 🔒

### TLS 1.3 Support

* **Speed:** Reduces the connection handshake to just **1 Round Trip** (down from 2), making secure connections faster.
* **Security:** Removes older, weak algorithms. Enabled by default.

### ChaCha20 & Poly1305

* **Usage:** A new cipher suite (`Cipher.getInstance("ChaCha20-Poly1305")`).
* **Benefit:** High performance on mobile/IoT devices that lack hardware acceleration for AES.
* **ChaCha20:** Fast stream encryption.
* **Poly1305:** Data integrity (authentication).



### Default Root Certificates

* **The Fix:** OpenJDK builds now ship with a standard set of Root Certificates (from the Mozilla Root Program).
* **Result:** Fresh installations trust standard websites immediately without "PKIX path building failed" errors.

---


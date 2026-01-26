# ☕ Java 12: The Complete Guide

## 1. Syntax Changes (Language Updates) 🛠️

### Switch Expressions (Preview Feature) 🏹

Java 12 revolutionized the `switch` statement, turning it into an expression that can return values. This eliminates "fall-through" bugs and reduces boilerplate.

**Pre-Java 12 (The Verbose Way)**
You had to declare a variable outside, assign it repeatedly, and manually `break`.

```java
enum Day { MONDAY, TUESDAY, WEDNESDAY, SUNDAY }

Day day = Day.MONDAY;
String type = ""; // 1. Must declare outside

switch (day) {
    case MONDAY:
    case TUESDAY:
    case WEDNESDAY:
        type = "Work"; // 2. Repeated assignment
        break;         // 3. Easy to forget (Fall-through risk!)
    case SUNDAY:
        type = "Rest";
        break;
    default:
        throw new IllegalArgumentException("Invalid day: " + day);
}

```

**Java 12 (The Arrow Syntax)**
The switch returns a value directly. The logic flows cleanly without risk of falling through to the wrong case.

```mermaid
graph LR
    Input(Input: Day) --> Switch{Switch Expression}
    Switch -- MONDAY, TUESDAY, WEDNESDAY --> Res1["Work"]
    Switch -- SUNDAY --> Res2["Rest"]
    Switch -- Default --> Res3[Exception]
    Res1 --> Final[Assign to 'type']
    Res2 --> Final
    Res3 --> Final

```

```java
Day day = Day.MONDAY;

// 1. Assign result directly
String type = switch (day) {
    case MONDAY, TUESDAY, WEDNESDAY -> "Work"; // 2. Multiple labels, one line
    case SUNDAY -> "Rest";                     // 3. No break needed!
    default -> throw new IllegalArgumentException("Invalid day: " + day);
};

```

---

## 2. API Improvements 🌊

### The `teeing()` Collector

A new Stream collector that acts like a pipe "T-joint," allowing you to collect data in two different directions at once and merge the results.

```mermaid
graph LR
    Stream(Input Stream) --> Teeing{Teeing Collector}
    Teeing --> Col1[Collector 1: Sum]
    Teeing --> Col2[Collector 2: Average]
    Col1 --> Merger(Merger Function)
    Col2 --> Merger
    Merger --> Final[Final Result]

```

**Pre-Java 12 (The Two-Pass Way)**
To get a Sum and Average, you often had to process the stream twice.

```java
List<Integer> salaries = List.of(50000, 60000, 75000);

// Pass 1: Get the Sum
int sum = salaries.stream().mapToInt(i -> i).sum();

// Pass 2: Get the Average
double avg = salaries.stream().mapToInt(i -> i).average().orElse(0);

```

**Java 12 (The Teeing Way)**
Process once, get both results.

```java
import static java.util.stream.Collectors.*;

String result = salaries.stream().collect(teeing(
    summingInt(i -> i),        // Collector 1 (Sum)
    averagingInt(i -> i),      // Collector 2 (Average)
    (s, a) -> "Total: " + s + ", Avg: " + a // Merger
));

```

### Compact Number Formatting 🔢

Standard support for "social media style" numbers (e.g., "1K", "2M").

**Pre-Java 12 (The Manual Way)**
Requires complex logic or math.

```java
long likes = 25000;
String output = (likes / 1000) + "K"; // "25K" (Imprecise, requires manual if/else)

```

**Java 12 (The Standard Way)**

```java
NumberFormat fmt = NumberFormat.getCompactNumberInstance(
    Locale.US, NumberFormat.Style.SHORT
);
String output = fmt.format(25000); // Returns "25K"

```

### String Indentation 📑

Useful for formatting generated code or multi-line strings.

**Java 12**

```java
String html = "<html>\n<body>";
String indented = html.indent(4); // Adds 4 spaces to the start of every line

```

### File Mismatch 📁

Finds the exact byte position where two files differ.

```java
long mismatch = Files.mismatch(Path.of("fileA.txt"), Path.of("fileB.txt"));
// Returns -1 if identical, or the index of the first different byte.

```

---

## 3. Under the Hood (Internals & Performance) ⚙️

### Shenandoah GC (Experimental) 🧹

**Old Way:** Pause times increased as heap size increased. Large heaps meant large pauses.
**Java 12:** Shenandoah performs concurrent compaction. Pause times are minimal (<10ms) and **independent** of heap size (2GB or 200GB = same pause).

```mermaid
sequenceDiagram
    participant App as Java App Threads
    participant GC as Shenandoah GC
    App->>App: Running
    App->>GC: Concurrent Mark (App keeps running)
    GC->>GC: Marking Objects...
    App->>GC: Concurrent Evacuation (App keeps running)
    GC->>GC: Moving Objects (Compaction)...
    Note over App, GC: Pause times are tiny (<10ms)

```

### G1 GC Improvements 🧠

* **Old Way:** Once G1 started a collection cycle, it was committed to finishing it, even if it exceeded the user's max pause time target.
* **Java 12:** G1 can **abort** the optional part of a collection mid-cycle if it's taking too long, strictly adhering to pause time targets.
* **Bonus:** G1 now actively returns unused heap memory to the Operating System when idle (saving cloud costs).

### Default CDS Archives 📦

* **Old Way:** Developers had to manually run `java -Xshare:dump` to create a Class Data Sharing archive.
* **Java 12:** The JDK ships with a pre-generated CDS archive for core classes, speeding up startup time automatically.

---

How do those diagrams look to you? If they help clarify things, we can definitely keep using them!

Are you ready to jump into **Java 13** and tackle **Text Blocks**?
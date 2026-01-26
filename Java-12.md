
### ⚙️ Deep Dive: Java 12 Internal Changes

#### 1. Shenandoah GC (Experimental)

**The Problem:** Traditional Garbage Collectors (like Parallel or G1) have pause times that tend to grow as your Heap size grows. Cleaning a 100GB heap takes much longer than a 2GB heap.

**Pre-Java 12 (The Scaling Pause)**

* **Behavior:** You have a massive 50GB heap. When the GC kicks in to compact memory (move objects around), it freezes the application.
* **Result:** A "Stop-the-World" pause that might last 200ms or even seconds, causing lag spikes for users.

**Java 12 (The Shenandoah Way)**

* **Behavior:** Shenandoah does the heavy lifting (compaction) **concurrently** (at the same time your application runs).
* **Result:** Pause times drop to extremely low levels (<10ms) and **do not scale with heap size**. A 200GB heap has roughly the same tiny pause as a 2GB heap.
* **Usage:**
```bash
java -XX:+UnlockExperimentalVMOptions -XX:+UseShenandoahGC -jar myapp.jar

```



#### 2. G1 GC: Abortable Mixed Collections

**The Problem:** Sometimes G1 (the default collector) bites off more than it can chew. It starts cleaning a region of memory, aiming for a 50ms pause, but discovers it's too messy and takes 200ms instead, freezing your app.

**Pre-Java 12 (The "Committed" Way)**

* **Behavior:** Once G1 started a "Mixed Collection" cycle, it **had** to finish it.
* **Scenario:** If the collection took longer than expected, G1 kept going, ignoring your `-XX:MaxGCPauseMillis` target.
* **Consequence:** Unpredictable latency spikes.

**Java 12 (The "Abortable" Way)**

* **Behavior:** G1 breaks the collection set into "Mandatory" and "Optional" parts.
* **Scenario:** If the Mandatory part takes too long, G1 **aborts** the Optional part and stops the collection immediately.
* **Consequence:** It respects your pause time targets much more strictly.

#### 3. Default CDS Archives

**The Problem:** Java applications can be slow to start because the JVM has to load and verify thousands of core classes (`String`, `Integer`, `ArrayList`) every time.

**Pre-Java 12 (The Manual Way)**
To speed up startup using Class Data Sharing (CDS), you had to run a complex command to generate the archive yourself.

```bash
# Old way: You had to run this manually to create the archive
java -Xshare:dump

```

**Java 12 (The Automatic Way)**

* **Behavior:** The JDK build process generates a CDS archive for the core classes automatically.
* **Result:** You get faster startup times out of the box with zero configuration.

```bash
# No extra steps needed. It just works.
java -jar myapp.jar

```

---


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
The switch returns a value directly.

```java
Day day = Day.MONDAY;

// 1. Assign result directly
String type = switch (day) {
    case MONDAY, TUESDAY, WEDNESDAY -> "Work"; // 2. Multiple labels, one line
    case SUNDAY -> "Rest";                     // 3. No break needed!
    default -> throw new IllegalArgumentException("Invalid day: " + day);
};

```

## 2. API Improvements 🌊

### The `teeing()` Collector

A new Stream collector that acts like a pipe "T-joint," allowing you to collect data in two different directions at once and merge the results.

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

**Pre-Java 12**
Manual string manipulation/looping.

```java
String html = "<html>\n<body>";
// Requires splitting and appending spaces manually

```

**Java 12**

```java
String html = "<html>\n<body>";
String indented = html.indent(4); // Adds 4 spaces to the start of every line

```

### File Mismatch 📁

Finds the exact byte position where two files differ.

**Java 12**

```java
long mismatch = Files.mismatch(Path.of("fileA.txt"), Path.of("fileB.txt"));
// Returns -1 if identical, or the index of the first different byte.

```

## 3. Under the Hood (Internals & Performance) ⚙️

### Shenandoah GC (Experimental) 🧹

* **Old Way:** Pause times increased as heap size increased. Large heaps meant large pauses.
* **Java 12:** Shenandoah performs concurrent compaction. Pause times are minimal (<10ms) and **independent** of heap size (2GB or 200GB = same pause).

### G1 GC Improvements 🧠

* **Old Way:** Once G1 started a collection cycle, it was committed to finishing it, even if it exceeded the user's max pause time target.
* **Java 12:** G1 can **abort** the optional part of a collection mid-cycle if it's taking too long, strictly adhering to pause time targets.
* **Bonus:** G1 now actively returns unused heap memory to the Operating System when idle (saving cloud costs).

### Default CDS Archives 📦

* **Old Way:** Developers had to manually run `java -Xshare:dump` to create a Class Data Sharing archive.
* **Java 12:** The JDK ships with a pre-generated CDS archive for core classes, speeding up startup time automatically.
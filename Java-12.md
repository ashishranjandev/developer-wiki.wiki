# Java 12: Key Features & Upgrades

## 1. Syntax & Language (JEP 325 Preview) 🏹

### Switch Expressions

* **Arrow Syntax (`->`):** Runs only the code to the right of the arrow. No fall-through.
* **Expression:** The switch can now **return a value**.
* **Multiple Labels:** You can combine cases: `case MONDAY, FRIDAY -> ...`
* **Example:**
```java
int score = switch (grade) {
    case "A" -> 4;
    case "B" -> 3;
    default -> 0;
};

```



## 2. Stream API Improvements 🌊

### The `teeing()` Collector

* **Purpose:** Collects data in two different directions at once (e.g., Sum and Average) and merges the results.
* **Mechanism:** Takes three arguments:
1. Collector 1 (Left downstream)
2. Collector 2 (Right downstream)
3. Merger Function (Combines the two results)



## 3. String & Formatting Utilities 🎨

### Compact Number Formatting

* **Purpose:** Formats large numbers into human-readable short forms.
* **Usage:** `NumberFormat.getCompactNumberInstance(Locale.US, Style.SHORT).format(1000)` -> `"1K"`

### String Indentation

* **Method:** `str.indent(int n)`
* **Result:** Adds `n` spaces to the beginning of every line in the string. Useful for formatting generated code or text blocks.

## 4. Under the Hood (Internals) ⚙️

### Shenandoah GC (Experimental)

* A low-pause garbage collector that performs compaction concurrently with the running Java program.
* Pause times are minimal and do not increase with heap size.

### G1 GC Improvements

* **Abortable Collections:** G1 can stop a collection cycle if it takes too long, ensuring it meets user-defined pause targets.
* **Memory Return:** G1 actively returns unused memory to the OS during idle periods, saving resources in cloud environments.

### Default CDS Archives

* Java 12 builds a Class Data Sharing archive for core classes by default.
* **Benefit:** Significantly improves startup time for all applications immediately after installation.

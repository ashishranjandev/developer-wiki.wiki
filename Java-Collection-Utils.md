Converting Java Iterable to Collection

```java
List<String> result = IterableUtils.toList(iterable);

List<String> result = IteratorUtils.toList(iterator);
```

Sorting Collections

```java
list.sort(Comparator.comparing(AnObject::getAttr));
```

Get Count
```java
long i = response.getNodes()
                 .stream()
                 .filter(node -> node.getId() != null)
                 .peek(node -> node.setValue("This is the id: " + node.getId()))
                 .count();
```
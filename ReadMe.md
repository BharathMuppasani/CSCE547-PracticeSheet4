# LINQ Comprehensive Practice Worksheet

Welcome! This worksheet is based on **LINQ (Language Integrated Query)** in C#. The focus is on **core LINQ concepts**—filtering, sorting, projecting, and combining conditions—reinforced through **guided practice (Q1–Q5)** and **independent practice (Q6–Q10)**.

By the end, you should be able to:

* Write LINQ queries using both **query syntax** and **method syntax**.
* Filter, sort, and transform data using LINQ operators.
* Apply multiple LINQ operations together in a single query.

---

## ⚙️ Required Imports

Before running any of the examples, include the following namespaces:

```csharp
using System;
using System.Linq;
using System.Collections.Generic;
```

---

## Theme A (Q1–Q5): In-Class Practice — Learning the Core LINQ Patterns

### 1) Simple Filtering (Where)

Use LINQ **query syntax** to find all even numbers in an integer array.

```csharp
using System;
using System.Linq;

public class Program
{
    public static void Main()
    {
        int[] numbers = { 2, 5, 8, 11, 14, 17, 20 };

        var evens = from n in numbers
                    where n % 2 == 0
                    select n;

        Console.WriteLine("Even numbers: " + string.Join(", ", evens));
    }
}
```

**Focus:** Use `where` to filter data in a query expression.

**Expected Output:**

```
Even numbers: 2, 8, 14, 20
```

---

### 2) Sorting Data (OrderBy / OrderByDescending)

Sort an array of names alphabetically (A–Z) and in reverse (Z–A) using **method syntax**.

```csharp
using System;
using System.Linq;

public class Program
{
    public static void Main()
    {
        string[] names = { "Zoe", "Alex", "John", "Mia" };

        var ascending = names.OrderBy(n => n);
        var descending = names.OrderByDescending(n => n);

        Console.WriteLine("A-Z: " + string.Join(", ", ascending));
        Console.WriteLine("Z-A: " + string.Join(", ", descending));
    }
}
```

**Focus:** Use `OrderBy` and `OrderByDescending` to organize sequences.

**Expected Output:**

```
A-Z: Alex, John, Mia, Zoe
Z-A: Zoe, Mia, John, Alex
```

---

### 3) Transforming Data (Select)

Use **Select** to project names into uppercase.

```csharp
using System;
using System.Linq;

public class Program
{
    public static void Main()
    {
        string[] names = { "Alice", "Bob", "Charlie" };
        var upper = names.Select(n => n.ToUpper());

        Console.WriteLine(string.Join(", ", upper));
    }
}
```

**Focus:** Use `Select` to transform each element of a collection.

**Expected Output:**

```
ALICE, BOB, CHARLIE
```

---

### 4) Grouping Data (GroupBy)

Group a list of products by their category and print each category with its items.

```csharp
using System;
using System.Linq;

public class Program
{
    public static void Main()
    {
        var products = new[]
        {
            new { Name = "Apple",  Category = "Fruit" },
            new { Name = "Carrot", Category = "Vegetable" },
            new { Name = "Banana", Category = "Fruit" },
            new { Name = "Broccoli", Category = "Vegetable" }
        };

        var grouped = from p in products
                      group p by p.Category;

        foreach (var g in grouped)
        {
            Console.WriteLine($"Category: {g.Key}");
            foreach (var item in g)
                Console.WriteLine($"  {item.Name}");
        }
    }
}
```

**Focus:** Use `group by` in query syntax to aggregate items by key.

**Expected Output:**

```
Category: Fruit
  Apple
  Banana
Category: Vegetable
  Carrot
  Broccoli
```

---

### 5) Flattening Nested Collections (SelectMany)

Flatten a nested list of pet owners and their pets, then filter pets starting with "S" and project owner/pet pairs.

```csharp
using System;
using System.Linq;

public class Program
{
    public static void Main()
    {
        var owners = new[]
        {
            new { Name = "Higa",  Pets = new[] { "Scruffy", "Sam" } },
            new { Name = "Price", Pets = new[] { "Diesel" } },
            new { Name = "Ashkenazi", Pets = new[] { "Walker", "Sugar" } }
        };

        var flattened = owners
            .SelectMany(o => o.Pets, (o, p) => new { o.Name, Pet = p })
            .Where(op => op.Pet.StartsWith("S"))
            .OrderBy(op => op.Name)
            .ThenBy(op => op.Pet);

        foreach (var op in flattened)
            Console.WriteLine($"{op.Name} owns {op.Pet}");
    }
}
```

**Focus:** Use `SelectMany` to flatten nested sequences; combine with `Where` and `OrderBy`.

**Expected Output:**

```
Ashkenazi owns Sugar
Higa owns Sam
Higa owns Scruffy
```

---

## Theme B (Q6–Q10): Independent Practice — Reinforcing the Same Concepts

(Q6–Q10): Independent Practice — Reinforcing the Same Concepts

### 6) Filtering Practice (Where)

Use LINQ to filter numbers divisible by 3 from `{3, 6, 9, 10, 12, 15, 17}`.

**Focus:** Reinforce simple filtering using `Where`.

**Expected Output:**

```
3, 6, 9, 12, 15
```

---

### 7) Sorting Practice (OrderByDescending)

Sort an array of integers `{4, 1, 7, 3, 9, 2}` in descending order.

**Focus:** Reinforce sorting with `OrderByDescending`.

**Expected Output:**

```
9, 7, 4, 3, 2, 1
```

---

### 8) Transformation Practice (Select)

Convert the following lowercase strings to uppercase using LINQ: `{"dog", "cat", "bird"}`.

**Focus:** Reinforce transformation using `Select`.

**Expected Output:**

```
DOG, CAT, BIRD
```

---

### 9) Compound Filtering Practice (Where)

Filter numbers greater than 10 and less than 30 from `{5, 12, 18, 30, 45}`.

**Focus:** Reinforce combining multiple conditions in a `where` clause.

**Expected Output:**

```
12, 18
```

---

### 10) Combined Practice (Where + Select + OrderBy)

From `{25, 10, 40, 5, 30}`, filter numbers greater than 10, square them, and sort results ascending.

**Focus:** Apply multiple LINQ operations together.

**Expected Output:**

```
100, 900, 1600
```

---

## Hints and Notes

### 1. Syntax Patterns

* **Query syntax:** starts with `from`, ends with `select`.
* **Method syntax:** uses chained calls like `.Where().Select().OrderBy()`.

### 2. Common LINQ Operators

* `Where` — filter elements.
* `Select` — transform elements.
* `OrderBy`, `OrderByDescending` — sort results.
* Combine them to shape data flexibly.

### 3. Quick Tips

* Always import `System.Linq`.
* LINQ works on any type implementing `IEnumerable<T>`.
* Queries are **lazy**—they execute when iterated.

---

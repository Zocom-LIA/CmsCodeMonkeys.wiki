#### Overview

The **`ArrayExtensions`** class in **CodeMonkeys CMS** provides an extension method for arrays that allows developers to find the index of an element in an array based on a specific condition. This functionality is encapsulated in the `FindIndex` method, which extends the functionality of the built-in array types.

---

### Key Responsibilities

1. **Array Index Search**:
   - Provides a method to search for an element in an array that matches a given predicate and returns the index of the first match.

2. **Custom Extension Method**:
   - Extends the standard **`Array`** class in **C#** to include additional functionality, making it easier to work with arrays.

---

### Method Details

#### `FindIndex<T>` Method

The `FindIndex<T>` method is a generic extension method that works on arrays of any type (`T`). It accepts a **`Predicate<T>`** delegate, which defines the condition that each element in the array will be tested against.

##### Method Signature:

```csharp
public static int FindIndex<T>(this T[] array, Predicate<T> match)
```

##### Parameters:
- **`T[] array`**: The array to search. This can be any type of array.
- **`Predicate<T> match`**: A delegate that represents a method to define the condition for finding the element.

##### Return Value:
- **`int`**: The index of the first element that matches the condition. If no element is found, it returns `-1`.

---

### Code Example

```csharp
public static int FindIndex<T>(this T[] array, Predicate<T> match)
{
    if (array == null)
        throw new ArgumentNullException(nameof(array)); // If the array is null, throw an exception

    if (match == null)
        throw new ArgumentNullException(nameof(match)); // If the match predicate is null, throw an exception

    // Loop through the array and check each element against the match predicate
    for (int i = 0; i < array.Length; i++)
    {
        if (match(array[i])) return i; // Return the index if the element matches
    }

    return -1; // Return -1 if no matching element is found
}
```

---

### Example Usage

#### 1. **Basic Usage Example**

```csharp
string[] fruits = { "Apple", "Banana", "Cherry", "Date" };
int index = fruits.FindIndex(fruit => fruit == "Cherry");

Console.WriteLine(index); // Output: 2 (index of "Cherry")
```

#### 2. **Handling No Match**

```csharp
string[] fruits = { "Apple", "Banana", "Cherry", "Date" };
int index = fruits.FindIndex(fruit => fruit == "Mango");

Console.WriteLine(index); // Output: -1 (no match found)
```

---

### Error Handling

- **`ArgumentNullException`**: The method throws an exception if either the array or the match predicate is `null`.
  - **`array`**: If the input array is `null`, an **`ArgumentNullException`** is thrown.
  - **`match`**: If the predicate used to match elements is `null`, an **`ArgumentNullException`** is thrown.

---

### Conclusion

The **`ArrayExtensions`** class provides an additional utility for working with arrays in **CodeMonkeys CMS**. The **`FindIndex`** method offers an efficient and easy way to search for elements within an array based on custom conditions, enhancing the usability of array types in C#.
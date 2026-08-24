# Reassigning the Loop Variable

The loop variable is a variable like any other. Reassigning the loop variable does not change the original iterable values.

```py-cell
my_list = [1, 2, 4, 5]
for item in my_list:
    item = item + 1
    print(item)
print(my_list)
```

# Mutating a Referenced Mutable Object

If the loop variable refers to a mutable object (like a list), in-place changes affect the original structure.

```py-cell
outer_list = [[1, 2], [4, 3]]
for inner_list in outer_list:
    inner_list[0] = inner_list[1] +1 # This will update the list
    inner_list = 1 # This will reassign the variable, but leave the list unchanged
print(outer_list)
```

# Length of Last Word

## Problem Statement
Given a string `s` consisting of words and spaces, return the **length of the last word** in the string.

A **word** is a maximal substring consisting of **non-space characters only**.

---

## Example

### Example 1
Input:
```
s = "Hello World"
```

Output:
```
5
```

Explanation:  
The last word is `"World"` and its length is **5**.

---

### Example 2
Input:
```
s = "   fly me   to   the moon  "
```

Output:
```
4
```

Explanation:  
The last word is `"moon"` and its length is **4**.

---

## Approach

1. Split the string using `" "` as the delimiter.
2. Store the result in an array of words.
3. Traverse the array from the end.
4. Skip empty strings caused by multiple spaces.
5. Return the length of the first non-empty word found.

---

## Java Implementation

```java
class Solution {
    public int lengthOfLastWord(String s) {
        
        String[] words = s.split(" ");

        for(int i = words.length - 1; i >= 0; i--){
            if(!words[i].equals("")){
                return words[i].length();
            }
        }

        return 0;
    }
}
```

---

## Complexity Analysis

**Time Complexity:**  
O(n)

**Space Complexity:**  
O(n)

---

## Constraints

- `1 ≤ s.length ≤ 10⁴`
- `s` consists of English letters and spaces.

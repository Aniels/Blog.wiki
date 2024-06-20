## Should the function modify the original variables?

During software development, it is common to pass variables to a function as parameters. However, there is an ongoing debate about whether we should modify the original variables themselves. Here are several points to consider in this discussion.

### 1. Predictability and Readability

Modifying the original parameters can make the code harder to understand and debug, especially in large projects. Functions that have side effects (i.e., functions that modify the state of their input parameters) can lead to unexpected behavior, making the code's behavior difficult to predict.

### 2. Function Purity

Pure functions are functions without side effects. Their output depends solely on the input parameters, and they do not modify any external state. Pure functions are easier to test and reuse, which is why many functional programming languages encourage their use.

### 3. Performance Considerations

In some cases, modifying the original parameters can improve performance. For example, when dealing with large data structures, avoiding data copying can save memory and computational resources. However, this requires balancing code readability and performance.

### Mitigation Measures - API Design

When designing APIs, consider the user experience. If a function modifies input parameters, it might confuse the users. Therefore, clear documentation, well-defined interface design and the comment ate the calligng place are crucial.

### Examples

In Python, if you want to avoid modifying the original parameters, you can use a copy:

```python
def modify_list(my_list):
    new_list = my_list[:]
    new_list.append(4)
    return new_list

lst = [1, 2, 3]
new_lst = modify_list(lst)
print(lst)  # Output: [1, 2, 3]
print(new_lst)  # Output: [1, 2, 3, 4]

```

In C++, you can avoid modifying the original parameters by passing constant parameters:

```cpp
#include <iostream>
#include <vector>

void modifyVector(const std::vector<int>& vec) {
    // Cannot modify the contents of vec
}

int main() {
    std::vector<int> vec = {1, 2, 3};
    modifyVector(vec);
    // vec remains {1, 2, 3}
    return 0;
}

```

### Conclusion

In conclusion, whether to modify the original parameters depends on the specific requirements. In most cases, to ensure code readability and maintainability, it is advisable to avoid modifying the original parameters. However, in certain scenarios, such as performance optimization, modifications might be necessary, but they should be clearly documented.

---

## 函數是否應該修改原始參數的本體？

在軟體開發中，傳遞變數作為函數的參數是很常見的。然而，是否應該修改原始變數本身存在爭議。以下是幾個考慮因素：

### 1. 可預測性和可讀性

修改原始參數的本體可能會讓代碼難以理解和調試，特別是在大型項目中。函數的副作用（即函數修改了輸入參數的狀態）可能會導致意料之外的行為，使代碼的行為難以預測。

### 2. 函數純度

純函數是一種沒有副作用的函數，輸出僅依賴於輸入參數，並且不會修改任何外部狀態。純函數更容易測試和重用，這也是為什麼許多函數式編程語言鼓勵使用純函數。

### 3. 性能考慮

在某些情況下，修改原始參數的本體可以提高性能。例如，在處理大數據結構時，避免拷貝數據可以節省內存和計算資源。然而，這需要在代碼可讀性和性能之間進行權衡。

### 補救措施 - API接口設計與註記

當設計API時，應該考慮用戶的使用體驗。如果函數修改了輸入參數，可能會讓使用者感到困惑。因此，明確的文檔、清晰的接口設計與呼叫處的註記非常重要。

### 範例

在Python中，如果希望避免修改原始參數，可以使用副本：

```python
def modify_list(my_list):
    new_list = my_list[:]
    new_list.append(4)
    return new_list

lst = [1, 2, 3]
new_lst = modify_list(lst)
print(lst)  # 輸出: [1, 2, 3]
print(new_lst)  # 輸出: [1, 2, 3, 4]

```

在C++中，可以通過傳遞常量參數來避免修改原始參數：

```cpp
#include <iostream>
#include <vector>

void modifyVector(const std::vector<int>& vec) {
    // 無法修改 vec 的內容
}

int main() {
    std::vector<int> vec = {1, 2, 3};
    modifyVector(vec);
    // vec 依然是 {1, 2, 3}
    return 0;
}

```

### 總結

總結來說，是否應該避免修改原始參數的本體取決於具體需求。在多數情況下，為了代碼的可讀性和可維護性，避免修改原始參數的本體是一個好的做法。但在特定情況下，如性能優化，可以考慮進行修改，但應該在文檔中明確說明。
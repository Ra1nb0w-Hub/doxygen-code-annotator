---
name: doxygen-code-annotator
description: This skill should be used when the user wants to add Doxygen-style comments to functions in source code files, optimize existing comments, or convert non-Doxygen comments to Doxygen format. Triggers include requests like "add Doxygen comments", "annotate functions", "document this code with Doxygen", "convert comments to Doxygen", or any mention of function documentation, code annotation, or API documentation generation.
---

# Doxygen Code Annotator

为源代码文件中的函数添加、规范化和优化 Doxygen 风格注释。

## 功能概述

此技能能够：
1. **分析函数功能**：理解代码逻辑，准确描述函数行为
2. **生成 Doxygen 注释**：创建符合规范的注释块
3. **优化现有注释**：改进已有的注释质量
4. **转换注释格式**：将非 Doxygen 注释转换为 Doxygen 格式

## 工作流程

### Step 1: 读取目标文件

使用 `read_file` 工具读取需要注释的源代码文件。

### Step 2: 识别函数

识别文件中的所有函数定义，包括：
- 普通函数
- 类成员函数（构造函数、析构函数、普通方法）
- 模板函数/泛型函数
- 异步函数
- Getter/Setter 方法

### Step 3: 分析每个函数

对每个函数进行以下分析：
- **函数目的**：这个函数做什么？
- **输入参数**：每个参数的类型、用途、约束条件
- **返回值**：返回值的含义（不仅是类型）
- **副作用**：是否修改全局状态、文件、数据库等
- **异常**：可能抛出的异常及条件
- **前置/后置条件**：调用前后的状态要求

### Step 4: 生成或优化注释

根据分析结果：
- **无注释函数**：生成完整的 Doxygen 注释
- **有注释函数**：
  - 符合规范 → 检查是否可以优化
  - 不符合规范 → 转换为标准 Doxygen 格式

### Step 5: 应用注释

使用 `replace_in_file` 工具在函数定义前插入或替换注释。

## 支持的语言

- C/C++（主要支持）
- Java
- Python（docstring）
- JavaScript/TypeScript
- C#
- Go
- Rust

## Doxygen 标签使用规范

### 必须包含的标签

| 标签 | 说明 |
|------|------|
| `@brief` | 简短描述（25词以内） |

### 常用可选标签

| 标签 | 使用条件 |
|------|----------|
| `@param` | 函数有参数时，每个参数一条 |
| `@return` | 函数有返回值时 |
| `@retval` | 需要详细说明不同返回值含义时 |
| `@exception` | 可能抛出异常时 |
| `@note` | 有特殊注意事项时 |
| `@warning` | 有使用警告时 |
| `@see` | 参考其他函数/类时 |
| `@tparam` | 模板/泛型函数时 |
| `@pre` | 有前置条件时 |
| `@post` | 有后置条件时 |

## 注释风格规范

### C/C++ Qt 风格（推荐）

```cpp
/**
 * @brief 简短描述
 *
 * 详细描述（可选）
 *
 * @param[in] paramName 参数说明
 * @return 返回值说明
 */
```

### Python docstring 风格

```python
def function(param1, param2):
    """简短描述

    详细描述（可选）

    Args:
        param1: 参数1说明
        param2: 参数2说明

    Returns:
        返回值说明
    """
```

## 注释质量标准

### ✅ 优秀的注释

- **清晰的目的**：`@brief` 一句话说清函数作用
- **完整的参数说明**：每个参数说明用途和约束
- **有意义的返回值**：说明返回值的语义，不只是类型
- **必要的上下文**：前置条件、后置条件、副作用

### ❌ 应避免的

- **无意义的重复**：`@param x x参数`
- **模糊描述**：`@brief 处理数据`（处理什么？）
- **不完整信息**：只写类型不写含义
- **过时信息**：注释与实际代码不符

## 代码片段示例

### 示例 1：未注释函数 → 添加注释

**原始代码：**
```cpp
int calculateTotal(int items[], int count) {
    int sum = 0;
    for (int i = 0; i < count; i++) {
        sum += items[i];
    }
    return sum;
}
```

**添加注释后：**
```cpp
/**
 * @brief 计算整数数组中所有元素的总和
 * @param items 整数数组
 * @param count 数组中元素的数量
 * @return 数组所有元素的累加和
 * @note 如果 count 为 0，返回 0
 */
int calculateTotal(int items[], int count) {
    int sum = 0;
    for (int i = 0; i < count; i++) {
        sum += items[i];
    }
    return sum;
}
```

### 示例 2：普通注释 → Doxygen 转换

**原始代码：**
```cpp
// 将用户名和密码与数据库验证
bool validateUser(const char* username, const char* password);
```

**转换为 Doxygen：**
```cpp
/**
 * @brief 验证用户凭据是否正确
 * @param username 用户名
 * @param password 密码
 * @return 验证成功返回 true，否则返回 false
 * @retval false 用户名不存在或密码错误
 * @retval false 连接数据库失败
 */
bool validateUser(const char* username, const char* password);
```

### 示例 3：优化现有注释

**原始注释（不够完善）：**
```cpp
/**
 * 添加用户
 * @param user 用户对象
 */
bool addUser(User* user);
```

**优化后：**
```cpp
/**
 * @brief 向系统中添加新用户
 * @param[in] user 指向用户对象的指针，包含用户名、邮箱和密码
 * @return 添加成功返回 true
 * @retval false 用户名已存在
 * @retval false 数据库写入失败
 * @exception std::bad_alloc 内存分配失败
 * @note 调用前需确保 user 指针非空
 */
bool addUser(User* user);
```

### 示例 4：Python 函数注释

**原始代码：**
```python
def find_max(numbers):
    return max(numbers)
```

**添加 docstring 后：**
```python
def find_max(numbers):
    """返回数字列表中的最大值

    Args:
        numbers: 包含数字的列表，不能为空

    Returns:
        列表中的最大数字

    Raises:
        ValueError: 当 numbers 为空列表时

    Example:
        >>> find_max([1, 5, 3])
        5
    """
    if not numbers:
        raise ValueError("numbers 不能为空列表")
    return max(numbers)
```

## 注意事项

1. **不要猜测**：如果无法确定函数的具体行为和参数含义，使用保守的通用描述
2. **保持同步**：修改代码时同步更新注释
3. **简洁为美**：避免过度注释，每个函数的注释应精炼
4. **区分层次**：类的公有方法详细注释，内部实现可简化
5. **边界情况**：特别注意边界条件和错误处理

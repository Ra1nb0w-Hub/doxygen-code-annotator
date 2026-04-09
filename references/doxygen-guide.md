# Doxygen 注释规范参考

## 1. 基础语法

Doxygen 支持多种注释风格，最推荐的是 **Qt 风格** 和 **JavaDoc 风格**。

### Qt 风格（推荐用于 C/C++）

```cpp
/**
 * @brief 函数的简短描述
 *
 * 函数的详细描述，可以多行。
 * 可以包含更多细节说明。
 *
 * @param param1 第一个参数说明
 * @param param2 第二个参数说明
 * @return 返回值说明
 * @exception 异常说明 可以抛出什么异常
 */
```

### JavaDoc 风格

```java
/**
 * 函数的简短描述
 *
 * 函数的详细描述
 *
 * @param param1 第一个参数说明
 * @param param2 第二个参数说明
 * @return 返回值说明
 */
```

### 块注释风格（/// 或 //!）

```cpp
/// @brief 简短描述
/// @param x 参数说明
/// @return 返回值说明
int function(int x);
```

## 2. 常用标签

| 标签 | 说明 | 使用场景 |
|------|------|----------|
| `@brief` | 简短描述 | 必填，第一行概述 |
| `@param` | 参数说明 | `@param [in/out] name 描述` |
| `@return` | 返回值 | 函数返回值说明 |
| `@retval` | 返回值类型 | `@retval true 成功` |
| `@exception` | 异常说明 | 可能抛出的异常 |
| `@throws` | 抛出异常 | 与 @exception 同义 |
| `@note` | 注意事项 | 重要提示 |
| `@warning` | 警告信息 | 使用时的警告 |
| `@see` | 参考链接 | 参考其他函数/类 |
| `@since` | 版本信息 | 从哪个版本开始存在 |
| `@deprecated` | 弃用说明 | 已弃用的功能 |
| `@tparam` | 模板参数 | 模板类型参数 |
| `@pre` | 前置条件 | 调用前必须满足的条件 |
| `@post` | 后置条件 | 调用后的状态变化 |

## 3. 常见参数方向

- `@param[in]` 或 `@param [in]` - 输入参数
- `@param[out]` 或 `@param [out]` - 输出参数
- `@param[in,out]` 或 `@param [in,out]` - 输入输出参数

## 4. 多语言支持

### C/C++

```cpp
/**
 * @brief 计算两个整数的和
 * @param a 第一个整数
 * @param b 第二个整数
 * @return 两个整数的和
 */
int add(int a, int b);
```

### Java

```java
/**
 * 计算两个整数的和
 *
 * @param a 第一个整数
 * @param b 第二个整数
 * @return 两个整数的和
 */
public int add(int a, int b) {
    return a + b;
}
```

### Python

Python 使用 docstring，通常放在函数内部：

```python
def add(a, b):
    """计算两个整数的和

    Args:
        a (int): 第一个整数
        b (int): 第二个整数

    Returns:
        int: 两个整数的和
    """
    return a + b
```

### JavaScript/TypeScript

```javascript
/**
 * 计算两个整数的和
 * @param {number} a - 第一个整数
 * @param {number} b - 第二个整数
 * @returns {number} 两个整数的和
 */
function add(a, b) {
    return a + b;
}
```

## 5. 复杂函数注释示例

### 带异常处理的函数

```cpp
/**
 * @brief 打开文件
 * @param filename 要打开的文件名
 * @param mode 打开模式 ("r", "w", "a")
 * @return 文件指针，失败返回 nullptr
 * @exception std::runtime_error 当文件不存在且以读模式打开时
 * @exception std::invalid_argument 当 mode 参数无效时
 */
FILE* openFile(const std::string& filename, const std::string& mode);
```

### 模板函数

```cpp
/**
 * @brief 交换两个变量的值
 * @tparam T 支持任何可赋值的数据类型
 * @param a 第一个变量（会被修改）
 * @param b 第二个变量（会被修改）
 * @note 此函数使用 std::swap 实现
 */
template<typename T>
void swap(T& a, T& b) {
    T temp = a;
    a = b;
    b = temp;
}
```

### 构造函数和析构函数

```cpp
/**
 * @brief 默认构造函数
 * 创建一个空的对象
 */
ClassName();

/**
 * @brief 带参数的构造函数
 * @param value 初始值
 */
explicit ClassName(int value);

/**
 * @brief 析构函数
 * 释放对象占用的资源
 */
~ClassName();
```

## 6. 注释质量指南

### ✅ 好的注释

- **简洁明了**：`@brief` 应该在25个词以内描述函数功能
- **完整参数说明**：每个参数都有清晰的用途说明
- **包含边界条件**：对于数学函数，说明输入范围
- **说明副作用**：如果函数会修改全局状态或外部资源
- **返回值语义**：不仅说明类型，还说明含义（如返回 nullptr 表示失败）

### ❌ 不好的注释

- **重复代码**：`@param x x参数`（没有解释 x 是什么）
- **过于笼统**：`@brief 处理数据`（没有说明处理什么）
- **语法导向**：`@return int`（没有说明返回值的含义）
- **缺少上下文**：不说明前置条件或后置条件

## 7. 现有注释的 Doxygen 转换

### 非 Doxygen 注释 → Doxygen

普通 C 注释：
```c
/* 将 a 和 b 相加，返回结果 */
int add(int a, int b);
```
转换为：
```c
/**
 * @brief 将两个整数相加
 * @param a 第一个整数
 * @param b 第二个整数
 * @return 两个整数的和
 */
int add(int a, int b);
```

### 单行注释 → Doxygen

```cpp
// 计算总和
int calculateTotal(int a, int b);
```
转换为：
```cpp
/**
 * @brief 计算两个数的总和
 * @param a 第一个加数
 * @param b 第二个加数
 * @return 总和
 */
int calculateTotal(int a, int b);
```

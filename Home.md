# C++11新特性
* 不再允许字符串字面值常量赋值给一个 char *。如果需要用字符串字面值常量赋值和初始化一个 char *，应该使用 const char * 或者 auto。

    `char *str = "hello world!"; // 将出现弃用警告`
* 弃用的特性（2）：auto_ptr 被弃用，应使用 unique_ptr
* 弃用的特性（3）：register 关键字被弃用。
* 弃用的特性（4）：C 语言风格的类型转换被弃用，应该使用 static_cast、reinterpret_cast、const_cast 来进行类型转换。

# c++与c的兼容性
在编写 C++ 时，也应该尽可能的避免使用诸如 void* 之类的程序风格。而在不得不使用 C 时，应该注意使用 extern "C" 这种特性，将 C 语言的代码与 C++ 代码进行分离编译，再统一链接这种做法，例如：
    
    // foo.h
    #ifdef __cplusplus
    extern "C" {
    #endif

    int add(int x, int y);

    #ifdef __cplusplus
    }
    #endif

# 语言可用性的强化
* nullptr 与 constexpr：
nullptr 出现的目的是为了替代 NULL。在某种意义上来说，传统 C++ 会把 NULL、0 视为同一种东西，这取决于编译器如何定义 NULL，有些编译器会将 NULL 定义为 ((void*)0)，有些则会直接将其定义为 0

* 类型推导
  - auto
  - decltype
  - 尾返回类型、auto 与 decltype 配合
尾返回类型（trailing return type），利用 auto 关键字将返回类型后置：
    > template<typename T, typename U>
auto add(T x, U y) -> decltype(x+y) {
    return x+y;
}

    从 C++ 14 开始是可以直接让普通函数具备返回值推导，因此下面的写法变得合法：
    
    > template<typename T, typename U>
auto add(T x, U y) {
    return x+y;
}

* 区间迭代
区间迭代是指基于范围的 for 循环。
C++ 11 引入了基于范围的迭代写法，我们拥有了能够写出像 Python 一样简洁的循环语句：
  > int array[] = {1,2,3,4,5};
for(auto &x : array) {
    std::cout << x << std::endl;
}

  最常用的 std::vector 遍历将从原来的样子：
    > std::vector<int> arr(5, 100);
for(std::vector<int>::iterator i = arr.begin(); i != arr.end(); ++i) {
    std::cout << *i << std::endl;
}

* 初始化列表
* 统一初始化语法
* 模板增强
[模版增强](https://blog.csdn.net/yufei_email/article/details/104119095)
  - 外部模板
  - 尖括号 >
  - 类型别名模板
  - 变长参数模板

* 面向对象增强
  - 委托构造
    构造函数可以在同一个类中一个构造函数调用另一个构造函数，从而达到简化代码的目的
  - 继承构造
    在传统 C++ 中，构造函数如果需要继承是需要将参数一一传递的，这将导致效率低下。C++ 11 利用关键字 using 引入了继承构造函数的概念
  - 显式虚函数重载o
  - verride
    当重载虚函数时，引入override关键字将显式的告知编译器进行重载，编译器将检查基函数是否存在这样的虚函数，否则将无法通过编译
  - final 
    final则是为了防止类被继续继承以及终止虚函数继续重载引入的。
  - 显式禁用默认函数:

* 强类型枚举
   
  C++ 11 引入了枚举类（enumaration class），并使用 enum class 的语法进行声明,这样定义的枚举实现了类型安全，首先他不能够被隐式的转换为整数，同时也不能够将其与整数数字进行比较，更不可能对不同的枚举类型的枚举值进行比较。但相同枚举值之间如果指定的值相同



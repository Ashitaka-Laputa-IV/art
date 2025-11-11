# C++ 代码规范指南

## 目录

1. [基本原则](#1-基本原则)
   - 单一职责原则 (SRP)
   - 开闭原则 (OCP)
   - 里氏替换原则 (LSP)
   - 接口隔离原则 (ISP)
   - 依赖倒置原则 (DIP)
   - DRY (Don't Repeat Yourself)
   - KISS (Keep It Simple, Stupid)
   - YAGNI (You Ain't Gonna Need It)

2. [命名规范](#2-命名规范)
   - 变量命名
   - 函数命名
   - 类命名
   - 常量和枚举命名
   - 命名空间命名
   - 模板参数命名
   - 文件命名

3. [函数设计](#3-函数设计)
   - 函数长度
   - 参数数量
   - 纯函数设计
   - 函数职责
   - 返回值设计
   - 函数重载

4. [代码组织](#4-代码组织)
   - 文件结构
   - 类设计
   - 模块化原则
   - 头文件管理
   - 依赖管理

5. [错误处理](#5-错误处理)
   - 异常使用
   - RAII (Resource Acquisition Is Initialization)
   - 异常安全
   - 错误码与异常的选择

6. [注释规范](#6-注释规范)
   - 何时注释
   - 如何注释
   - 注释风格
   - 文档注释

7. [代码风格](#7-代码风格)
   - 格式一致性
   - 缩进和空格
   - 空行使用
   - 括号风格
   - 行长度

8. [常见反模式](#8-常见反模式)
   - 代码重复
   - 过度设计
   - 魔法数字
   - 过长函数
   - 过深嵌套

9. [重构指南](#9-重构指南)
   - 识别重构时机
   - 重构技术
   - 重构步骤
   - 重构工具

10. [代码审查清单](#10-代码审查清单)
    - 功能性检查
    - 可读性检查
    - 性能检查
    - 安全性检查

11. [其他重要规范](#11-其他重要规范)
    - 性能优化
    - 内存管理
    - 并发编程
    - 模板使用
    - 现代C++特性

---

## 1. 基本原则

### 单一职责原则 (SRP)

**定义**：每个类或模块应该只有一个改变的理由。

**解释**：单一职责原则要求一个类只负责一项功能或职责。当系统需要变化时，只有一个类需要修改。这提高了代码的可维护性和可理解性。

**示例**：
```cpp
// 违反单一职责原则
class User {
public:
    void login(const std::string& username, const std::string& password);
    void logout();
    void saveToDatabase();
    void loadFromDatabase();
    void validateEmail(const std::string& email);
    void sendEmail(const std::string& recipient, const std::string& message);
};

// 遵循单一职责原则
class UserAuthenticator {
public:
    bool login(const std::string& username, const std::string& password);
    void logout();
};

class UserRepository {
public:
    void save(const User& user);
    User load(int userId);
};

class EmailValidator {
public:
    bool isValid(const std::string& email);
};

class EmailService {
public:
    void send(const std::string& recipient, const std::string& message);
};
```

**最佳实践**：
- 在设计类时，问自己："这个类有多少个改变的理由？"
- 如果一个类有多个职责，考虑将其拆分为多个类
- 使用组合而不是继承来组合不同的职责

### 开闭原则 (OCP)

**定义**：软件实体应该对扩展开放，对修改关闭。

**解释**：开闭原则意味着在不修改现有代码的情况下，可以通过添加新代码来扩展功能。这通常通过抽象和多态实现。

**示例**：
```cpp
// 违反开闭原则
class ShapeCalculator {
public:
    double area(const std::vector<Shape*>& shapes) {
        double total = 0;
        for (const auto& shape : shapes) {
            if (shape->type == "circle") {
                auto circle = static_cast<Circle*>(shape);
                total += 3.14159 * circle->radius * circle->radius;
            } else if (shape->type == "rectangle") {
                auto rect = static_cast<Rectangle*>(shape);
                total += rect->width * rect->height;
            }
            // 添加新形状需要修改这里的代码
        }
        return total;
    }
};

// 遵循开闭原则
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;
};

class Circle : public Shape {
private:
    double radius;
public:
    explicit Circle(double r) : radius(r) {}
    double area() const override {
        return 3.14159 * radius * radius;
    }
};

class Rectangle : public Shape {
private:
    double width, height;
public:
    Rectangle(double w, double h) : width(w), height(h) {}
    double area() const override {
        return width * height;
    }
};

class ShapeCalculator {
public:
    double area(const std::vector<std::unique_ptr<Shape>>& shapes) {
        double total = 0;
        for (const auto& shape : shapes) {
            total += shape->area();
        }
        return total;
    }
};
```

**最佳实践**：
- 使用抽象基类或接口定义稳定的行为
- 通过继承或组合实现扩展
- 避免修改已经测试过的代码
- 使用策略模式、模板方法模式等设计模式支持开闭原则

### 里氏替换原则 (LSP)

**定义**：子类型必须能够替换其基类型。

**解释**：里氏替换原则要求子类必须能够完全替代父类，而不会破坏程序的正确性。这意味着子类应该扩展父类的功能，而不是改变父类的行为。

**示例**：
```cpp
// 违反里氏替换原则
class Bird {
public:
    virtual void fly() {
        std::cout << "Flying in the sky" << std::endl;
    }
};

class Penguin : public Bird {
public:
    void fly() override {
        throw std::runtime_error("Penguins can't fly!");
    }
};

// 遵循里氏替换原则
class Bird {
public:
    virtual ~Bird() = default;
    virtual void makeSound() = 0;
};

class FlyingBird : public Bird {
public:
    virtual void fly() = 0;
};

class Sparrow : public FlyingBird {
public:
    void makeSound() override {
        std::cout << "Chirp chirp" << std::endl;
    }
    
    void fly() override {
        std::cout << "Flying in the sky" << std::endl;
    }
};

class Penguin : public Bird {
public:
    void makeSound() override {
        std::cout << "Squawk squawk" << std::endl;
    }
    
    void swim() {
        std::cout << "Swimming in the water" << std::endl;
    }
};
```

**最佳实践**：
- 子类不应该改变父类方法的预期行为
- 子类不应该抛出父类不会抛出的异常
- 子类的前置条件不应该比父类更严格
- 子类的后置条件不应该比父类更宽松

### 接口隔离原则 (ISP)

**定义**：客户端不应该被迫依赖于它们不使用的接口。

**解释**：接口隔离原则建议使用多个专门的接口，而不是一个通用的接口。这避免了客户端依赖于它们不需要的方法。

**示例**：
```cpp
// 违反接口隔离原则
class Worker {
public:
    virtual ~Worker() = default;
    virtual void work() = 0;
    virtual void eat() = 0;
    virtual void sleep() = 0;
};

class Robot : public Worker {
public:
    void work() override {
        std::cout << "Working efficiently" << std::endl;
    }
    
    void eat() override {
        // 机器人不需要吃饭，但被迫实现这个方法
        throw std::runtime_error("Robots don't eat!");
    }
    
    void sleep() override {
        // 机器人不需要睡觉，但被迫实现这个方法
        throw std::runtime_error("Robots don't sleep!");
    }
};

// 遵循接口隔离原则
class Workable {
public:
    virtual ~Workable() = default;
    virtual void work() = 0;
};

class Eatable {
public:
    virtual ~Eatable() = default;
    virtual void eat() = 0;
};

class Sleepable {
public:
    virtual ~Sleepable() = default;
    virtual void sleep() = 0;
};

class Human : public Workable, public Eatable, public Sleepable {
public:
    void work() override {
        std::cout << "Working" << std::endl;
    }
    
    void eat() override {
        std::cout << "Eating" << std::endl;
    }
    
    void sleep() override {
        std::cout << "Sleeping" << std::endl;
    }
};

class Robot : public Workable {
public:
    void work() override {
        std::cout << "Working efficiently" << std::endl;
    }
};
```

**最佳实践**：
- 设计小而专一的接口
- 避免创建"胖"接口
- 使用接口继承而不是类继承
- 客户端应该只依赖于它们实际需要的接口

### 依赖倒置原则 (DIP)

**定义**：高层模块不应该依赖于低层模块，两者都应该依赖于抽象。

**解释**：依赖倒置原则要求代码依赖于抽象而不是具体实现。这通过依赖注入或依赖反转容器实现。

**示例**：
```cpp
// 违反依赖倒置原则
class LightBulb {
public:
    void turnOn() {
        std::cout << "LightBulb turned on" << std::endl;
    }
    
    void turnOff() {
        std::cout << "LightBulb turned off" << std::endl;
    }
};

class Switch {
private:
    LightBulb bulb;
    bool isOn = false;
public:
    Switch() : bulb() {}
    
    void toggle() {
        if (isOn) {
            bulb.turnOff();
            isOn = false;
        } else {
            bulb.turnOn();
            isOn = true;
        }
    }
};

// 遵循依赖倒置原则
class Switchable {
public:
    virtual ~Switchable() = default;
    virtual void turnOn() = 0;
    virtual void turnOff() = 0;
};

class LightBulb : public Switchable {
public:
    void turnOn() override {
        std::cout << "LightBulb turned on" << std::endl;
    }
    
    void turnOff() override {
        std::cout << "LightBulb turned off" << std::endl;
    }
};

class Fan : public Switchable {
public:
    void turnOn() override {
        std::cout << "Fan turned on" << std::endl;
    }
    
    void turnOff() override {
        std::cout << "Fan turned off" << std::endl;
    }
};

class Switch {
private:
    Switchable& device;
    bool isOn = false;
public:
    explicit Switch(Switchable& d) : device(d) {}
    
    void toggle() {
        if (isOn) {
            device.turnOff();
            isOn = false;
        } else {
            device.turnOn();
            isOn = true;
        }
    }
};
```

**最佳实践**：
- 依赖于抽象接口而不是具体实现
- 使用依赖注入而不是直接创建依赖对象
- 高层模块不应该知道低层模块的具体实现
- 使用工厂模式或依赖注入容器管理对象创建

### DRY (Don't Repeat Yourself)

**定义**：避免在系统中重复代码和逻辑。

**解释**：DRY原则要求每条知识在系统中只有一个单一、明确、权威的表示。这减少了维护成本和错误的可能性。

**示例**：
```cpp
// 违反DRY原则
void processUser(User& user) {
    // 验证用户名
    if (user.username.empty()) {
        throw std::invalid_argument("Username cannot be empty");
    }
    if (user.username.length() < 3) {
        throw std::invalid_argument("Username must be at least 3 characters");
    }
    if (user.username.length() > 20) {
        throw std::invalid_argument("Username must be no more than 20 characters");
    }
    
    // 验证密码
    if (user.password.empty()) {
        throw std::invalid_argument("Password cannot be empty");
    }
    if (user.password.length() < 8) {
        throw std::invalid_argument("Password must be at least 8 characters");
    }
    
    // 处理用户...
}

void updateUser(User& user) {
    // 验证用户名 - 重复代码
    if (user.username.empty()) {
        throw std::invalid_argument("Username cannot be empty");
    }
    if (user.username.length() < 3) {
        throw std::invalid_argument("Username must be at least 3 characters");
    }
    if (user.username.length() > 20) {
        throw std::invalid_argument("Username must be no more than 20 characters");
    }
    
    // 验证密码 - 重复代码
    if (user.password.empty()) {
        throw std::invalid_argument("Password cannot be empty");
    }
    if (user.password.length() < 8) {
        throw std::invalid_argument("Password must be at least 8 characters");
    }
    
    // 更新用户...
}

// 遵循DRY原则
class UserValidator {
public:
    static void validateUsername(const std::string& username) {
        if (username.empty()) {
            throw std::invalid_argument("Username cannot be empty");
        }
        if (username.length() < 3) {
            throw std::invalid_argument("Username must be at least 3 characters");
        }
        if (username.length() > 20) {
            throw std::invalid_argument("Username must be no more than 20 characters");
        }
    }
    
    static void validatePassword(const std::string& password) {
        if (password.empty()) {
            throw std::invalid_argument("Password cannot be empty");
        }
        if (password.length() < 8) {
            throw std::invalid_argument("Password must be at least 8 characters");
        }
    }
};

void processUser(User& user) {
    UserValidator::validateUsername(user.username);
    UserValidator::validatePassword(user.password);
    
    // 处理用户...
}

void updateUser(User& user) {
    UserValidator::validateUsername(user.username);
    UserValidator::validatePassword(user.password);
    
    // 更新用户...
}
```

**最佳实践**：
- 将重复的代码提取为函数或方法
- 使用继承或组合共享行为
- 使用模板处理类型相关的重复代码
- 使用配置文件或常量管理重复的配置信息

### KISS (Keep It Simple, Stupid)

**定义**：保持代码简单明了，避免不必要的复杂性。

**解释**：KISS原则建议选择最简单的解决方案，而不是最复杂的。简单的代码更容易理解、维护和扩展。

**示例**：
```cpp
// 违反KISS原则
class ComplexCalculator {
public:
    double calculate(const std::vector<double>& numbers, const std::string& operation) {
        if (operation == "sum") {
            double result = 0;
            for (const auto& num : numbers) {
                result += num;
            }
            return result;
        } else if (operation == "average") {
            if (numbers.empty()) return 0;
            double sum = 0;
            for (const auto& num : numbers) {
                sum += num;
            }
            return sum / numbers.size();
        } else if (operation == "max") {
            if (numbers.empty()) throw std::invalid_argument("Empty list");
            double max = numbers[0];
            for (const auto& num : numbers) {
                if (num > max) max = num;
            }
            return max;
        } else if (operation == "min") {
            if (numbers.empty()) throw std::invalid_argument("Empty list");
            double min = numbers[0];
            for (const auto& num : numbers) {
                if (num < min) min = num;
            }
            return min;
        } else {
            throw std::invalid_argument("Unknown operation");
        }
    }
};

// 遵循KISS原则
class SimpleCalculator {
public:
    double sum(const std::vector<double>& numbers) {
        return std::accumulate(numbers.begin(), numbers.end(), 0.0);
    }
    
    double average(const std::vector<double>& numbers) {
        if (numbers.empty()) return 0;
        return sum(numbers) / numbers.size();
    }
    
    double max(const std::vector<double>& numbers) {
        if (numbers.empty()) throw std::invalid_argument("Empty list");
        return *std::max_element(numbers.begin(), numbers.end());
    }
    
    double min(const std::vector<double>& numbers) {
        if (numbers.empty()) throw std::invalid_argument("Empty list");
        return *std::min_element(numbers.begin(), numbers.end());
    }
};
```

**最佳实践**：
- 选择最简单的解决方案，而不是最聪明的
- 避免过度设计和过度抽象
- 使用标准库函数而不是重新实现
- 保持函数和类的规模小而专注

### YAGNI (You Ain't Gonna Need It)

**定义**：不要实现当前不需要的功能。

**解释**：YAGNI原则建议只实现当前需要的功能，而不是预测未来可能需要的功能。这避免了不必要的复杂性。

**示例**：
```cpp
// 违反YAGNI原则
class UserRepository {
public:
    User findById(int id) {
        // 实现查找用户...
    }
    
    void save(const User& user) {
        // 实现保存用户...
    }
    
    // 以下功能当前不需要，但为了"未来可能需要"而实现
    std::vector<User> findByEmailDomain(const std::string& domain) {
        // 实现按邮箱域名查找用户...
    }
    
    std::vector<User> findInactiveUsers(int days) {
        // 实现查找不活跃用户...
    }
    
    void batchUpdate(const std::vector<User>& users) {
        // 实现批量更新用户...
    }
    
    std::map<std::string, int> getUserStatistics() {
        // 实现获取用户统计信息...
    }
};

// 遵循YAGNI原则
class UserRepository {
public:
    User findById(int id) {
        // 实现查找用户...
    }
    
    void save(const User& user) {
        // 实现保存用户...
    }
    
    // 当需要新功能时再添加
};
```

**最佳实践**：
- 只实现当前需要的功能
- 避免基于猜测的过度设计
- 保持代码简单直接
- 当真正需要时再添加新功能

---

## 2. 命名规范

### 变量命名

**规则**：使用小写字母开头的驼峰命名法（camelCase）

**解释**：变量名应该清晰表达其用途和内容，避免使用缩写和单字母变量名（除非是循环计数器或数学公式中的变量）。

**示例**：
```cpp
// 好的变量命名
int userAge;
double totalPrice;
std::string firstName;
bool isAuthenticated;
std::vector<int> studentIds;

// 避免的变量命名
int a;  // 不明确的单字母变量
double tp;  // 不清晰的缩写
std::string fn;  // 不明确的缩写
bool flag;  // 不明确的布尔变量名
std::vector<int> vec;  // 不明确的容器名

// 循环计数器和数学变量可以使用单字母
for (int i = 0; i < size; ++i) {
    // i是可接受的单字母变量名
}

for (int x = 0; x < width; ++x) {
    for (int y = 0; y < height; ++y) {
        // x和y在坐标计算中是可接受的
    }
}
```

**布尔变量命名**：
```cpp
// 好的布尔变量命名
bool isValid;
bool hasPermission;
bool canEdit;
bool shouldSave;
bool isFinished;
bool wasLoaded;
bool willProcess;

// 避免的布尔变量命名
bool flag;  // 不明确
bool status;  // 不明确
bool check;  // 不明确
```

**最佳实践**：
- 变量名应该是名词或名词短语
- 避免使用匈牙利表示法（如m_iCount）
- 使用描述性名称，即使名称较长
- 在适当上下文中，可以使用较短的名称（如短函数中的局部变量）

### 函数命名

**规则**：使用动词或动词短语，小写字母开头的驼峰命名法

**解释**：函数名应该清楚表达函数执行的操作，布尔返回函数应以`is`, `has`, `can`等前缀开头。

**示例**：
```cpp
// 好的函数命名
void calculateTotal();
std::string getUserName();
bool isValidEmail();
void processUserData();
void saveToFile();
std::vector<int> filterEvenNumbers();

// 避免的函数命名
void calc();  // 不明确的缩写
std::string get();  // 不明确的获取
bool check();  // 不明确的检查
void proc();  // 不明确的缩写

// 布尔返回函数
bool isEmpty();
bool hasChildren();
bool canAccess();
bool shouldRetry();
bool wasSuccessful();
```

**最佳实践**：
- 函数名应该是动词或动词短语
- 避免使用与变量名相同的命名模式
- 对于返回布尔值的函数，使用`is`, `has`, `can`等前缀
- 对于设置函数，使用`set`前缀
- 对于获取函数，使用`get`前缀

### 类命名

**规则**：使用大写字母开头的驼峰命名法（PascalCase）

**解释**：类名应该是名词或名词短语，表示一个实体或概念。

**示例**：
```cpp
// 好的类命名
class UserController;
class DatabaseManager;
class EmailValidator;
class PaymentProcessor;
class HttpRequest;
class FileLogger;

// 避免的类命名
class usercontroller;  // 应使用大写开头
class db_mgr;  // 避免缩写
class email_validator;  // 应使用大写开头
class proc;  // 不明确的缩写
```

**模板类命名**：
```cpp
template <typename T>
class Container;

template <typename Key, typename Value>
class HashMap;

template <typename T>
class SmartPointer;
```

**最佳实践**：
- 类名应该是名词或名词短语
- 避免使用与标准库类相同的名称
- 对于接口类，可以考虑使用`I`前缀（如`IValidator`）
- 对于抽象基类，可以考虑使用`Base`后缀（如`ShapeBase`）

### 常量和枚举命名

**规则**：使用全大写字母，单词间用下划线分隔

**解释**：常量应该是不可变的值，枚举类型使用类命名规则，枚举值使用常量命名规则。

**示例**：
```cpp
// 好的常量命名
const int MAX_BUFFER_SIZE = 1024;
const double PI = 3.14159265359;
const std::string DEFAULT_FILE_NAME = "output.txt";
const int CONNECTION_TIMEOUT_SECONDS = 30;

// 避免的常量命名
const int maxBufferSize = 1024;  // 应使用全大写
const double pi = 3.14159265359;  // 应使用全大写
const std::string fileName = "output.txt";  // 应使用全大写

// 枚举类型和枚举值
enum class Color {
    RED,
    GREEN,
    BLUE
};

enum class HttpStatus {
    OK = 200,
    NOT_FOUND = 404,
    INTERNAL_SERVER_ERROR = 500
};

enum class FileAccessMode {
    READ_ONLY,
    WRITE_ONLY,
    READ_WRITE
};
```

**最佳实践**：
- 常量应该是编译时常量或运行时常量
- 避免使用魔法数字，将其定义为命名常量
- 枚举类型使用类命名规则，枚举值使用常量命名规则
- 对于相关的常量，可以考虑使用枚举或命名空间组织

### 命名空间命名

**规则**：使用全小写字母，单词间用下划线分隔

**解释**：命名空间应该提供逻辑分组，避免名称冲突，避免过长的命名空间名称。

**示例**：
```cpp
// 好的命名空间命名
namespace graphics {
    class Renderer;
    class Texture;
}

namespace network_utils {
    class HttpClient;
    class UrlParser;
}

namespace database_layer {
    class Connection;
    class QueryBuilder;
}

// 避免的命名空间命名
namespace Graphics {  // 应使用全小写
namespace netUtils {  // 应使用下划线分隔
namespace very_long_namespace_name_that_is_hard_to_type {  // 过长
```

**嵌套命名空间**：
```cpp
// C++17及以后可以使用嵌套命名空间简化语法
namespace company::project::module {
    class MyClass;
}

// 等价于
namespace company {
    namespace project {
        namespace module {
            class MyClass;
        }
    }
}
```

**最佳实践**：
- 命名空间名称应该简短但具有描述性
- 避免过深的命名空间嵌套
- 使用命名空间避免名称冲突
- 对于库，考虑使用唯一的命名空间前缀

### 模板参数命名

**规则**：使用描述性名称，通常以大写字母开头

**解释**：模板参数名称应该清晰表达其用途，对于概念约束，可以使用描述性名称。

**示例**：
```cpp
// 好的模板参数命名
template <typename T>
class Container;

template <class Allocator>
class MemoryPool;

template <typename InputIterator, typename OutputIterator>
OutputIterator copy(InputIterator first, InputIterator last, OutputIterator result);

template <typename Container>
void sort(Container& c);

// C++20概念约束
template <typename T>
concept Numeric = std::is_arithmetic_v<T>;

template <Numeric T>
T calculateAverage(const std::vector<T>& numbers);

template <typename T>
requires std::is_integral_v<T>
T factorial(T n);

// 避免的模板参数命名
template <typename t>  // 应使用大写开头
class Container;

template <class a>  // 不明确的单字母
class MemoryPool;
```

**最佳实践**：
- 对于单个类型参数，可以使用`T`或`Type`
- 对于多个类型参数，使用描述性名称（如`Key`, `Value`）
- 对于模板模板参数，使用`Template`后缀
- 对于非类型模板参数，使用描述性名称

### 文件命名

**规则**：使用全小写字母，单词间用下划线分隔

**解释**：文件名应该与其中的主要类或功能相关，头文件使用`.h`或`.hpp`扩展名，源文件使用`.cpp`扩展名。

**示例**：
```cpp
// 好的文件命名
user_controller.h
user_controller.cpp
database_manager.h
database_manager.cpp
email_validator.h
email_validator.cpp

// 避免的文件命名
UserController.h  // 应使用全小写
db_mgr.h  // 避免缩写
emailValidator.cpp  // 应使用下划线分隔
```

**文件组织**：
```cpp
// user_controller.h
#ifndef USER_CONTROLLER_H
#define USER_CONTROLLER_H

class UserController {
public:
    // 公共接口
private:
    // 私有成员
};

#endif // USER_CONTROLLER_H

// user_controller.cpp
#include "user_controller.h"

// 实现细节
```

**最佳实践**：
- 文件名应该与其中定义的主要类或功能匹配
- 头文件和源文件应该使用相同的基本名称
- 使用一致的文件扩展名（`.h`/`.hpp`和`.cpp`）
- 避免在文件名中使用空格和特殊字符

### 命名一致性

**规则**：在整个项目中保持命名一致性

**解释**：命名一致性使代码更易于阅读和理解，减少认知负担。

**示例**：
```cpp
// 好的命名一致性
class UserManager {
public:
    User getUser(int id);
    void saveUser(const User& user);
    void deleteUser(int id);
    bool hasUser(int id);
};

class ProductManager {
public:
    Product getProduct(int id);
    void saveProduct(const Product& product);
    void deleteProduct(int id);
    bool hasProduct(int id);
};

// 避免的命名不一致
class UserManager {
public:
    User fetchUser(int id);  // 与其他类不一致
    void storeUser(const User& user);  // 与其他类不一致
    void removeUser(int id);  // 与其他类不一致
    bool userExists(int id);  // 与其他类不一致
};
```

**最佳实践**：
- 在整个项目中使用一致的命名约定
- 对于相似的概念，使用相似的命名模式
- 定期审查代码，确保命名一致性
- 在团队中建立并遵循命名约定文档

---

## 3. 函数设计

### 函数长度

**规则**：函数应该尽可能短，通常不超过20-30行

**解释**：短函数更容易理解、测试和维护。一个函数应该只做一件事，并做好这件事。如果函数过长，考虑将其分解为更小的函数。

**示例**：
```cpp
// 过长的函数
void processOrder(Order& order) {
    // 验证订单
    if (order.items.empty()) {
        throw std::invalid_argument("Order cannot be empty");
    }
    
    for (const auto& item : order.items) {
        if (item.price <= 0) {
            throw std::invalid_argument("Item price must be positive");
        }
        if (item.quantity <= 0) {
            throw std::invalid_argument("Item quantity must be positive");
        }
    }
    
    // 计算总价
    double total = 0.0;
    for (const auto& item : order.items) {
        total += item.price * item.quantity;
    }
    
    // 应用折扣
    if (order.customer.isPremium) {
        total *= 0.9;  // 10% 折扣
    }
    
    // 检查库存
    for (const auto& item : order.items) {
        auto product = inventory.getProduct(item.productId);
        if (product.stock < item.quantity) {
            throw std::runtime_error("Insufficient stock for product: " + product.name);
        }
    }
    
    // 更新库存
    for (const auto& item : order.items) {
        inventory.updateStock(item.productId, inventory.getStock(item.productId) - item.quantity);
    }
    
    // 保存订单
    order.total = total;
    order.status = "processed";
    orderRepository.save(order);
    
    // 发送确认邮件
    std::string emailBody = "Your order #" + std::to_string(order.id) + " has been processed.";
    emailService.send(order.customer.email, "Order Confirmation", emailBody);
}

// 重构后的短函数
void processOrder(Order& order) {
    validateOrder(order);
    double total = calculateOrderTotal(order);
    applyDiscount(order, total);
    checkInventory(order);
    updateInventory(order);
    saveOrder(order, total);
    sendConfirmationEmail(order);
}

void validateOrder(const Order& order) {
    if (order.items.empty()) {
        throw std::invalid_argument("Order cannot be empty");
    }
    
    for (const auto& item : order.items) {
        if (item.price <= 0) {
            throw std::invalid_argument("Item price must be positive");
        }
        if (item.quantity <= 0) {
            throw std::invalid_argument("Item quantity must be positive");
        }
    }
}

double calculateOrderTotal(const Order& order) {
    double total = 0.0;
    for (const auto& item : order.items) {
        total += item.price * item.quantity;
    }
    return total;
}

void applyDiscount(const Order& order, double& total) {
    if (order.customer.isPremium) {
        total *= 0.9;  // 10% 折扣
    }
}

void checkInventory(const Order& order) {
    for (const auto& item : order.items) {
        auto product = inventory.getProduct(item.productId);
        if (product.stock < item.quantity) {
            throw std::runtime_error("Insufficient stock for product: " + product.name);
        }
    }
}

void updateInventory(const Order& order) {
    for (const auto& item : order.items) {
        inventory.updateStock(item.productId, inventory.getStock(item.productId) - item.quantity);
    }
}

void saveOrder(Order& order, double total) {
    order.total = total;
    order.status = "processed";
    orderRepository.save(order);
}

void sendConfirmationEmail(const Order& order) {
    std::string emailBody = "Your order #" + std::to_string(order.id) + " has been processed.";
    emailService.send(order.customer.email, "Order Confirmation", emailBody);
}
```

**最佳实践**：
- 一个函数应该只做一件事
- 如果函数需要滚动屏幕才能看完，它可能太长了
- 将复杂逻辑分解为多个简单函数
- 使用描述性函数名，使函数自文档化

### 参数数量

**规则**：函数参数数量应该尽可能少，理想情况下不超过3-4个

**解释**：过多的参数使函数难以理解和调用，容易导致参数顺序错误。如果参数过多，考虑使用结构体或类来封装相关参数。

**示例**：
```cpp
// 参数过多的函数
void createUser(const std::string& firstName, const std::string& lastName, 
                const std::string& email, const std::string& password,
                const std::string& phone, const std::string& address,
                const std::string& city, const std::string& country,
                const std::string& postalCode, const Date& birthDate) {
    // 创建用户...
}

// 使用参数对象重构后的函数
struct UserInfo {
    std::string firstName;
    std::string lastName;
    std::string email;
    std::string password;
    std::string phone;
    std::string address;
    std::string city;
    std::string country;
    std::string postalCode;
    Date birthDate;
};

void createUser(const UserInfo& userInfo) {
    // 创建用户...
}

// 使用方式
UserInfo info;
info.firstName = "John";
info.lastName = "Doe";
info.email = "john.doe@example.com";
// 设置其他字段...
createUser(info);
```

**参数传递方式**：
```cpp
// 基本类型和小对象按值传递
void printValue(int value) {
    std::cout << value << std::endl;
}

// 大型对象按常量引用传递
void printUser(const User& user) {
    std::cout << user.name << std::endl;
}

// 需要修改的对象按引用传递
void updateUser(User& user) {
    user.lastModified = getCurrentTime();
}

// 可选参数使用默认值或std::optional
void connect(const std::string& host, int port, 
             std::optional<int> timeout = std::nullopt) {
    // 连接逻辑...
}
```

**最佳实践**：
- 限制函数参数数量，理想情况下不超过3-4个
- 使用结构体或类封装相关参数
- 对于大型对象，使用常量引用传递避免复制
- 对于可选参数，使用默认值或std::optional

### 纯函数设计

**规则**：优先设计纯函数（相同输入总是产生相同输出，无副作用）

**解释**：纯函数更容易测试、推理和并行化。将有副作用的操作与纯计算分离可以提高代码的可维护性和可测试性。

**示例**：
```cpp
// 非纯函数（有副作用）
int calculateAndSave(int a, int b) {
    int result = a + b;
    // 副作用：修改全局状态
    globalResult = result;
    // 副作用：写入文件
    std::ofstream file("result.txt");
    file << result;
    file.close();
    return result;
}

// 纯函数
int calculate(int a, int b) {
    return a + b;
}

// 副作用操作分离
void saveResult(int result) {
    globalResult = result;
    std::ofstream file("result.txt");
    file << result;
    file.close();
}

// 使用方式
int result = calculate(5, 3);  // 纯计算
saveResult(result);           // 副作用操作
```

**纯函数示例**：
```cpp
// 数学计算函数
double calculateDistance(double x1, double y1, double x2, double y2) {
    return std::sqrt(std::pow(x2 - x1, 2) + std::pow(y2 - y1, 2));
}

// 字符串处理函数
std::string formatName(const std::string& firstName, const std::string& lastName) {
    return firstName + " " + lastName;
}

// 数据转换函数
std::vector<int> filterEvenNumbers(const std::vector<int>& numbers) {
    std::vector<int> result;
    for (int num : numbers) {
        if (num % 2 == 0) {
            result.push_back(num);
        }
    }
    return result;
}

// 业务逻辑函数
bool isEligibleForDiscount(const Customer& customer, const Order& order) {
    return customer.isPremium || order.total > 100.0;
}
```

**最佳实践**：
- 将计算逻辑与副作用操作分离
- 优先使用纯函数处理数据转换和业务逻辑
- 纯函数不应该修改输入参数或全局状态
- 纯函数不应该有I/O操作或其他副作用

### 函数职责

**规则**：每个函数应该有单一、明确的职责

**解释**：单一职责的函数更容易理解、测试和重用。避免函数既做计算又做I/O操作，将验证、计算和副作用分离到不同的函数中。

**示例**：
```cpp
// 违反单一职责原则
void processAndSaveUserData(const std::string& userId) {
    // 从数据库获取用户数据
    User user = userRepository.findById(userId);
    
    // 验证用户数据
    if (user.email.empty() || user.name.empty()) {
        throw std::invalid_argument("Invalid user data");
    }
    
    // 处理用户数据
    user.displayName = user.name + " (" + user.email + ")";
    user.lastUpdated = getCurrentTime();
    
    // 保存到数据库
    userRepository.save(user);
    
    // 发送通知
    notificationService.send(user.email, "Profile updated");
}

// 遵循单一职责原则
User getUserById(const std::string& userId) {
    return userRepository.findById(userId);
}

void validateUserData(const User& user) {
    if (user.email.empty() || user.name.empty()) {
        throw std::invalid_argument("Invalid user data");
    }
}

User processUserData(const User& user) {
    User processedUser = user;
    processedUser.displayName = user.name + " (" + user.email + ")";
    processedUser.lastUpdated = getCurrentTime();
    return processedUser;
}

void saveUser(const User& user) {
    userRepository.save(user);
}

void notifyUser(const User& user, const std::string& message) {
    notificationService.send(user.email, message);
}

// 组合使用
void processAndSaveUserData(const std::string& userId) {
    User user = getUserById(userId);
    validateUserData(user);
    User processedUser = processUserData(user);
    saveUser(processedUser);
    notifyUser(processedUser, "Profile updated");
}
```

**最佳实践**：
- 每个函数应该只做一件事
- 将验证逻辑与业务逻辑分离
- 将计算与I/O操作分离
- 使用组合而不是复杂的函数来实现复杂操作

### 返回值设计

**规则**：避免使用输出参数，优先使用返回值

**解释**：返回值使函数调用更加直观，支持链式调用，并且更容易理解函数的输出。对于可能失败的操作，考虑使用`std::optional`或`std::expected`。

**示例**：
```cpp
// 使用输出参数（不推荐）
bool calculateSumAndProduct(int a, int b, int& sum, int& product) {
    sum = a + b;
    product = a * b;
    return true;
}

// 使用返回值（推荐）
std::pair<int, int> calculateSumAndProduct(int a, int b) {
    return {a + b, a * b};
}

// 使用结构体返回多个值
struct CalculationResult {
    int sum;
    int product;
    double average;
};

CalculationResult calculate(int a, int b) {
    return {a + b, a * b, (a + b) / 2.0};
}

// 使用std::optional处理可能失败的操作
std::optional<User> findUser(const std::string& email) {
    if (isValidEmail(email)) {
        return userRepository.findByEmail(email);
    }
    return std::nullopt;
}

// 使用方式
auto result = calculate(5, 3);
std::cout << "Sum: " << result.sum << ", Product: " << result.product << std::endl;

auto user = findUser("user@example.com");
if (user) {
    std::cout << "User found: " << user->name << std::endl;
} else {
    std::cout << "User not found" << std::endl;
}
```

**错误处理与返回值**：
```cpp
// C++23之前的错误处理
std::expected<User, std::string> findUser(const std::string& email) {
    if (!isValidEmail(email)) {
        return std::unexpected("Invalid email format");
    }
    
    try {
        return userRepository.findByEmail(email);
    } catch (const std::exception& e) {
        return std::unexpected(e.what());
    }
}

// 使用方式
auto result = findUser("user@example.com");
if (result) {
    std::cout << "User found: " << result->name << std::endl;
} else {
    std::cout << "Error: " << result.error() << std::endl;
}
```

**最佳实践**：
- 优先使用返回值而不是输出参数
- 对于多个相关返回值，使用结构体或元组
- 对于可能失败的操作，使用std::optional或std::expected
- 避免返回指向局部变量的指针或引用

### 函数重载

**规则**：谨慎使用函数重载，确保重载版本之间有明确的语义差异

**解释**：函数重载可以提高代码的可读性，但过度使用可能导致混淆。避免仅通过参数类型区分的重载，可能导致意外调用。

**示例**：
```cpp
// 好的函数重载
class Logger {
public:
    void log(const std::string& message) {
        log(LogLevel::INFO, message);
    }
    
    void log(LogLevel level, const std::string& message) {
        log(level, message, getCurrentTime());
    }
    
    void log(LogLevel level, const std::string& message, const Time& timestamp) {
        // 实际的日志记录逻辑
    }
};

// 可能导致混淆的重载
class DataProcessor {
public:
    void process(int value) {
        // 处理整数
    }
    
    void process(double value) {
        // 处理浮点数
    }
    
    void process(const std::string& value) {
        // 处理字符串
    }
};

// 使用不同的函数名可能更清晰
class DataProcessor {
public:
    void processInt(int value) {
        // 处理整数
    }
    
    void processDouble(double value) {
        // 处理浮点数
    }
    
    void processString(const std::string& value) {
        // 处理字符串
    }
};
```

**避免重载混淆**：
```cpp
// 可能导致意外调用的重载
class FileHandler {
public:
    void open(const std::string& filename) {
        // 打开文件
    }
    
    void open(const std::string& filename, bool readOnly) {
        // 以只读或读写模式打开文件
    }
    
    void open(const std::string& filename, int bufferSize) {
        // 使用指定缓冲区大小打开文件
    }
};

// 使用方式
FileHandler handler;
handler.open("file.txt");           // 调用第一个重载
handler.open("file.txt", true);      // 调用第二个重载
handler.open("file.txt", 1024);      // 调用第三个重载

// 更清晰的替代方案
class FileHandler {
public:
    void open(const std::string& filename) {
        open(filename, false, DEFAULT_BUFFER_SIZE);
    }
    
    void openReadOnly(const std::string& filename) {
        open(filename, true, DEFAULT_BUFFER_SIZE);
    }
    
    void openWithBufferSize(const std::string& filename, int bufferSize) {
        open(filename, false, bufferSize);
    }
    
private:
    void open(const std::string& filename, bool readOnly, int bufferSize) {
        // 实际的打开文件逻辑
    }
};
```

**最佳实践**：
- 确保重载版本之间有明确的语义差异
- 避免仅通过参数类型区分的重载
- 考虑使用不同的函数名而不是重载，如果语义有显著差异
- 在文档中清楚说明每个重载版本的用途和参数

---

## 4. 代码组织

### 文件结构

**规则**：采用一致的文件组织结构，将相关功能组织在一起

**解释**：良好的文件结构使代码更容易导航、理解和维护。每个文件应该有明确的职责，避免将不相关的代码混合在一起。

**目录结构示例**：
```
project/
├── include/                 // 公共头文件
│   ├── project/
│   │   ├── core/           // 核心功能
│   │   │   ├── database.h
│   │   │   └── logger.h
│   │   ├── utils/          // 工具类
│   │   │   ├── string_utils.h
│   │   │   └── file_utils.h
│   │   └── api/            // 公共API
│   │       └── client.h
├── src/                    // 实现文件
│   ├── core/
│   │   ├── database.cpp
│   │   └── logger.cpp
│   ├── utils/
│   │   ├── string_utils.cpp
│   │   └── file_utils.cpp
│   └── api/
│       └── client.cpp
├── tests/                  // 测试文件
│   ├── unit/
│   │   ├── test_database.cpp
│   │   └── test_string_utils.cpp
│   └── integration/
│       └── test_api.cpp
├── examples/               // 示例代码
│   └── basic_usage.cpp
├── docs/                   // 文档
│   └── api_reference.md
├── CMakeLists.txt          // 构建配置
└── README.md               // 项目说明
```

**文件组织原则**：
- 每个类应该有自己的头文件和源文件
- 头文件应该包含类的声明和内联函数定义
- 源文件应该包含类的实现
- 避免在头文件中包含实现细节，除非是模板
- 按功能模块组织目录结构
- 将头文件和实现文件分离
- 使用命名空间避免名称冲突
- 每个文件应该有明确的职责
- 在头文件中使用前向声明减少依赖

**头文件示例**：
```cpp
// file: include/project/core/database.h
#pragma once

#include <string>
#include <vector>
#include <memory>

namespace project {
namespace core {

// 前向声明
class DatabaseConnection;
class QueryResult;

// 数据库类声明
class Database {
public:
    // 构造函数和析构函数
    explicit Database(const std::string& connectionString);
    ~Database();

    // 公共接口
    bool connect();
    void disconnect();
    std::unique_ptr<QueryResult> executeQuery(const std::string& query);
    
    // 禁用拷贝构造和赋值
    Database(const Database&) = delete;
    Database& operator=(const Database&) = delete;

private:
    // 私有成员
    std::unique_ptr<DatabaseConnection> connection_;
    std::string connectionString_;
    bool isConnected_;
};

} // namespace core
} // namespace project
```

### 类设计

**规则**：遵循SOLID原则，设计高内聚、低耦合的类

**解释**：良好的类设计是面向对象编程的基础。类应该有明确的职责，接口应该简洁明了，实现应该隐藏细节。

**单一职责原则示例**：
```cpp
// 违反单一职责原则
class UserManager {
public:
    void addUser(const User& user);
    void removeUser(const std::string& userId);
    User getUser(const std::string& userId) const;
    void sendEmail(const std::string& userId, const std::string& message);
    void logActivity(const std::string& userId, const std::string& activity);
    void validateUser(const User& user) const;
    std::string generateReport(const std::vector<User>& users) const;
};

// 遵循单一职责原则
class UserRepository {
public:
    void add(const User& user);
    void remove(const std::string& userId);
    User get(const std::string& userId) const;
    std::vector<User> getAll() const;
};

class EmailService {
public:
    void send(const std::string& email, const std::string& subject, const std::string& message);
};

class ActivityLogger {
public:
    void log(const std::string& userId, const std::string& activity);
};

class UserValidator {
public:
    void validate(const User& user) const;
};

class UserReporter {
public:
    std::string generateReport(const std::vector<User>& users) const;
};

// 协调器类
class UserManager {
public:
    UserManager(UserRepository& repo, EmailService& email, 
                ActivityLogger& logger, UserValidator& validator)
        : repo_(repo), email_(email), logger_(logger), validator_(validator) {}
    
    void addUser(const User& user) {
        validator_.validate(user);
        repo_.add(user);
        logger_.log(user.id, "User added");
        email_.send(user.email, "Welcome", "Your account has been created");
    }
    
    // 其他方法...
    
private:
    UserRepository& repo_;
    EmailService& email_;
    ActivityLogger& logger_;
    UserValidator& validator_;
};
```

**开闭原则示例**：
```cpp
// 违反开闭原则
class ShapeCalculator {
public:
    double calculateArea(const std::string& shapeType, const std::vector<double>& dimensions) {
        if (shapeType == "circle") {
            return 3.14159 * dimensions[0] * dimensions[0];
        } else if (shapeType == "rectangle") {
            return dimensions[0] * dimensions[1];
        } else if (shapeType == "triangle") {
            return 0.5 * dimensions[0] * dimensions[1];
        }
        // 添加新形状需要修改现有代码
        return 0.0;
    }
};

// 遵循开闭原则
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;
};

class Circle : public Shape {
public:
    explicit Circle(double radius) : radius_(radius) {}
    double area() const override {
        return 3.14159 * radius_ * radius_;
    }
    
private:
    double radius_;
};

class Rectangle : public Shape {
public:
    Rectangle(double width, double height) : width_(width), height_(height) {}
    double area() const override {
        return width_ * height_;
    }
    
private:
    double width_;
    double height_;
};

class Triangle : public Shape {
public:
    Triangle(double base, double height) : base_(base), height_(height) {}
    double area() const override {
        return 0.5 * base_ * height_;
    }
    
private:
    double base_;
    double height_;
};

// 添加新形状不需要修改现有代码
class Ellipse : public Shape {
public:
    Ellipse(double semiMajor, double semiMinor) 
        : semiMajor_(semiMajor), semiMinor_(semiMinor) {}
    double area() const override {
        return 3.14159 * semiMajor_ * semiMinor_;
    }
    
private:
    double semiMajor_;
    double semiMinor_;
};

class ShapeCalculator {
public:
    double calculateArea(const Shape& shape) {
        return shape.area();
    }
};
```

**类设计原则**：
- 类应该有清晰的公共接口和私有实现
- 将数据成员设为私有，通过公共方法访问
- 优先使用组合而不是继承
- 遵循RAII原则管理资源
- 每个类应该有单一、明确的职责
- 设计对扩展开放、对修改关闭的类
- 依赖抽象而不是具体实现
- 使用组合而不是继承来提高灵活性
- 保持接口简洁明了，避免过大的接口

### 模块化设计

**规则**：将系统分解为独立的、高内聚的模块

**解释**：模块化设计使代码更容易理解、维护和重用。每个模块应该有明确的接口和职责，模块之间的依赖应该最小化。

**模块接口设计**：
```cpp
// 模块接口示例 (include/project/auth/auth_service.h)
#pragma once

#include <string>
#include <memory>
#include <optional>

namespace project {
namespace auth {

// 用户信息结构
struct User {
    std::string id;
    std::string username;
    std::string email;
    bool isActive;
};

// 认证结果
struct AuthResult {
    bool success;
    std::optional<std::string> token;
    std::optional<std::string> errorMessage;
};

// 认证服务接口
class AuthService {
public:
    virtual ~AuthService() = default;
    
    // 认证用户
    virtual AuthResult authenticate(const std::string& username, const std::string& password) = 0;
    
    // 验证令牌
    virtual bool validateToken(const std::string& token) = 0;
    
    // 获取用户信息
    virtual std::optional<User> getUser(const std::string& userId) = 0;
    
    // 刷新令牌
    virtual std::optional<std::string> refreshToken(const std::string& token) = 0;
};

// 工厂函数
std::unique_ptr<AuthService> createAuthService(const std::string& configPath);

} // namespace auth
} // namespace project
```

**模块化原则**：
- 将相关功能组织到同一模块中
- 模块间应该有明确的接口和依赖关系
- 避免循环依赖
- 使用命名空间来组织相关类和函数
- 将系统分解为独立的、高内聚的模块
- 定义清晰的模块接口，隐藏实现细节
- 使用依赖注入减少模块间的耦合
- 每个模块应该有单一、明确的职责
- 避免循环依赖，保持依赖关系单向
- 使用工厂模式创建模块实例

### 头文件管理

**规则**：有效管理头文件包含，减少编译依赖

**解释**：头文件管理是C++项目中的一个重要方面。不恰当的头文件包含会导致编译时间增加、不必要的依赖和潜在的循环依赖问题。

**头文件包含原则**：
```cpp
// 好的头文件包含示例
#pragma once

// 1. 包含系统头文件
#include <memory>
#include <string>
#include <vector>

// 2. 包含第三方库头文件
#include <nlohmann/json.hpp>

// 3. 包含项目头文件
#include "project/core/base_types.h"
#include "project/utils/logger.h"

// 4. 使用前向声明减少依赖
namespace project {
namespace database {

class DatabaseConnection;  // 前向声明
class QueryResult;         // 前向声明

class Database {
public:
    explicit Database(const std::string& connectionString);
    ~Database();
    
    // 公共接口
    bool connect();
    void disconnect();
    std::unique_ptr<QueryResult> executeQuery(const std::string& query);
    
private:
    std::unique_ptr<DatabaseConnection> connection_;
    std::string connectionString_;
    bool isConnected_;
};

} // namespace database
} // namespace project
```

**前向声明示例**：
```cpp
// 使用前向声明减少头文件依赖
// file: include/project/graphics/renderer.h

#pragma once

#include <string>
#include <memory>

namespace project {
namespace graphics {

// 前向声明
class Window;
class Scene;
class Camera;
class Shader;

class Renderer {
public:
    Renderer();
    ~Renderer();
    
    void initialize(Window* window);
    void render(const Scene& scene, const Camera& camera);
    void setShader(const Shader& shader);
    
private:
    class Impl;  // Pimpl惯用法，完全隐藏实现细节
    std::unique_ptr<Impl> pimpl_;
};

} // namespace graphics
} // namespace project
```

**头文件管理原则**：
- 使用包含保护（include guards）或`#pragma once`防止多重包含
- 只包含必要的头文件
- 在头文件中使用前向声明而不是完整定义，以减少编译依赖
- 将系统头文件放在项目头文件之前
- 优先使用前向声明减少头文件依赖
- 将包含操作限制在必要的范围内
- 在头文件中只包含必要的依赖，其余放在实现文件中
- 使用Pimpl惯用法隐藏实现细节
- 避免循环依赖，必要时使用接口或抽象基类

### 依赖管理

**规则**：明确管理模块间的依赖关系，避免不必要的耦合

**解释**：依赖管理是模块化设计的关键部分。清晰的依赖关系使代码更容易理解、测试和维护。

**依赖注入示例**：
```cpp
// 硬编码依赖（不推荐）
class OrderProcessor {
public:
    OrderProcessor() {
        // 硬编码依赖
        database_ = std::make_unique<Database>("connection_string");
        emailService_ = std::make_unique<EmailService>();
        logger_ = std::make_unique<FileLogger>("orders.log");
    }
    
    void processOrder(const Order& order) {
        // 处理订单
        database_->save(order);
        emailService_->send(order.customerEmail, "Order confirmation");
        logger_->log("Order processed: " + order.id);
    }
    
private:
    std::unique_ptr<Database> database_;
    std::unique_ptr<EmailService> emailService_;
    std::unique_ptr<FileLogger> logger_;
};

// 依赖注入（推荐）
class OrderProcessor {
public:
    // 构造函数注入
    OrderProcessor(Database& database, 
                   EmailService& emailService, 
                   Logger& logger)
        : database_(database), 
          emailService_(emailService), 
          logger_(logger) {}
    
    void processOrder(const Order& order) {
        // 处理订单
        database_.save(order);
        emailService_.send(order.customerEmail, "Order confirmation");
        logger_.log("Order processed: " + order.id);
    }
    
private:
    Database& database_;
    EmailService& emailService_;
    Logger& logger_;
};
```

**依赖管理原则**：
- 依赖关系应该清晰明确，避免隐式依赖
- 使用接口和抽象类减少具体实现之间的依赖
- 避免过度依赖，保持模块的独立性
- 使用依赖注入来管理对象间的依赖关系
- 明确管理模块间的依赖关系
- 使用依赖注入减少硬编码依赖
- 遵循接口隔离原则，避免臃肿的接口
- 控制依赖方向，高层模块不应该依赖低层模块
- 使用适配器模式使不兼容的接口协同工作
- 明确区分公共接口和内部实现细节

---

## 5. 错误处理

### 异常使用

**规则**：异常应该用于处理真正的异常情况，而不是预期的控制流

**解释**：异常是C++中处理错误情况的重要机制，但应该谨慎使用。异常适用于那些不经常发生、但需要特别处理的错误情况，而不是用于正常的程序流程控制。

**异常使用示例**：
```cpp
// 好的做法：异常用于真正的异常情况
class DatabaseConnection {
public:
    void connect(const std::string& connectionString) {
        if (connectionString.empty()) {
            throw std::invalid_argument("Connection string cannot be empty");
        }
        
        // 尝试连接数据库
        if (!tryConnect(connectionString)) {
            throw DatabaseConnectionError("Failed to connect to database");
        }
        
        isConnected_ = true;
    }
    
    void executeQuery(const std::string& query) {
        if (!isConnected_) {
            throw std::runtime_error("Database not connected");
        }
        
        // 执行查询
        try {
            // 执行查询逻辑
            executeQueryInternal(query);
        } catch (const SQLException& e) {
            // 包装底层异常
            throw DatabaseQueryError("Query execution failed: " + std::string(e.what()));
        }
    }

private:
    bool isConnected_ = false;
    // 其他成员...
};

// 坏的做法：异常用于预期控制流
class UserValidator {
public:
    // 不推荐：使用异常处理预期情况
    User findUser(const std::string& userId) {
        try {
            return userRepository_.findById(userId);
        } catch (const UserNotFoundException&) {
            // 用户不存在是预期情况，不应该用异常处理
            return User();
        }
    }
    
    // 推荐：使用optional或错误码处理预期情况
    std::optional<User> findUser(const std::string& userId) {
        return userRepository_.findById(userId);
    }
    
    // 或者使用错误码
    std::pair<bool, User> findUser(const std::string& userId) {
        User user;
        bool found = userRepository_.findById(userId, user);
        return {found, user};
    }
};
```

**自定义异常类示例**：
```cpp
// 自定义异常基类
class ApplicationException : public std::exception {
public:
    explicit ApplicationException(const std::string& message) 
        : message_(message) {}
    
    const char* what() const noexcept override {
        return message_.c_str();
    }

protected:
    std::string message_;
};

// 具体异常类
class DatabaseException : public ApplicationException {
public:
    explicit DatabaseException(const std::string& message) 
        : ApplicationException("Database error: " + message) {}
};

class NetworkException : public ApplicationException {
public:
    explicit NetworkException(const std::string& message) 
        : ApplicationException("Network error: " + message) {}
};

class ValidationException : public ApplicationException {
public:
    explicit ValidationException(const std::string& message) 
        : ApplicationException("Validation error: " + message) {}
};
```

**异常使用原则**：
- 异常应该用于处理真正的异常情况，而不是预期的控制流
- 异常应该提供足够的错误信息，便于调试和错误恢复
- 避免在析构函数中抛出异常
- 使用标准异常类或自定义异常类继承自`std::exception`
- 异常应该是类型安全的，避免使用异常码
- 异常应该包含足够的上下文信息，便于错误定位
- 避免在构造函数中抛出异常，除非对象无法处于有效状态
- 考虑异常的性能开销，在性能关键路径上谨慎使用
- 异常处理应该遵循"捕获最具体的异常"原则
- 异常安全级别应该明确文档化

### RAII (Resource Acquisition Is Initialization)

**规则**：使用RAII管理资源，确保资源在对象生命周期结束时正确释放

**解释**：RAII是C++的核心编程范式之一，它将资源的生命周期与对象的生命周期绑定。当对象创建时获取资源，当对象销毁时自动释放资源，从而避免资源泄漏。

**RAII示例**：
```cpp
// 好的做法：使用RAII管理资源
class FileHandler {
public:
    explicit FileHandler(const std::string& filename) 
        : file_(fopen(filename.c_str(), "r")) {
        if (!file_) {
            throw std::runtime_error("Failed to open file: " + filename);
        }
    }
    
    ~FileHandler() {
        if (file_) {
            fclose(file_);
        }
    }
    
    // 禁用拷贝构造和赋值
    FileHandler(const FileHandler&) = delete;
    FileHandler& operator=(const FileHandler&) = delete;
    
    // 支持移动语义
    FileHandler(FileHandler&& other) noexcept : file_(other.file_) {
        other.file_ = nullptr;
    }
    
    FileHandler& operator=(FileHandler&& other) noexcept {
        if (this != &other) {
            if (file_) {
                fclose(file_);
            }
            file_ = other.file_;
            other.file_ = nullptr;
        }
        return *this;
    }
    
    FILE* get() const { return file_; }
    operator bool() const { return file_ != nullptr; }

private:
    FILE* file_;
};

// 使用RAII的示例
void processFile(const std::string& filename) {
    FileHandler file(filename);
    if (!file) {
        std::cerr << "Failed to open file" << std::endl;
        return;
    }
    
    // 使用文件
    char buffer[1024];
    while (fgets(buffer, sizeof(buffer), file.get())) {
        // 处理文件内容
    }
    
    // 文件会在FileHandler析构时自动关闭
}

// 坏的做法：手动管理资源
void processFileBad(const std::string& filename) {
    FILE* file = fopen(filename.c_str(), "r");
    if (!file) {
        std::cerr << "Failed to open file" << std::endl;
        return;
    }
    
    try {
        // 使用文件
        char buffer[1024];
        while (fgets(buffer, sizeof(buffer), file)) {
            // 处理文件内容
            // 如果这里抛出异常，文件不会被关闭
        }
        
        // 记得关闭文件
        fclose(file);
    } catch (...) {
        // 异常处理中也要关闭文件
        fclose(file);
        throw;
    }
}
```

**智能指针示例**：
```cpp
// 使用unique_ptr管理动态内存
class ResourceManager {
public:
    void addResource(const std::string& name) {
        // unique_ptr会自动管理内存
        resources_[name] = std::make_unique<Resource>(name);
    }
    
    Resource* getResource(const std::string& name) {
        auto it = resources_.find(name);
        return it != resources_.end() ? it->second.get() : nullptr;
    }
    
    // 不需要手动释放资源，unique_ptr会自动处理

private:
    std::unordered_map<std::string, std::unique_ptr<Resource>> resources_;
};

// 使用shared_ptr管理共享资源
class SharedResource {
public:
    static std::shared_ptr<SharedResource> getInstance() {
        // 使用静态局部变量实现单例模式
        static std::shared_ptr<SharedResource> instance = std::make_shared<SharedResource>();
        return instance;
    }
    
    void doSomething() {
        // 资源操作
    }

private:
    SharedResource() = default;
};

void useSharedResource() {
    auto resource = SharedResource::getInstance();
    resource->doSomething();
    // 当最后一个shared_ptr被销毁时，资源会被自动释放
}
```

**RAII原则**：
- 使用RAII管理资源，确保资源在对象生命周期结束时正确释放
- 使用智能指针（`std::unique_ptr`, `std::shared_ptr`）管理动态内存
- 使用标准容器管理动态数组
- 自定义资源管理类应遵循RAII原则
- 资源获取应该与对象构造绑定，资源释放应该与对象析构绑定
- 避免裸指针和手动资源管理，使用RAII封装资源
- 为所有资源（文件、锁、内存、连接等）创建RAII包装类
- 遵循"资源获取即初始化"原则，在构造函数中获取资源
- 使用移动语义转移资源所有权，避免不必要的拷贝
- 确保RAII类是异常安全的，即使在异常情况下也能正确释放资源

### 异常安全

**规则**：函数应该提供基本的异常安全保证，关键函数应提供强异常安全保证

**解释**：异常安全是指当异常发生时，程序能够保持一致的状态，不会泄漏资源，也不会破坏数据结构。C++中有三个级别的异常安全保证：基本保证、强保证和不抛出保证。

**异常安全级别示例**：
```cpp
// 基本异常安全保证：不泄漏资源，但可能改变对象状态
class BasicExceptionSafe {
public:
    void processData(const std::vector<int>& data) {
        // 使用RAII管理资源，确保不泄漏
        auto tempBuffer = std::make_unique<char[]>(data.size() * sizeof(int));
        
        try {
            // 处理数据，如果抛出异常，tempBuffer会自动释放
            processDataInternal(tempBuffer.get(), data);
            
            // 如果处理成功，更新对象状态
            processedData_ = data;
            isProcessed_ = true;
        } catch (...) {
            // 异常发生时，对象状态可能改变，但资源不会泄漏
            isProcessed_ = false;  // 重置状态
            throw;  // 重新抛出异常
        }
    }

private:
    std::vector<int> processedData_;
    bool isProcessed_ = false;
};

// 强异常安全保证：操作失败时对象状态不变
class StrongExceptionSafe {
public:
    void updateData(const std::vector<int>& newData) {
        // 创建临时副本
        std::vector<int> tempData = data_;
        
        try {
            // 在临时数据上执行操作
            modifyData(tempData, newData);
            
            // 只有在所有操作成功后才更新对象状态
            data_.swap(tempData);  // 无异常交换操作
        } catch (...) {
            // 异常发生时，对象状态保持不变
            throw;
        }
    }

private:
    std::vector<int> data_;
    
    void modifyData(std::vector<int>& target, const std::vector<int>& source) {
        // 可能抛出异常的修改操作
        if (target.size() != source.size()) {
            throw std::invalid_argument("Size mismatch");
        }
        
        for (size_t i = 0; i < target.size(); ++i) {
            target[i] = source[i] * 2;  // 可能抛出异常
        }
    }
};

// 不抛出保证：函数承诺不抛出异常
class NoThrowSafe {
public:
    // 使用noexcept指定函数不抛出异常
    void clearData() noexcept {
        // 只执行不抛出异常的操作
        data_.clear();
        isInitialized_ = false;
    }
    
    // 析构函数应该总是不抛出异常
    ~NoThrowSafe() noexcept {
        // 清理资源，不抛出异常
        clearData();
    }

private:
    std::vector<int> data_;
    bool isInitialized_ = false;
};
```

**异常安全的拷贝赋值运算符示例**：
```cpp
// 不安全的拷贝赋值运算符
class UnsafeCopy {
public:
    UnsafeCopy& operator=(const UnsafeCopy& other) {
        if (this != &other) {
            delete[] data_;  // 1. 释放旧资源
            
            data_ = new int[other.size_];  // 2. 分配新资源，可能抛出异常
            size_ = other.size_;
            
            std::copy(other.data_, other.data_ + size_, data_);  // 3. 复制数据，可能抛出异常
        }
        return *this;
    }

private:
    int* data_ = nullptr;
    size_t size_ = 0;
};

// 异常安全的拷贝赋值运算符（使用copy-and-swap惯用法）
class ExceptionSafeCopy {
public:
    ExceptionSafeCopy(const ExceptionSafeCopy& other) 
        : data_(new int[other.size_]), size_(other.size_) {
        std::copy(other.data_, other.data_ + size_, data_);
    }
    
    ExceptionSafeCopy& operator=(ExceptionSafeCopy other) {  // 注意：按值传递参数
        if (this != &other) {
            swap(*this, other);  // 交换*this和other
        }
        return *this;
    }
    
    friend void swap(ExceptionSafeCopy& first, ExceptionSafeCopy& second) noexcept {
        using std::swap;
        swap(first.data_, second.data_);
        swap(first.size_, second.size_);
    }

private:
    int* data_ = nullptr;
    size_t size_ = 0;
};
```

**异常安全原则**：
- 函数应该提供基本的异常安全保证（不泄漏资源）
- 关键函数应该提供强异常安全保证（操作失败时状态不变）
- 使用RAII和智能指针确保异常安全
- 在构造函数中抛出异常时，确保已初始化的成员正确析构
- 析构函数应该不抛出异常，使用noexcept标记
- 使用copy-and-swap惯用法实现异常安全的赋值运算符
- 在可能抛出异常的操作之前，确保所有资源已获取
- 使用临时变量和swap操作实现强异常安全保证
- 避免在构造函数中执行可能抛出异常的复杂操作
- 明确文档化函数的异常安全级别

### 错误码与异常的选择

**规则**：根据错误类型和上下文选择适当的错误处理机制

**解释**：错误码和异常各有优缺点，应该根据具体情况选择。错误码适用于预期可能发生的错误，而异常适用于真正的异常情况。

**错误码使用示例**：
```cpp
// 使用错误码处理预期错误
enum class ErrorCode {
    Success = 0,
    InvalidInput,
    NotFound,
    PermissionDenied,
    NetworkError,
    Timeout
};

class Result {
public:
    Result(ErrorCode code, const std::string& message = "") 
        : code_(code), message_(message) {}
    
    bool isSuccess() const { return code_ == ErrorCode::Success; }
    ErrorCode getErrorCode() const { return code_; }
    const std::string& getMessage() const { return message_; }

private:
    ErrorCode code_;
    std::string message_;
};

class UserService {
public:
    Result findUser(const std::string& userId, User& outUser) {
        if (userId.empty()) {
            return Result(ErrorCode::InvalidInput, "User ID cannot be empty");
        }
        
        auto it = users_.find(userId);
        if (it == users_.end()) {
            return Result(ErrorCode::NotFound, "User not found");
        }
        
        outUser = it->second;
        return Result(ErrorCode::Success);
    }

private:
    std::unordered_map<std::string, User> users_;
};

// 使用Result的示例
void useUserService() {
    UserService service;
    User user;
    
    Result result = service.findUser("user123", user);
    if (!result.isSuccess()) {
        switch (result.getErrorCode()) {
            case ErrorCode::InvalidInput:
                std::cerr << "Invalid input: " << result.getMessage() << std::endl;
                break;
            case ErrorCode::NotFound:
                std::cerr << "User not found: " << result.getMessage() << std::endl;
                break;
            default:
                std::cerr << "Error: " << result.getMessage() << std::endl;
                break;
        }
        return;
    }
    
    // 使用找到的用户
    std::cout << "Found user: " << user.getName() << std::endl;
}
```

**std::optional使用示例**：
```cpp
// 使用optional处理可能不存在的值
class UserRepository {
public:
    std::optional<User> findById(const std::string& userId) const {
        auto it = users_.find(userId);
        if (it != users_.end()) {
            return it->second;
        }
        return std::nullopt;
    }

private:
    std::unordered_map<std::string, User> users_;
};

// 使用optional的示例
void useUserRepository() {
    UserRepository repository;
    
    auto userOpt = repository.findById("user123");
    if (userOpt) {
        // 用户存在
        const User& user = *userOpt;
        std::cout << "Found user: " << user.getName() << std::endl;
    } else {
        // 用户不存在
        std::cout << "User not found" << std::endl;
    }
}
```

**std::expected使用示例（C++23）**：
```cpp
// 使用expected处理可能失败的操作
template<typename T, typename E>
using Expected = std::expected<T, E>;

class Database {
public:
    Expected<User, DatabaseError> getUser(const std::string& userId) {
        try {
            // 尝试从数据库获取用户
            User user = queryUser(userId);
            return user;
        } catch (const SQLException& e) {
            return DatabaseError(DatabaseError::QueryFailed, e.what());
        }
    }

private:
    User queryUser(const std::string& userId) {
        // 数据库查询逻辑
        // 可能抛出SQLException
    }
};

// 使用expected的示例
void useDatabase() {
    Database db;
    
    auto result = db.getUser("user123");
    if (result) {
        // 成功获取用户
        const User& user = result.value();
        std::cout << "Found user: " << user.getName() << std::endl;
    } else {
        // 获取用户失败
        const DatabaseError& error = result.error();
        std::cerr << "Database error: " << error.getMessage() << std::endl;
    }
}
```

**错误处理选择原则**：
- 对于预期可能发生的错误，使用错误码或`std::optional`
- 对于真正的异常情况，使用异常
- 在性能关键代码中，考虑使用错误码而不是异常
- 保持一致的错误处理策略，避免混合使用异常和错误码
- 对于可能不存在的值，使用`std::optional`
- 对于可能失败的操作，考虑使用`std::expected`（C++23）
- 在API边界处考虑将异常转换为错误码，提高兼容性
- 在内部实现中，优先使用异常处理错误，简化代码逻辑
- 对于错误处理路径频繁执行的代码，使用错误码提高性能
- 根据项目团队的经验和偏好选择错误处理策略，保持一致性

---

## 6. 注释规范

### 何时注释

#### 应该注释的情况
- **解释"为什么"而不是"是什么"**：代码本身应该说明"是什么"，注释应该解释"为什么"
- **复杂的算法或业务逻辑**：当实现复杂算法或业务规则时，添加注释解释思路
- **可能引起误解的代码**：对于看似不直观但实际上正确的代码添加解释
- **公共API**：为公共接口添加文档注释，说明用途、参数和返回值
- **临时解决方案**：标记临时代码或变通方案，说明后续改进计划
- **性能关键代码**：解释为什么选择某种实现方式而不是更直观的方式
- **非显而易见的决策**：解释设计决策的原因，特别是当有多种选择时
- **外部依赖**：解释为什么需要特定的外部库或依赖
- **约束条件**：说明代码必须满足的约束或限制条件
- **已知问题**：标记已知的问题或限制，以及可能的解决方案

#### 不应该注释的情况
- **自解释的代码**：好的代码不需要注释来解释基本功能
- **过时的注释**：没有及时更新的注释比没有注释更糟糕
- **冗余的注释**：重复代码已有信息的注释
- **明显的代码**：对于显而易见的代码添加注释是多余的
- **版本控制信息**：不要在注释中添加版本控制信息（如作者、日期等）
- **注释掉的代码**：删除不再需要的代码，不要注释掉

### 如何注释

#### 注释原则
- **简洁明了**：用最少的文字表达最完整的信息
- **准确无误**：确保注释与代码完全一致
- **保持更新**：修改代码时同步更新相关注释
- **避免歧义**：使用明确的语言，避免可能引起误解的表达
- **关注重点**：突出重要信息，避免无关细节
- **使用标准语言**：避免使用俚语、缩写或行话
- **考虑受众**：根据读者的技术水平调整注释的详细程度

#### 注释位置
- **代码之前**：通常将注释放在所描述的代码之前
- **代码旁边**：对于单行解释，可以将注释放在代码旁边
- **文件头部**：在文件开头添加文件级别注释
- **函数/类之前**：在函数或类定义之前添加文档注释
- **复杂代码块内部**：对于复杂代码块，可以在内部添加行内注释

#### 注释风格
- **单行注释**：使用`//`进行单行注释
- **多行注释**：使用`/* */`进行多行注释，或连续的单行注释
- **对齐注释**：对齐相关注释以提高可读性
- **避免行末长注释**：不要在代码行末尾添加过长的注释
- **注释缩进**：保持注释与所描述代码的缩进一致

#### 注释示例

**好的注释示例**：
```cpp
// 使用二分查找而非线性查找，因为数据已排序且可能很大
int findElement(const std::vector<int>& sortedData, int target) {
    int left = 0;
    int right = static_cast<int>(sortedData.size()) - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2; // 防止溢出
        
        if (sortedData[mid] == target) {
            return mid;
        } else if (sortedData[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return -1; // 未找到
}

/*
 * 计算两点之间的欧几里得距离
 * 
 * 参数:
 *   x1, y1 - 第一个点的坐标
 *   x2, y2 - 第二个点的坐标
 * 
 * 返回值:
 *   两点之间的距离
 * 
 * 异常:
 *   无
 */
double calculateDistance(double x1, double y1, double x2, double y2) {
    double dx = x2 - x1;
    double dy = y2 - y1;
    return sqrt(dx * dx + dy * dy);
}
```

**不好的注释示例**：
```cpp
// 声明一个整型变量
int count;

// 循环遍历数组
for (int i = 0; i < size; ++i) {
    // 将数组元素加到总和上
    sum += array[i];
}

// 这个函数计算总和
int calculateSum(int* array, int size) {
    int sum = 0;
    // TODO: 优化这个循环
    for (int i = 0; i < size; ++i) {
        sum += array[i];
    }
    return sum;
}
```

### 文档注释

#### Doxygen风格注释
- **文件注释**：使用`/** ... */`格式添加文件级别注释
- **类注释**：在类定义前添加文档注释，说明类的用途和用法
- **函数注释**：包含参数说明、返回值说明和异常说明
- **成员变量注释**：解释成员变量的用途和约束
- **示例代码**：为复杂API提供使用示例

#### 文档注释示例

```cpp
/**
 * @file vector_utils.h
 * @brief 向量操作工具函数集合
 * @author John Doe
 * @date 2023-05-15
 */

/**
 * @class Vector2D
 * @brief 表示二维向量的类
 * 
 * 该类提供了基本的二维向量操作，包括加法、减法、
 * 点积、叉积等运算。向量使用双精度浮点数存储。
 */
class Vector2D {
public:
    /**
     * @brief 构造一个二维向量
     * @param x X坐标分量，默认为0.0
     * @param y Y坐标分量，默认为0.0
     */
    Vector2D(double x = 0.0, double y = 0.0);
    
    /**
     * @brief 计算向量的模长
     * @return 向量的模长
     * 
     * 该方法使用欧几里得范数计算向量的长度：
     * sqrt(x^2 + y^2)
     */
    double magnitude() const;
    
    /**
     * @brief 计算与另一个向量的点积
     * @param other 另一个向量
     * @return 两个向量的点积
     * 
     * 点积计算公式：x1*x2 + y1*y2
     * 
     * @throws std::invalid_argument 如果向量为空
     */
    double dotProduct(const Vector2D& other) const;
    
    /**
     * @brief 将向量归一化
     * @return 归一化后的向量
     * 
     * 归一化是将向量长度变为1的过程，保持方向不变。
     * 如果向量长度为0，则抛出异常。
     * 
     * @throws std::runtime_error 如果向量长度为0
     */
    Vector2D normalize() const;

private:
    double x_; ///< X坐标分量
    double y_; ///< Y坐标分量
};
```

### 特殊注释

#### TODO注释
- **格式**：使用`// TODO: 描述`或`/* TODO: 描述 */`格式
- **内容**：清晰描述需要完成的任务
- **责任人**：如果可能，添加责任人信息
- **优先级**：考虑添加优先级信息

```cpp
// TODO: 优化这个算法，当前时间复杂度为O(n^2)
int findDuplicates(const std::vector<int>& data) {
    // 实现略
}

/* TODO: 高优先级 - 添加输入验证以防止缓冲区溢出
 * 责任人：开发团队
 * 截止日期：2023-06-30
 */
void processData(char* buffer, int size) {
    // 实现略
}
```

#### FIXME注释
- **用途**：标记需要修复的问题
- **描述**：清晰描述问题及其影响
- **解决方案**：如果可能，提供解决方案建议

```cpp
// FIXME: 当输入为负数时，此函数会产生不正确的结果
int calculateSquareRoot(int value) {
    // 实现略
}
```

#### HACK注释
- **用途**：标记临时或不优雅的解决方案
- **原因**：解释为什么需要这种变通方法
- **计划**：说明长期解决方案计划

```cpp
// HACK: 由于第三方库的限制，我们使用这种变通方法
// 计划在下个版本中替换为更优雅的解决方案
void workaroundForLibraryBug() {
    // 实现略
}
```

#### WARNING注释
- **用途**：标记潜在的危险或需要注意的地方
- **风险**：明确说明风险和可能的后果
- **预防**：提供预防措施或注意事项

```cpp
// WARNING: 此函数不是线程安全的，多线程环境下使用需要外部同步
void nonThreadSafeFunction() {
    // 实现略
}
```

### 注释最佳实践

1. **保持注释与代码同步**：修改代码时立即更新相关注释
2. **定期审查注释**：定期检查代码库中的注释是否仍然准确
3. **使用一致的注释风格**：在整个项目中使用统一的注释风格
4. **避免注释掉代码**：使用版本控制系统管理代码历史，不要注释掉代码
5. **编写自解释的代码**：优先编写清晰的代码，而不是依赖注释解释
6. **考虑国际化**：如果团队使用多种语言，考虑使用英语编写注释
7. **使用工具生成文档**：使用Doxygen等工具从注释生成API文档
8. **避免过度注释**：不要为显而易见的代码添加注释
9. **关注"为什么"**：注释应该解释代码背后的原因，而不是代码本身
10. **提供上下文**：为代码提供必要的上下文信息，帮助理解其用途

---

## 7. 代码风格

### 格式一致性

#### 统一代码风格的重要性
- **提高可读性**：一致的代码风格使代码更容易阅读和理解
- **减少认知负担**：开发者不必适应不同的风格，可以专注于代码逻辑
- **促进协作**：团队成员可以更容易地理解和修改彼此的代码
- **简化维护**：一致的代码风格使代码维护更加容易
- **专业形象**：一致的代码风格体现团队的专业性

#### 实现一致性的方法
- **使用代码格式化工具**：配置并使用clang-format等工具自动格式化代码
- **制定团队规范**：制定明确的代码风格指南并确保所有成员遵循
- **集成到开发流程**：将代码风格检查集成到CI/CD流程中
- **定期审查**：定期进行代码风格审查和重构
- **使用编辑器配置**：配置编辑器或IDE自动应用代码风格

#### clang-format配置示例

```yaml
# .clang-format 文件示例
BasedOnStyle: Google
IndentWidth: 4
TabWidth: 4
UseTab: Never
ColumnLimit: 100
AccessModifierOffset: -2
NamespaceIndentation: None
BreakBeforeBraces: Attach
AllowShortFunctionsOnASingleLine: Empty
AllowShortIfStatementsOnASingleLine: false
AllowShortLoopsOnASingleLine: false
```

### 缩进和空格

#### 缩进规则
- **使用空格而非制表符**：避免不同编辑器显示不一致的问题
- **缩进大小**：推荐使用4个空格作为缩进单位
- **对齐缩进**：使用额外的空格对齐相关代码行
- **续行缩进**：断行后的续行应该有额外的缩进，通常为8个空格

#### 空格使用规则
- **运算符周围**：在二元运算符两侧添加空格：`a = b + c`
- **逗号后**：在逗号后添加空格：`function(a, b, c)`
- **分号后**：在分号后添加空格：`for (int i = 0; i < n; ++i)`
- **控制关键字后**：在if、while、for等关键字后添加空格：`if (condition)`
- **函数名与括号间**：函数名与左括号间不添加空格：`function()`
- **括号内**：左括号后和右括号前不添加空格：`if (a > b)`
- **模板参数**：模板参数列表与函数参数列表类似：`template<typename T>`

#### 缩进和空格示例

```cpp
// 好的缩进和空格使用
class Calculator {
public:
    double calculateSum(double a, double b) {
        return a + b;
    }
    
    bool isPositive(double value) {
        return value > 0.0;
    }
    
    void processItems(const std::vector<int>& items) {
        for (size_t i = 0; i < items.size(); ++i) {
            if (items[i] > 0) {
                // 处理正数项
                handlePositiveItem(items[i]);
            } else if (items[i] < 0) {
                // 处理负数项
                handleNegativeItem(items[i]);
            } else {
                // 处理零值项
                handleZeroItem();
            }
        }
    }

private:
    void handlePositiveItem(int item) {
        // 实现略
    }
    
    void handleNegativeItem(int item) {
        // 实现略
    }
    
    void handleZeroItem() {
        // 实现略
    }
};

// 长表达式的断行和缩进
bool isComplexCondition(int a, int b, int c, int d, int e, int f) {
    return (a > b && c < d) || 
           (e == f && a != c) || 
           (b + c > d + e && f > 0);
}
```

### 空行使用

#### 空行使用原则
- **逻辑分组**：使用空行将逻辑相关的代码分组
- **函数定义之间**：在函数定义之间使用空行分隔
- **类成员之间**：在类的不同访问修饰符之间使用空行
- **代码块之间**：在逻辑相关的代码块之间使用空行
- **避免过多空行**：避免连续使用过多的空行

#### 具体空行使用规则
- **文件级别**：文件开头可以有一个空行，文件末尾应该有一个空行
- **函数之间**：函数定义之间使用一个或两个空行
- **函数内部**：函数内部在逻辑相关的代码块之间使用空行
- **类定义**：类定义的开始和结束处可以有空行
- **命名空间**：命名空间的开始和结束处可以有空行

#### 空行使用示例

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

namespace utils {

// 工具函数：查找最大值
int findMax(const std::vector<int>& numbers) {
    if (numbers.empty()) {
        return 0;
    }
    
    int max = numbers[0];
    for (size_t i = 1; i < numbers.size(); ++i) {
        if (numbers[i] > max) {
            max = numbers[i];
        }
    }
    
    return max;
}

// 工具函数：计算平均值
double calculateAverage(const std::vector<int>& numbers) {
    if (numbers.empty()) {
        return 0.0;
    }
    
    int sum = 0;
    for (int num : numbers) {
        sum += num;
    }
    
    return static_cast<double>(sum) / numbers.size();
}

} // namespace utils

class DataProcessor {
public:
    DataProcessor() = default;
    
    void processData(const std::vector<int>& data) {
        if (data.empty()) {
            return;
        }
        
        int max = utils::findMax(data);
        double avg = utils::calculateAverage(data);
        
        std::cout << "Max value: " << max << std::endl;
        std::cout << "Average value: " << avg << std::endl;
    }

private:
    std::vector<int> data_;
};
```

### 括号风格

#### 常见括号风格
- **K&R风格**：左括号与控制语句在同一行，右括号单独一行
- **Allman风格**：左括号和右括号都单独一行
- **Whitesmiths风格**：左括号和右括号都缩进一级
- **GNU风格**：左括号和右括号都缩进两级，函数名与左括号间有空行

#### 推荐的括号风格
- **选择一种风格并保持一致**：无论选择哪种风格，都要在整个项目中保持一致
- **使用括号即使对于单行语句**：即使条件语句只有一行，也使用括号避免歧义
- **对齐括号**：右括号应该与对应的左括号对齐

#### 括号风格示例

```cpp
// K&R风格示例
if (condition) {
    // 代码块
} else {
    // 代码块
}

for (int i = 0; i < n; ++i) {
    // 循环体
}

while (condition) {
    // 循环体
}

do {
    // 循环体
} while (condition);

switch (value) {
    case 1:
        // 代码块
        break;
    case 2:
        // 代码块
        break;
    default:
        // 默认代码块
        break;
}

// Allman风格示例
if (condition)
{
    // 代码块
}
else
{
    // 代码块
}

// 即使是单行语句也使用括号
if (condition)
{
    return value;
}
```

### 行长度

#### 行长度限制
- **推荐限制**：通常限制行长度为80-100个字符
- **考虑显示设备**：考虑不同显示设备的显示能力
- **提高可读性**：适当的行长度可以提高代码可读性
- **便于并排显示**：较短的行长度便于并排显示多个文件

#### 断行规则
- **在逻辑位置断行**：在运算符后、逗号后等逻辑位置断行
- **避免在任意位置断行**：不要在单词中间或标识符中间断行
- **续行缩进**：断行后的续行应该有适当的缩进
- **对齐多行表达式**：对齐多行函数调用或参数列表

#### 行长度和断行示例

```cpp
// 好的断行示例
bool isComplexCondition(int a, int b, int c, int d, int e, int f) {
    return (a > b && c < d) || 
           (e == f && a != c) || 
           (b + c > d + e && f > 0);
}

// 函数调用的断行
void processLargeDataSet(const std::vector<std::pair<std::string, int>>& data,
                         const std::string& outputFileName,
                         bool enableVerboseLogging) {
    // 函数实现
}

// 模板参数的断行
template<typename T,
         typename U = std::allocator<T>,
         typename V = std::vector<T, U>>
class ComplexContainer {
    // 类实现
};

// 长字符串的处理
std::string getLongErrorMessage() {
    return "This is a very long error message that needs to be "
           "broken into multiple lines to maintain reasonable "
           "line length and improve readability.";
}
```

### 其他代码风格指南

#### 命名空间使用
- **避免using指令**：在头文件中避免使用`using namespace`指令
- **使用using声明**：在源文件中使用`using`声明代替`using namespace`指令
- **嵌套命名空间**：使用嵌套命名空间组织代码
- **匿名命名空间**：使用匿名命名空间限制符号的作用域

#### const和constexpr使用
- **优先使用const**：对于不会修改的变量使用`const`
- **使用constexpr**：对于编译时常量使用`constexpr`
- **const成员函数**：对于不修改对象状态的成员函数使用`const`
- **const引用参数**：对于不修改的参数使用const引用

#### 初始化列表
- **使用初始化列表**：在构造函数中使用初始化列表初始化成员
- **保持顺序一致**：初始化列表中的顺序应该与成员声明顺序一致
- **使用{}初始化**：优先使用`{}`初始化语法

#### 代码风格示例

```cpp
#include <vector>
#include <string>
#include <memory>

// 命名空间使用
namespace data_processing {

// 使用constexpr定义编译时常量
constexpr size_t MAX_BUFFER_SIZE = 1024;

// 类定义
class DataProcessor {
public:
    // 使用初始化列表
    DataProcessor(size_t bufferSize = MAX_BUFFER_SIZE)
        : buffer_(bufferSize), isInitialized_(false) {
        initialize();
    }
    
    // const成员函数
    size_t getBufferSize() const {
        return buffer_.size();
    }
    
    // const引用参数
    void processData(const std::vector<int>& data) {
        // 实现略
    }

private:
    void initialize() {
        isInitialized_ = true;
    }
    
    std::vector<int> buffer_;
    bool isInitialized_;
};

// 使用using声明
using DataProcessorPtr = std::unique_ptr<DataProcessor>;

} // namespace data_processing

// 使用{}初始化
int main() {
    data_processing::DataProcessorPtr processor = 
        std::make_unique<data_processing::DataProcessor>(512);
    
    std::vector<int> data{1, 2, 3, 4, 5};
    processor->processData(data);
    
    return 0;
}
```

### 代码风格工具和自动化

#### clang-format
- **配置文件**：使用`.clang-format`文件配置代码风格
- **集成到编辑器**：将clang-format集成到编辑器或IDE
- **CI/CD集成**：将代码格式检查集成到CI/CD流程
- **自动修复**：使用clang-format自动修复代码风格问题

#### 其他工具
- **clang-tidy**：检查代码风格和潜在问题
- **EditorConfig**：跨编辑器的代码风格配置
- **pre-commit钩子**：在提交前自动检查和修复代码风格

#### 代码风格自动化示例

```bash
# 格式化整个项目
find . -name "*.cpp" -o -name "*.h" | xargs clang-format -i

# 检查代码风格问题
find . -name "*.cpp" -o -name "*.h" | xargs clang-tidy

# Git pre-commit钩子示例
#!/bin/sh
# .git/hooks/pre-commit

# 格式化代码
git diff --cached --name-only --diff-filter=ACM | grep -E '\.(cpp|h)$' | xargs clang-format -i

# 检查是否有修改
if ! git diff --quiet; then
    echo "Code was formatted. Please review and commit again."
    exit 1
fi
```

---

## 8. 常见反模式

### 代码重复

#### 代码重复的问题
- **维护困难**：修改需要在多个地方进行，容易遗漏
- **不一致风险**：重复代码可能变得不一致，导致错误
- **代码膨胀**：增加代码库大小，降低可读性
- **测试复杂**：需要为重复代码编写重复的测试

#### 识别代码重复
- **相同或相似的代码块**：查找完全相同或非常相似的代码片段
- **相同逻辑不同实现**：相同业务逻辑的不同实现方式
- **相似的结构和模式**：使用相似结构和模式的代码
- **使用工具检测**：使用静态分析工具检测重复代码

#### 解决代码重复的方法
- **提取函数**：将重复代码提取为公共函数
- **使用模板**：对于类型相关的重复代码使用模板
- **继承和多态**：使用继承和多态处理行为相关的重复
- **组合模式**：使用组合模式重用代码
- **宏定义**：在适当情况下使用宏定义（谨慎使用）

#### 代码重复示例

```cpp
// 代码重复示例 - 处理不同类型的容器
void processIntegers(const std::vector<int>& data) {
    for (const auto& item : data) {
        if (item > 0) {
            std::cout << "Positive: " << item << std::endl;
        } else if (item < 0) {
            std::cout << "Negative: " << item << std::endl;
        } else {
            std::cout << "Zero" << std::endl;
        }
    }
}

void processDoubles(const std::vector<double>& data) {
    for (const auto& item : data) {
        if (item > 0.0) {
            std::cout << "Positive: " << item << std::endl;
        } else if (item < 0.0) {
            std::cout << "Negative: " << item << std::endl;
        } else {
            std::cout << "Zero" << std::endl;
        }
    }
}

// 解决方案：使用模板
template<typename T>
void processNumbers(const std::vector<T>& data) {
    for (const auto& item : data) {
        if (item > static_cast<T>(0)) {
            std::cout << "Positive: " << item << std::endl;
        } else if (item < static_cast<T>(0)) {
            std::cout << "Negative: " << item << std::endl;
        } else {
            std::cout << "Zero" << std::endl;
        }
    }
}
```

### 过度设计

#### 过度设计的问题
- **复杂性增加**：不必要的复杂性使代码难以理解和维护
- **开发成本高**：过度设计增加了开发和维护成本
- **性能影响**：过度抽象可能导致性能下降
- **过度工程化**：为简单问题创建过于复杂的解决方案

#### 识别过度设计
- **过度抽象**：为简单问题创建过多的抽象层
- **不必要的灵活性**：提供当前不需要的灵活性
- **过度泛化**：过度泛化使代码难以理解
- **过早优化**：在没有性能需求的情况下进行优化

#### 避免过度设计的原则
- **YAGNI原则**：You Aren't Gonna Need It - 不实现当前不需要的功能
- **KISS原则**：Keep It Simple, Stupid - 保持简单
- **最小可行性产品**：实现最小可用功能，然后根据需要扩展
- **迭代设计**：随着需求变化逐步演进设计

#### 过度设计示例

```cpp
// 过度设计示例 - 简单的日志记录器过度抽象
class ILogger {
public:
    virtual ~ILogger() = default;
    virtual void log(const std::string& message) = 0;
    virtual void setLogLevel(LogLevel level) = 0;
    virtual LogLevel getLogLevel() const = 0;
    virtual void flush() = 0;
    virtual void close() = 0;
};

class FileLogger : public ILogger {
    // 实现略
};

class ConsoleLogger : public ILogger {
    // 实现略
};

class NetworkLogger : public ILogger {
    // 实现略
};

class LoggerFactory {
public:
    static std::unique_ptr<ILogger> createLogger(LoggerType type) {
        // 实现略
    }
};

// 简单的解决方案
class SimpleLogger {
public:
    enum class Type {
        File,
        Console
    };
    
    static void log(Type type, const std::string& message) {
        switch (type) {
            case Type::File:
                logToFile(message);
                break;
            case Type::Console:
                std::cout << message << std::endl;
                break;
        }
    }

private:
    static void logToFile(const std::string& message) {
        // 实现略
    }
};
```

### 魔法数字

#### 魔法数字的问题
- **可读性差**：数字本身不表达任何含义
- **维护困难**：修改需要在多处进行，容易遗漏
- **错误风险**：手动输入数字容易出错
- **理解困难**：新开发者难以理解数字的含义

#### 识别魔法数字
- **硬编码数字**：直接在代码中使用的数字
- **重复出现的数字**：在多处出现的相同数字
- **有特定含义的数字**：有特定业务或技术含义的数字
- **配置参数**：应该可配置的参数值

#### 解决魔法数字的方法
- **命名常量**：使用有意义的常量名代替数字
- **枚举类型**：对于相关的常量使用枚举
- **配置文件**：将可变参数放入配置文件
- **宏定义**：在适当情况下使用宏定义

#### 魔法数字示例

```cpp
// 魔法数字示例
void processBuffer(char* buffer) {
    for (int i = 0; i < 1024; ++i) {
        if (buffer[i] == 13) {  // 回车符
            buffer[i] = 10;     // 换行符
        }
    }
}

bool isValidAge(int age) {
    return age >= 18 && age <= 65;
}

// 解决方案：使用命名常量
namespace constants {
    constexpr int BUFFER_SIZE = 1024;
    constexpr char CARRIAGE_RETURN = 13;
    constexpr char LINE_FEED = 10;
    constexpr int MIN_ADULT_AGE = 18;
    constexpr int MAX_WORKING_AGE = 65;
}

void processBuffer(char* buffer) {
    for (int i = 0; i < constants::BUFFER_SIZE; ++i) {
        if (buffer[i] == constants::CARRIAGE_RETURN) {
            buffer[i] = constants::LINE_FEED;
        }
    }
}

bool isValidAge(int age) {
    return age >= constants::MIN_ADULT_AGE && age <= constants::MAX_WORKING_AGE;
}
```

### 过长函数

#### 过长函数的问题
- **可读性差**：长函数难以理解和跟踪
- **职责不清**：长函数通常承担多个职责
- **测试困难**：难以对长函数进行单元测试
- **重用性低**：长函数中的部分逻辑难以重用

#### 识别过长函数
- **行数过多**：通常超过30-50行的函数
- **多个职责**：函数处理多个不相关的任务
- **复杂度高**：函数有复杂的控制流程
- **参数过多**：函数有大量的参数

#### 解决过长函数的方法
- **提取函数**：将长函数分解为多个小函数
- **单一职责**：确保每个函数只做一件事
- **减少参数**：使用结构体或类封装相关参数
- **简化控制流**：使用早期返回和卫语句简化控制流

#### 过长函数示例

```cpp
// 过长函数示例
void processOrder(Order& order) {
    // 验证订单
    if (order.items.empty()) {
        throw std::invalid_argument("Order cannot be empty");
    }
    
    for (const auto& item : order.items) {
        if (item.quantity <= 0) {
            throw std::invalid_argument("Item quantity must be positive");
        }
        if (item.price <= 0) {
            throw std::invalid_argument("Item price must be positive");
        }
    }
    
    // 计算总价
    double total = 0.0;
    for (const auto& item : order.items) {
        total += item.quantity * item.price;
    }
    
    // 应用折扣
    if (order.customerType == CustomerType::Premium) {
        total *= 0.9;  // 10% 折扣
    } else if (order.customerType == CustomerType::VIP) {
        total *= 0.8;  // 20% 折扣
    }
    
    // 检查库存
    for (const auto& item : order.items) {
        auto inventory = getInventory(item.productId);
        if (inventory < item.quantity) {
            throw std::runtime_error("Insufficient inventory");
        }
    }
    
    // 更新库存
    for (const auto& item : order.items) {
        updateInventory(item.productId, -item.quantity);
    }
    
    // 保存订单
    order.total = total;
    order.status = OrderStatus::Processed;
    saveOrder(order);
    
    // 发送确认邮件
    sendConfirmationEmail(order.customerEmail, order.id);
}

// 解决方案：分解为多个小函数
void processOrder(Order& order) {
    validateOrder(order);
    double total = calculateOrderTotal(order);
    applyDiscount(order, total);
    checkInventory(order);
    updateInventoryForOrder(order);
    finalizeOrder(order, total);
    sendOrderConfirmation(order);
}

void validateOrder(const Order& order) {
    if (order.items.empty()) {
        throw std::invalid_argument("Order cannot be empty");
    }
    
    for (const auto& item : order.items) {
        if (item.quantity <= 0) {
            throw std::invalid_argument("Item quantity must be positive");
        }
        if (item.price <= 0) {
            throw std::invalid_argument("Item price must be positive");
        }
    }
}

double calculateOrderTotal(const Order& order) {
    double total = 0.0;
    for (const auto& item : order.items) {
        total += item.quantity * item.price;
    }
    return total;
}

void applyDiscount(const Order& order, double& total) {
    if (order.customerType == CustomerType::Premium) {
        total *= 0.9;  // 10% 折扣
    } else if (order.customerType == CustomerType::VIP) {
        total *= 0.8;  // 20% 折扣
    }
}

void checkInventory(const Order& order) {
    for (const auto& item : order.items) {
        auto inventory = getInventory(item.productId);
        if (inventory < item.quantity) {
            throw std::runtime_error("Insufficient inventory");
        }
    }
}

void updateInventoryForOrder(const Order& order) {
    for (const auto& item : order.items) {
        updateInventory(item.productId, -item.quantity);
    }
}

void finalizeOrder(Order& order, double total) {
    order.total = total;
    order.status = OrderStatus::Processed;
    saveOrder(order);
}

void sendOrderConfirmation(const Order& order) {
    sendConfirmationEmail(order.customerEmail, order.id);
}
```

### 过深嵌套

#### 过深嵌套的问题
- **可读性差**：深层嵌套使代码难以理解和跟踪
- **认知负担重**：需要记住多个嵌套层级
- **维护困难**：修改深层嵌套代码容易出错
- **测试复杂**：难以测试深层嵌套的代码路径

#### 识别过深嵌套
- **嵌套层级过多**：通常超过3-4层的嵌套
- **复杂条件**：复杂的条件判断导致嵌套
- **多重循环**：多层循环嵌套
- **异常处理**：异常处理导致的嵌套

#### 解决过深嵌套的方法
- **早期返回**：使用早期返回减少嵌套
- **卫语句**：使用卫语句处理边界条件
- **提取函数**：将嵌套代码提取为独立函数
- **使用状态机**：对于复杂状态转换使用状态机
- **策略模式**：使用策略模式处理复杂条件逻辑

#### 过深嵌套示例

```cpp
// 过深嵌套示例
void processUser(User& user) {
    if (user.isActive()) {
        if (user.hasPermission(Permission::Read)) {
            if (user.hasPermission(Permission::Write)) {
                if (user.isPremium()) {
                    if (user.getSubscriptionDaysLeft() > 0) {
                        // 执行操作
                        performPremiumOperation(user);
                    } else {
                        // 订阅已过期
                        showSubscriptionExpiredMessage();
                    }
                } else {
                    // 普通用户操作
                    performStandardOperation(user);
                }
            } else {
                // 没有写权限
                showPermissionDeniedMessage();
            }
        } else {
            // 没有读权限
            showPermissionDeniedMessage();
        }
    } else {
        // 用户未激活
        showUserNotActiveMessage();
    }
}

// 解决方案：使用早期返回和卫语句
void processUser(User& user) {
    if (!user.isActive()) {
        showUserNotActiveMessage();
        return;
    }
    
    if (!user.hasPermission(Permission::Read)) {
        showPermissionDeniedMessage();
        return;
    }
    
    if (!user.hasPermission(Permission::Write)) {
        showPermissionDeniedMessage();
        return;
    }
    
    if (user.isPremium()) {
        if (user.getSubscriptionDaysLeft() <= 0) {
            showSubscriptionExpiredMessage();
            return;
        }
        
        performPremiumOperation(user);
    } else {
        performStandardOperation(user);
    }
}

// 或者使用策略模式
class UserOperationStrategy {
public:
    virtual ~UserOperationStrategy() = default;
    virtual void execute(User& user) = 0;
};

class PremiumUserStrategy : public UserOperationStrategy {
public:
    void execute(User& user) override {
        if (user.getSubscriptionDaysLeft() <= 0) {
            showSubscriptionExpiredMessage();
            return;
        }
        
        performPremiumOperation(user);
    }
};

class StandardUserStrategy : public UserOperationStrategy {
public:
    void execute(User& user) override {
        performStandardOperation(user);
    }
};

void processUser(User& user) {
    if (!user.isActive()) {
        showUserNotActiveMessage();
        return;
    }
    
    if (!user.hasPermission(Permission::Read) || 
        !user.hasPermission(Permission::Write)) {
        showPermissionDeniedMessage();
        return;
    }
    
    std::unique_ptr<UserOperationStrategy> strategy;
    if (user.isPremium()) {
        strategy = std::make_unique<PremiumUserStrategy>();
    } else {
        strategy = std::make_unique<StandardUserStrategy>();
    }
    
    strategy->execute(user);
}
```

### 其他常见反模式

#### 上帝类 (God Class)
- **问题**：一个类承担过多职责，知道太多，做得太多
- **识别**：类过大，方法过多，依赖过多
- **解决**：分解为多个小类，每个类承担单一职责

#### 特性嫉妒 (Feature Envy)
- **问题**：一个方法过度使用另一个类的数据和方法
- **识别**：方法大量调用另一个对象的方法
- **解决**：将方法移到它所嫉妒的类中

#### 数据泥团 (Data Clumps)
- **问题**：相同的数据项总是一起出现
- **识别**：多个函数使用相同的参数组合
- **解决**：将数据项组合为一个类或结构体

#### 拒绝继承 (Refused Bequest)
- **问题**：子类不使用父类提供的大部分功能
- **识别**：子类重写大部分父类方法或抛出异常
- **解决**：重新设计继承层次或使用组合

#### 投机性通用化 (Speculative Generality)
- **问题**：为当前不需要的灵活性设计代码
- **识别**：抽象类、接口或参数没有被实际使用
- **解决**：移除不必要的抽象，简化设计

#### 临时字段 (Temporary Field)
- **问题**：类中只有在特定情况下才使用的字段
- **识别**：字段只在某些方法中使用，其他时候为空
- **解决**：将字段和相关方法提取到单独的类中

#### 消息链 (Message Chains)
- **问题**：客户端调用一个对象，然后调用另一个对象，依此类推
- **识别**：类似`a.getB().getC().doSomething()`的调用链
- **解决**：使用委托模式隐藏链式调用

#### 中间人 (Middle Man)
- **问题**：一个类的方法大部分只是委托给其他类
- **识别**：类的方法大多是简单的委托调用
- **解决**：移除中间人，直接调用目标对象

#### 内幕交易 (Inappropriate Intimacy)
- **问题**：类之间过度耦合，了解彼此的内部实现
- **识别**：类之间频繁访问对方的私有成员
- **解决**：减少类之间的耦合，使用更清晰的接口

#### 过大的类 (Large Class)
- **问题**：类过大，包含过多的字段和方法
- **识别**：类代码行数过多，职责不清
- **解决**：将类分解为多个小类，每个类承担单一职责

#### 过长的参数列表 (Long Parameter List)
- **问题**：方法有过多参数，难以使用和理解
- **识别**：方法参数数量过多（通常超过4-5个）
- **解决**：使用参数对象或类封装相关参数

#### 原始类型偏执 (Primitive Obsession)
- **问题**：过度使用基本类型而不是小对象
- **识别**：使用基本类型表示概念，如电话号码、货币等
- **解决**：创建值对象表示概念，封装相关行为

#### 切换语句 (Switch Statements)
- **问题**：在多个地方使用相同的switch语句
- **识别**：相同的条件判断分散在代码各处
- **解决**：使用多态替代switch语句

#### 懒惰类 (Lazy Class)
- **问题**：类做得太少，没有足够的价值
- **识别**：类的方法很少，功能简单
- **解决**：合并到其他类或删除

#### 虚设变量 (Speculative Variable)
- **问题**：为将来可能的使用创建变量
- **识别**：变量被定义但很少或从未使用
- **解决**：删除未使用的变量

#### 循环依赖 (Circular Dependency)
- **问题**：两个或多个模块相互依赖
- **识别**：A依赖B，B依赖A，或更复杂的依赖链
- **解决**：重新设计模块结构，引入依赖倒置

#### 随机命名 (Random Naming)
- **问题**：命名不一致或不清晰
- **识别**：变量、函数、类名不表达其用途
- **解决**：使用清晰、一致的命名约定

---

## 9. 重构指南

### 识别重构时机

#### 代码坏味道 (Code Smells)
- **重复代码**：相同或相似的代码在多处出现
- **过长函数**：函数承担过多职责，难以理解
- **过大类**：类包含过多字段和方法，职责不清
- **过长参数列表**：函数参数过多，难以使用
- **特性嫉妒**：方法过度使用另一个类的数据和方法
- **数据泥团**：相同的数据项总是一起出现
- **拒绝继承**：子类不使用父类提供的大部分功能
- **投机性通用化**：为当前不需要的灵活性设计代码
- **临时字段**：类中只有在特定情况下才使用的字段
- **消息链**：客户端调用一个对象，然后调用另一个对象，依此类推
- **中间人**：一个类的方法大部分只是委托给其他类
- **内幕交易**：类之间过度耦合，了解彼此的内部实现

#### 设计问题
- **违反SOLID原则**：单一职责、开闭原则、里氏替换、接口隔离、依赖倒置
- **高耦合低内聚**：模块之间依赖过多，模块内部功能不相关
- **过度设计**：不必要的复杂性和抽象
- **设计不一致**：相似问题使用不同的解决方案
- **扩展性差**：添加新功能需要修改大量现有代码

#### 性能问题
- **算法效率低**：使用效率低下的算法或数据结构
- **不必要的计算**：重复计算或缓存未命中
- **资源浪费**：内存、CPU或其他资源的浪费
- **并发问题**：线程安全、死锁、竞态条件等

#### 可维护性问题
- **难以理解**：代码逻辑复杂，缺乏清晰的文档
- **难以测试**：代码结构不利于单元测试
- **难以修改**：修改一处需要修改多处
- **容易出错**：代码结构容易引入错误

### 重构技术

#### 基础重构
- **提取方法 (Extract Method)**：将代码片段提取为独立方法
  ```cpp
  // 重构前
  void printOrderDetails(const Order& order) {
      std::cout << "Order ID: " << order.id << std::endl;
      std::cout << "Customer: " << order.customerName << std::endl;
      std::cout << "Total: $" << order.total << std::endl;
      std::cout << "Status: " << order.status << std::endl;
  }
  
  // 重构后
  void printOrderDetails(const Order& order) {
      printOrderHeader(order);
      printOrderTotal(order);
      printOrderStatus(order);
  }
  
  void printOrderHeader(const Order& order) {
      std::cout << "Order ID: " << order.id << std::endl;
      std::cout << "Customer: " << order.customerName << std::endl;
  }
  
  void printOrderTotal(const Order& order) {
      std::cout << "Total: $" << order.total << std::endl;
  }
  
  void printOrderStatus(const Order& order) {
      std::cout << "Status: " << order.status << std::endl;
  }
  ```

- **提取类 (Extract Class)**：将相关数据和功能组织为新类
  ```cpp
  // 重构前
  class Person {
  private:
      std::string name;
      std::string officeAreaCode;
      std::string officeNumber;
      
  public:
      std::string getTelephoneNumber() {
          return officeAreaCode + " " + officeNumber;
      }
      
      // 其他方法...
  };
  
  // 重构后
  class Person {
  private:
      std::string name;
      TelephoneNumber telephoneNumber;
      
  public:
      std::string getTelephoneNumber() {
          return telephoneNumber.getTelephoneNumber();
      }
      
      // 其他方法...
  };
  
  class TelephoneNumber {
  private:
      std::string areaCode;
      std::string number;
      
  public:
      std::string getTelephoneNumber() {
          return areaCode + " " + number;
      }
      
      // 其他方法...
  };
  ```

- **内联方法 (Inline Method)**：将简单方法内联到调用处
  ```cpp
  // 重构前
  int getRating() {
      return (moreThanFiveLateDeliveries()) ? 2 : 1;
  }
  
  bool moreThanFiveLateDeliveries() {
      return numberOfLateDeliveries > 5;
  }
  
  // 重构后
  int getRating() {
      return (numberOfLateDeliveries > 5) ? 2 : 1;
  }
  ```

- **内联类 (Inline Class)**：将类的功能移到使用它的类中
  ```cpp
  // 重构前
  class Person {
  private:
      std::string name;
      TelephoneNumber telephoneNumber;
      
  public:
      std::string getTelephoneNumber() {
          return telephoneNumber.getTelephoneNumber();
      }
      
      // 其他方法...
  };
  
  // 重构后
  class Person {
  private:
      std::string name;
      std::string officeAreaCode;
      std::string officeNumber;
      
  public:
      std::string getTelephoneNumber() {
          return officeAreaCode + " " + officeNumber;
      }
      
      // 其他方法...
  };
  ```

#### 组织重构
- **移动方法 (Move Method)**：将方法移到更合适的类中
- **移动字段 (Move Field)**：将字段移到更合适的类中
- **提取类 (Extract Class)**：将部分类提取为新类
- **内联类 (Inline Class)**：将类内联到另一个类中
- **提取接口 (Extract Interface)**：从类中提取接口
- **提取超类 (Extract Superclass)**：从多个类中提取共同超类
- **提取子类 (Extract Subclass)**：将部分行为提取为子类

#### 简化重构
- **分解条件表达式 (Decompose Conditional)**：将复杂的条件表达式分解为多个方法
- **合并条件表达式 (Consolidate Conditional)**：将条件相同的表达式合并
- **合并重复的条件片段 (Consolidate Duplicate Conditional Fragments)**：将条件相同的代码片段合并
- **移除控制标记 (Remove Control Flag)**：使用break或return代替控制标记
- **用卫语句替代嵌套条件表达式 (Replace Nested Conditional with Guard Clauses)**：使用卫语句减少嵌套
- **用多态替代条件表达式 (Replace Conditional with Polymorphism)**：使用多态替代switch或if-else

#### 泛化重构
- **提炼函数 (Pull Up Method)**：将相同的方法移到超类
- **提炼字段 (Pull Up Field)**：将相同的字段移到超类
- **提炼函数体 (Pull Up Constructor Body)**：将构造函数中的相同代码移到超类
- **下移方法 (Push Down Method)**：将方法从超类移到子类
- **下移字段 (Push Down Field)**：将字段从超类移到子类

#### 数据重构
- **自封装字段 (Self Encapsulate Field)**：为字段创建访问器
- **用对象取代数据值 (Replace Data Value with Object)**：将数据值替换为对象
- **将值对象改为引用对象 (Change Value to Reference)**：将值对象改为引用对象
- **将引用对象改为值对象 (Change Reference to Value)**：将引用对象改为值对象
- **用对象取代数组 (Replace Array with Object)**：用对象替换数组
- **复制被监视数据 (Duplicate Observed Data)**：复制被监视的数据
- **将单向关联改为双向关联 (Change Unidirectional Association to Bidirectional)**：将单向关联改为双向关联
- **将双向关联改为单向关联 (Change Bidirectional Association to Unidirectional)**：将双向关联改为单向关联
- **用字面常量取代魔法数 (Replace Magic Number with Symbolic Constant)**：用常量替换魔法数
- **封装字段 (Encapsulate Field)**：将字段设为私有，提供访问器
- **封装集合 (Encapsulate Collection)**：封装集合，提供访问方法
- **用类取代类型码 (Replace Type Code with Class)**：用类替换类型码
- **用子类取代类型码 (Replace Type Code with Subclasses)**：用子类替换类型码
- **用状态/策略取代类型码 (Replace Type Code with State/Strategy)**：用状态/策略模式替换类型码

### 重构步骤

#### 重构前准备
1. **确保测试覆盖**：
   - 编写全面的单元测试
   - 确保测试覆盖所有关键路径
   - 运行测试确保所有测试通过

2. **建立基准**：
   - 记录当前性能指标
   - 记录当前代码质量指标
   - 确保版本控制系统是最新的

3. **制定计划**：
   - 确定重构范围和目标
   - 将大重构分解为小步骤
   - 估计时间和风险

#### 重构过程
1. **小步前进**：
   - 每次只做一个小的改动
   - 确保每次改动后代码仍然工作
   - 频繁运行测试验证改动

2. **保持功能不变**：
   - 重构不改变外部行为
   - 只改变内部结构
   - 保持接口稳定

3. **频繁提交**：
   - 每完成一个小步骤就提交代码
   - 编写清晰的提交信息
   - 保留重构历史

4. **持续测试**：
   - 每次改动后运行测试
   - 确保所有测试通过
   - 关注性能变化

#### 重构后验证
1. **功能验证**：
   - 运行所有测试
   - 执行手动测试
   - 验证边界条件

2. **性能验证**：
   - 比较性能指标
   - 分析性能变化
   - 确保没有性能退化

3. **代码质量验证**：
   - 运行静态分析工具
   - 检查代码覆盖率
   - 评估代码复杂度

4. **文档更新**：
   - 更新设计文档
   - 更新API文档
   - 更新开发者指南

### 重构工具

#### IDE集成工具
- **Visual Studio**：
  - 重构菜单：重命名、提取方法、提取接口等
  - 代码分析：代码度量、依赖关系图
  - 代码生成：自动实现接口、生成构造函数等

- **CLion**：
  - 重构操作：重命名、提取方法、内联变量等
  - 代码检查：静态分析、代码清理
  - 代码生成：生成getter/setter、构造函数等

- **Eclipse CDT**：
  - 重构支持：重命名、提取方法、移动类等
  - 代码分析：代码度量、依赖分析
  - 代码导航：快速跳转、查找引用

#### 静态分析工具
- **Clang-Tidy**：
  - 检查常见编程错误
  - 提供现代化建议
  - 支持自定义检查

- **Cppcheck**：
  - 检测内存泄漏
  - 检查未初始化变量
  - 提供性能优化建议

- **SonarQube**：
  - 代码质量分析
  - 技术债务度量
  - 持续集成集成

#### 测试工具
- **Google Test**：
  - 单元测试框架
  - 模拟对象支持
  - 参数化测试

- **Catch2**：
  - 轻量级测试框架
  - 清晰的测试输出
  - BDD风格测试

- **Google Benchmark**：
  - 微基准测试框架
  - 性能比较
  - 统计分析

#### 性能分析工具
- **Valgrind**：
  - 内存泄漏检测
  - 性能分析
  - 线程错误检测

- **Intel VTune**：
  - CPU性能分析
  - 内存访问分析
  - 并发分析

- **Perf**：
  - Linux性能分析工具
  - 硬件计数器支持
  - 火焰图生成

### 重构最佳实践

#### 团队协作
- **代码审查**：
  - 所有重构代码都需要审查
  - 使用检查清单确保质量
  - 关注重构的必要性和效果

- **知识共享**：
  - 分享重构经验和技巧
  - 举办重构工作坊
  - 维护重构指南

- **渐进式重构**：
  - 避免大规模重构
  - 逐步改进代码质量
  - 与功能开发并行进行

#### 风险管理
- **评估风险**：
  - 识别重构风险
  - 制定风险缓解策略
  - 准备回滚计划

- **监控变化**：
  - 持续监控系统行为
  - 及时发现和解决问题
  - 记录和分析异常

- **备份策略**：
  - 定期备份代码
  - 使用分支隔离重构
  - 保留重构历史

#### 度量与评估
- **代码质量度量**：
  - 圈复杂度
  - 代码重复率
  - 测试覆盖率

- **重构效果评估**：
  - 可维护性改进
  - 开发效率提升
  - 缺陷率降低

- **持续改进**：
  - 定期评估重构效果
  - 调整重构策略
  - 优化重构流程

---

## 10. 代码审查清单

### 功能性检查

#### 需求实现
- [ ] 代码是否完全实现了需求规格？
- [ ] 是否有遗漏的功能点？
- [ ] 是否实现了超出需求的额外功能？
- [ ] 边界条件是否都已处理？
- [ ] 异常情况是否都已考虑？

#### 正确性验证
- [ ] 算法逻辑是否正确？
- [ ] 数据类型是否合适？
- [ ] 数值计算是否精确？
- [ ] 业务规则是否正确实现？
- [ ] 状态转换是否符合预期？

#### 错误处理
- [ ] 是否有适当的错误检测？
- [ ] 错误信息是否清晰有用？
- [ ] 错误恢复机制是否合理？
- [ ] 异常安全性是否保证？
- [ ] 资源泄漏是否避免？

#### 测试覆盖
- [ ] 是否有对应的单元测试？
- [ ] 测试用例是否覆盖主要路径？
- [ ] 边界条件是否测试？
- [ ] 异常情况是否测试？
- [ ] 集成测试是否考虑？

### 可读性检查

#### 命名规范
- [ ] 变量名是否清晰表达其用途？
- [ ] 函数名是否准确描述其功能？
- [ ] 类名是否反映其职责？
- [ ] 常量名是否有意义？
- [ ] 命名风格是否一致？

#### 代码结构
- [ ] 函数长度是否合理（通常<50行）？
- [ ] 类的大小是否合适（通常<500行）？
- [ ] 嵌套深度是否可控（通常<4层）？
- [ ] 代码组织是否逻辑清晰？
- [ ] 模块划分是否合理？

#### 注释质量
- [ ] 复杂逻辑是否有解释？
- [ ] 函数和类是否有文档注释？
- [ ] 注释是否准确且不过时？
- [ ] 是否避免注释显而易见的代码？
- [ ] TODO/FIXME注释是否适当？

#### 表达清晰度
- [ ] 表达式是否简洁明了？
- [ ] 控制流是否易于跟踪？
- [ ] 是否避免过于巧妙的代码？
- [ ] 变量使用是否直观？
- [ ] 代码是否自文档化？

### 性能检查

#### 算法效率
- [ ] 时间复杂度是否合理？
- [ ] 空间复杂度是否可接受？
- [ ] 是否选择了合适的数据结构？
- [ ] 是否有不必要的计算？
- [ ] 是否有重复计算？

#### 资源使用
- [ ] 内存使用是否高效？
- [ ] 是否有不必要的对象复制？
- [ ] 资源分配和释放是否及时？
- [ ] 是否有内存泄漏风险？
- [ ] 缓存使用是否合理？

#### 并发性能
- [ ] 锁的粒度是否合适？
- [ ] 是否有死锁风险？
- [ ] 并发访问是否高效？
- [ ] 是否考虑了缓存一致性？
- [ ] 是否有竞态条件？

#### I/O性能
- [ ] 文件操作是否高效？
- [ ] 网络通信是否优化？
- [ ] 是否有批量操作机会？
- [ ] 缓冲区大小是否合适？
- [ ] 是否有异步I/O机会？

### 安全性检查

#### 输入验证
- [ ] 所有外部输入是否验证？
- [ ] 边界检查是否充分？
- [ ] 是否防范注入攻击？
- [ ] 输入格式是否严格？
- [ ] 恶意输入是否处理？

#### 缓冲区安全
- [ ] 是否有缓冲区溢出风险？
- [ ] 字符串操作是否安全？
- [ ] 数组访问是否越界检查？
- [ ] 是否使用安全的字符串函数？
- [ ] 动态内存分配是否安全？

#### 权限控制
- [ ] 权限检查是否充分？
- [ ] 特权操作是否限制？
- [ ] 敏感数据是否保护？
- [ ] 访问控制是否最小化？
- [ ] 审计日志是否记录？

#### 加密与哈希
- [ ] 敏感数据是否加密存储？
- [ ] 密码处理是否安全？
- [ ] 加密算法是否合适？
- [ ] 密钥管理是否安全？
- [ ] 随机数生成是否安全？

### 可维护性检查

#### 设计原则
- [ ] 是否遵循单一职责原则？
- [ ] 是否遵循开闭原则？
- [ ] 是否遵循里氏替换原则？
- [ ] 是否遵循接口隔离原则？
- [ ] 是否遵循依赖倒置原则？

#### 代码组织
- [ ] 模块间耦合是否低？
- [ ] 模块内聚是否高？
- [ ] 依赖关系是否清晰？
- [ ] 循环依赖是否避免？
- [ ] 接口设计是否简洁？

#### 扩展性
- [ ] 设计是否易于扩展？
- [ ] 硬编码是否避免？
- [ ] 配置是否外部化？
- [ ] 插件机制是否考虑？
- [ ] 版本兼容性是否考虑？

#### 测试友好性
- [ ] 代码是否易于测试？
- [ ] 依赖是否可注入？
- [ ] 测试替身是否可用？
- [ ] 边界条件是否可测试？
- [ ] 异常情况是否可测试？

### C++特定检查

#### 内存管理
- [ ] 是否遵循RAII原则？
- [ ] 智能指针是否合适使用？
- [ ] 原始指针是否必要？
- [ ] 内存所有权是否明确？
- [ ] 资源释放是否保证？

#### 异常安全
- [ ] 基本保证是否提供？
- [ ] 强保证是否需要？
- [ ] 无抛出保证是否标记？
- [ ] 资源泄漏是否避免？
- [ ] 异常传播是否控制？

#### 模板使用
- [ ] 模板设计是否简洁？
- [ ] 模板特化是否必要？
- [ ] 编译错误信息是否清晰？
- [ ] 模板实例化是否可控？
- [ ] 概念约束是否使用？

#### 现代C++特性
- [ ] auto关键字是否合适使用？
- [ ] 范围for循环是否使用？
- [ ] lambda表达式是否简化代码？
- [ ] 移动语义是否利用？
- [ ] constexpr是否适当使用？

### 文档检查

#### API文档
- [ ] 公共接口是否有文档？
- [ ] 参数和返回值是否描述？
- [ ] 使用示例是否提供？
- [ ] 异常情况是否说明？
- [ ] 线程安全性是否标注？

#### 设计文档
- [ ] 架构设计是否记录？
- [ ] 关键决策是否解释？
- [ ] 设计权衡是否说明？
- [ ] 未来扩展是否考虑？
- [ ] 限制和假设是否列出？

#### 代码注释
- [ ] 复杂算法是否有解释？
- [ ] 非直观代码是否有注释？
- [ ] 临时解决方案是否标记？
- [ ] 性能关键部分是否说明？
- [ ] 外部依赖是否记录？

### 工具与自动化检查

#### 静态分析
- [ ] 代码是否通过静态分析？
- [ ] 警告是否都已处理？
- [ ] 代码度量是否在可接受范围？
- [ ] 潜在bug是否修复？
- [ ] 代码风格是否一致？

#### 编译检查
- [ ] 是否在最高警告级别编译？
- [ ] 编译警告是否视为错误？
- [ ] 多平台编译是否测试？
- [ ] 依赖版本是否合适？
- [ ] 编译时间是否合理？

#### 测试自动化
- [ ] 单元测试是否自动运行？
- [ ] 代码覆盖率是否达标？
- [ ] 回归测试是否通过？
- [ ] 性能测试是否自动化？
- [ ] 内存泄漏是否检测？

### 代码审查流程

#### 审查准备
- [ ] 代码是否已自检？
- [ ] 是否提供足够的上下文？
- [ ] 变更描述是否清晰？
- [ ] 审查者是否合适？
- [ ] 审查时间是否充足？

#### 审查过程
- [ ] 是否有建设性的反馈？
- [ ] 问题是否具体明确？
- [ ] 讨论是否保持尊重？
- [ ] 重点关注是否明确？
- [ ] 审查记录是否完整？

#### 审查后续
- [ ] 问题是否都已解决？
- [ ] 解决方案是否合适？
- [ ] 代码是否重新审查？
- [ ] 经验是否分享？
- [ ] 流程是否改进？

---

## 11. 其他重要规范

### 性能优化

#### 性能分析原则
- **避免过早优化**：先确保代码正确，再考虑性能
- **数据驱动优化**：使用性能分析工具识别真正的瓶颈
- **关注热点**：优化执行频率高的代码，而不是整个程序
- **测量验证**：每次优化后进行性能测量验证效果

#### 算法与数据结构
- **复杂度意识**：选择时间/空间复杂度合适的算法
- **数据结构匹配**：根据操作模式选择合适的数据结构
- **缓存友好**：考虑CPU缓存局部性，优化数据访问模式
- **预计算**：对重复计算的结果进行缓存

#### 编译器优化
- **理解编译器**：了解编译器能自动进行的优化
- **帮助编译器**：编写易于编译器优化的代码
- **优化标志**：合理使用编译器优化选项
- **内联函数**：适当使用内联减少函数调用开销

#### 内存访问优化
- **局部性原理**：提高空间和时间局部性
- **数据布局**：优化结构体成员排列
- **预取策略**：合理使用预取指令
- **内存对齐**：确保数据正确对齐

#### 代码示例

**坏实践：过早优化**
```cpp
// 过早优化，代码复杂且可读性差
void processItems(const std::vector<Item>& items) {
    const size_t n = items.size();
    Item* ptr = const_cast<Item*>(items.data());
    for (register size_t i = 0; i < n; ++i) {
        // 复杂的位操作和指针运算
        (ptr++)->process();
    }
}
```

**好实践：先正确后优化**
```cpp
// 清晰简洁的实现
void processItems(const std::vector<Item>& items) {
    for (const auto& item : items) {
        item.process();
    }
}

// 性能分析后再针对性优化
void processItemsOptimized(const std::vector<Item>& items) {
    // 如果性能分析显示这是瓶颈，再进行优化
    std::for_each(std::execution::par_unseq, items.begin(), items.end(), 
                 [](const auto& item) { item.process(); });
}
```

### 内存管理

#### RAII原则
- **资源获取即初始化**：在构造函数中获取资源，析构函数中释放
- **智能指针**：优先使用`std::unique_ptr`、`std::shared_ptr`和`std::weak_ptr`
- **容器管理**：使用标准容器管理动态数组
- **自定义资源类**：为非标准资源实现RAII包装器

#### 内存所有权
- **明确所有权**：清晰表达内存的所有权关系
- **避免共享**：减少不必要的共享所有权
- **移动语义**：使用移动语义减少不必要的拷贝
- **生命周期**：确保对象生命周期不超过其引用的资源

#### 内存泄漏预防
- **工具检测**：使用Valgrind、AddressSanitizer等工具检测内存泄漏
- **代码审查**：重点关注动态内存分配和释放
- **智能指针**：使用智能指针自动管理内存
- **RAII**：确保所有资源都有明确的释放路径

#### 代码示例

**坏实践：原始指针和手动管理**
```cpp
class ResourceManager {
public:
    ResourceManager() {
        buffer = new char[1024];  // 可能忘记delete
        file = fopen("data.txt", "r");  // 可能忘记fclose
    }
    
    ~ResourceManager() {
        delete[] buffer;  // 如果构造函数中途失败，可能未初始化
        fclose(file);
    }
    
private:
    char* buffer;
    FILE* file;
};
```

**好实践：RAII和智能指针**
```cpp
class ResourceManager {
public:
    ResourceManager() 
        : buffer(1024),  // std::vector自动管理内存
          file(std::fopen("data.txt", "r"), std::fclose) {  // 自定义删除器
        if (!file) {
            throw std::runtime_error("Failed to open file");
        }
    }
    
    // 不需要显式析构函数，智能指针自动处理
    
private:
    std::vector<char> buffer;
    std::unique_ptr<FILE, decltype(&std::fclose)> file;
};
```

### 并发编程

#### 线程安全原则
- **最小共享**：尽量减少共享数据的范围
- **明确同步**：明确定义和实现同步机制
- **避免死锁**：设计时考虑死锁预防和检测
- **原子操作**：适当使用原子操作替代锁

#### 同步原语选择
- **互斥锁**：使用`std::mutex`保护临界区
- **读写锁**：使用`std::shared_mutex`实现读写分离
- **条件变量**：使用`std::condition_variable`实现线程间通信
- **原子类型**：使用`std::atomic`实现无锁编程

#### 并发设计模式
- **生产者-消费者**：使用队列解耦生产者和消费者
- **线程池**：复用线程减少创建销毁开销
- **Future/Promise**：使用`std::future`和`std::promise`传递异步结果
- **Actor模型**：使用消息传递避免共享数据

#### 代码示例

**坏实践：数据竞争**
```cpp
class Counter {
public:
    void increment() {
        ++count;  // 数据竞争，多个线程可能同时修改
    }
    
    int get() const {
        return count;  // 可能读取到部分更新的值
    }
    
private:
    int count = 0;
};
```

**好实践：线程安全实现**
```cpp
class Counter {
public:
    void increment() {
        std::lock_guard<std::mutex> lock(mutex);
        ++count;
    }
    
    int get() const {
        std::lock_guard<std::mutex> lock(mutex);
        return count;
    }
    
    // 或者使用原子操作
    void incrementAtomic() {
        countAtomic.fetch_add(1, std::memory_order_relaxed);
    }
    
    int getAtomic() const {
        return countAtomic.load(std::memory_order_relaxed);
    }
    
private:
    int count = 0;
    mutable std::mutex mutex;
    
    std::atomic<int> countAtomic{0};
};
```

### 模板使用

#### 模板设计原则
- **简洁明了**：保持模板代码简单易懂
- **概念约束**：使用C++20概念约束模板参数
- **错误信息**：提供清晰的模板错误信息
- **文档完整**：详细记录模板的使用方法和要求

#### 模板特化与偏特化
- **合理使用**：仅在必要时使用特化
- **保持一致**：确保特化版本与通用版本行为一致
- **文档说明**：明确记录特化的原因和行为
- **测试覆盖**：确保所有特化版本都有测试

#### 模板元编程
- **适度使用**：避免过度复杂的模板元编程
- **可读性优先**：保持代码可读性
- **工具辅助**：使用现代C++特性简化元编程
- **性能考虑**：权衡编译时间和运行时性能

#### 代码示例

**坏实践：无约束的模板**
```cpp
template<typename T>
void process(T& container) {
    for (auto it = container.begin(); it != container.end(); ++it) {
        // 如果T没有begin()/end()方法，会产生难以理解的错误信息
        *it = *it * 2;
    }
}
```

**好实践：使用概念约束**
```cpp
#include <concepts>
#include <ranges>

// 使用C++20概念约束模板参数
template<std::ranges::range T>
requires requires(typename T::value_type v) { v * 2; }
void process(T& container) {
    for (auto& item : container) {
        item = item * 2;
    }
}

// 或者定义更具体的概念
template<typename T>
concept Multipliable = requires(T a, T b) {
    { a * b } -> std::convertible_to<T>;
};

template<std::ranges::range T>
requires Multipliable<typename T::value_type>
void process(T& container) {
    for (auto& item : container) {
        item = item * 2;
    }
}
```

### 现代C++特性

#### C++11特性
- **auto关键字**：简化类型声明，提高可读性
- **范围for循环**：简化容器遍历
- **lambda表达式**：简化函数对象定义
- **智能指针**：`std::unique_ptr`、`std::shared_ptr`和`std::weak_ptr`
- **右值引用**：支持移动语义，提高性能

#### C++14特性
- **泛型lambda**：支持auto参数的lambda表达式
- **返回类型推导**：使用auto推导函数返回类型
- **constexpr扩展**：放宽constexpr函数的限制
- **变量模板**：简化模板变量定义

#### C++17特性
- **结构化绑定**：简化多返回值处理
- **if constexpr**：编译时条件分支
- **std::optional**：表示可能不存在的值
- **std::variant**：类型安全的联合体
- **std::any**：类型安全的任意类型容器

#### C++20特性
- **概念**：约束模板参数，提供更好的错误信息
- **范围库**：提供函数式风格的序列操作
- **协程**：简化异步编程
- **模块**：替代头文件包含，改善编译时间
- **三路比较运算符**：简化比较操作符定义

#### 代码示例

**传统C++风格**
```cpp
std::vector<int> filterEvenNumbers(const std::vector<int>& numbers) {
    std::vector<int> result;
    for (std::vector<int>::const_iterator it = numbers.begin(); 
         it != numbers.end(); ++it) {
        if (*it % 2 == 0) {
            result.push_back(*it);
        }
    }
    return result;
}

std::map<int, std::string> createMap() {
    std::map<int, std::string> m;
    m.insert(std::make_pair(1, "one"));
    m.insert(std::make_pair(2, "two"));
    m.insert(std::make_pair(3, "three"));
    return m;
}
```

**现代C++风格**
```cpp
// 使用C++11特性
std::vector<int> filterEvenNumbers(const std::vector<int>& numbers) {
    std::vector<int> result;
    for (const auto& num : numbers) {
        if (num % 2 == 0) {
            result.push_back(num);
        }
    }
    return result;
}

// 使用C++14特性
auto filterEvenNumbers(const std::vector<int>& numbers) {
    std::vector<int> result;
    std::copy_if(numbers.begin(), numbers.end(), std::back_inserter(result),
                 [](const auto& num) { return num % 2 == 0; });
    return result;
}

// 使用C++17特性
auto filterEvenNumbers(const std::vector<int>& numbers) {
    std::vector<int> result;
    std::copy_if(numbers.begin(), numbers.end(), std::back_inserter(result),
                 [](const auto& num) { return num % 2 == 0; });
    return result;
}

// 使用C++20特性
auto filterEvenNumbers(const std::vector<int>& numbers) {
    return numbers | std::views::filter([](const auto& num) { return num % 2 == 0; });
}

auto createMap() {
    return std::map<int, std::string>{{1, "one"}, {2, "two"}, {3, "three"}};
}
```

### 测试规范

#### 测试原则
- **测试先行**：先写测试再实现功能
- **全面覆盖**：确保测试覆盖所有重要路径
- **独立性**：测试之间不应相互依赖
- **可重复**：测试结果应一致且可重复

#### 测试类型
- **单元测试**：测试单个函数或类的功能
- **集成测试**：测试多个组件协同工作
- **系统测试**：测试整个系统的功能
- **性能测试**：验证性能指标是否达标

#### 测试框架
- **Google Test**：广泛使用的C++测试框架
- **Catch2**：轻量级、易用的测试框架
- **Boost.Test**：Boost库提供的测试框架
- **自定义框架**：根据项目需求定制测试框架

#### 代码示例

**好实践：使用Google Test**
```cpp
#include <gtest/gtest.h>
#include "calculator.h"

class CalculatorTest : public ::testing::Test {
protected:
    void SetUp() override {
        calc = std::make_unique<Calculator>();
    }
    
    std::unique_ptr<Calculator> calc;
};

TEST_F(CalculatorTest, AddPositiveNumbers) {
    EXPECT_EQ(calc->add(2, 3), 5);
    EXPECT_EQ(calc->add(0, 0), 0);
    EXPECT_EQ(calc->add(100, 200), 300);
}

TEST_F(CalculatorTest, AddNegativeNumbers) {
    EXPECT_EQ(calc->add(-2, -3), -5);
    EXPECT_EQ(calc->add(-10, 5), -5);
    EXPECT_EQ(calc->add(10, -5), 5);
}

TEST_F(CalculatorTest, DivideByZeroThrows) {
    EXPECT_THROW(calc->divide(10, 0), std::invalid_argument);
}
```

### 构建系统

#### 构建工具选择
- **CMake**：跨平台构建系统，广泛支持
- **Make**：传统Unix构建工具
- **Ninja**：快速构建系统，适合大型项目
- **Bazel**：Google开发的大规模构建系统

#### 构建最佳实践
- **增量构建**：只重新构建修改的部分
- **并行构建**：利用多核CPU加速构建
- **依赖管理**：明确管理项目依赖
- **持续集成**：自动化构建和测试

#### 代码示例

**CMakeLists.txt示例**
```cmake
cmake_minimum_required(VERSION 3.16)
project(MyProject VERSION 1.0.0 LANGUAGES CXX)

# 设置C++标准
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 设置编译选项
if(MSVC)
    add_compile_options(/W4)
else()
    add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# 查找依赖
find_package(Threads REQUIRED)
find_package(Boost REQUIRED COMPONENTS system filesystem)

# 添加库目标
add_library(MyLib
    src/library.cpp
    src/library.h
)

target_include_directories(MyLib
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_link_libraries(MyLib
    PUBLIC
        Boost::boost
        Threads::Threads
)

# 添加可执行目标
add_executable(MyApp
    src/main.cpp
)

target_link_libraries(MyApp
    PRIVATE
        MyLib
)

# 添加测试
enable_testing()
add_subdirectory(tests)
```

### 版本控制

#### Git最佳实践
- **频繁提交**：小步快跑，频繁提交代码
- **清晰信息**：提交信息清晰描述变更内容
- **分支策略**：合理使用分支管理开发流程
- **代码审查**：通过Pull Request进行代码审查

#### 提交信息规范
- **类型标识**：使用feat、fix、docs等标识提交类型
- **简洁描述**：第一行简洁描述变更内容
- **详细说明**：必要时添加详细说明
- **关联问题**：关联相关的问题或任务编号

#### 代码示例

**好实践：规范的提交信息**
```
feat(calculator): Add support for exponential operations

- Add power() method to Calculator class
- Implement using std::pow for floating point numbers
- Add integer overload for efficiency
- Add unit tests for new functionality

Closes #123
```

### 文档规范

#### 代码文档
- **API文档**：详细记录公共接口
- **实现文档**：解释复杂实现逻辑
- **示例代码**：提供使用示例
- **注意事项**：记录特殊情况和限制

#### 项目文档
- **README**：项目概述和快速开始指南
- **架构文档**：系统架构和设计决策
- **开发指南**：开发环境搭建和流程
- **部署文档**：部署和运维指南

#### 文档工具
- **Doxygen**：从代码注释生成API文档
- **Sphinx**：支持多种标记语言的文档生成工具
- **GitBook**：在线文档编写和发布平台
- **Markdown**：轻量级标记语言，易于编写和阅读

### 总结

本规范文档涵盖了C++编程的各个方面，从基本原则到具体实现细节。遵循这些规范可以帮助开发团队：

1. **提高代码质量**：编写更可靠、可维护的代码
2. **增强团队协作**：统一的编码风格和规范减少沟通成本
3. **降低维护成本**：清晰的代码结构便于长期维护
4. **提升开发效率**：最佳实践帮助避免常见陷阱
5. **保证项目成功**：全面的规范覆盖确保项目质量

记住，规范是指导而非束缚，在特定情况下需要灵活应用。最重要的是理解规范背后的原理，根据实际情况做出合理决策。
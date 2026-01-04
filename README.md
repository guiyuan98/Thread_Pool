# Thread_Pool

一个高性能、功能完善的 C++ 线程池实现，支持动态线程管理、任务队列、空闲线程回收和详细的统计信息。

## ✨ 特性

- 🚀 **动态线程管理**：支持最小/最大线程数配置，根据负载自动调整线程数量
- 📊 **详细统计信息**：实时监控线程池状态、任务执行情况
- ⏱️ **超时机制**：支持任务获取超时和线程空闲超时
- 🔄 **自动回收**：空闲线程自动回收，节省系统资源
- 🛡️ **线程安全**：使用互斥锁和条件变量保证线程安全
- 📦 **任务队列**：支持可配置容量的任务队列
- 🎯 **RAII 支持**：提供 RAII 封装类，自动管理任务生命周期
- ⚡ **高性能**：任务执行在锁外进行，减少锁竞争

## 📋 系统要求

- C++11 或更高版本
- 支持 `std::thread`、`std::mutex`、`std::condition_variable` 的编译器

## 🚀 快速开始

### 基本使用

```cpp
#include "Thread_Pool.h"
#include <iostream>

int main() {
    // 创建线程池（最小5个线程，最大20个线程）
    Thread_Pool pool(5, 20);
    
    // 提交异步任务
    auto task = pool.submit([]() {
        std::cout << "任务正在执行..." << std::endl;
        std::this_thread::sleep_for(std::chrono::seconds(1));
        std::cout << "任务完成！" << std::endl;
    });
    
    // 等待任务完成
    while (!task->is_completed()) {
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
    
    return 0;
}
```

### 同步执行任务

```cpp
Thread_Pool pool;

// 同步执行，等待任务完成
pool.execute([]() {
    std::cout << "同步执行任务" << std::endl;
});
```

### 批量提交任务

```cpp
Thread_Pool pool(10, 50);

// 提交多个任务
std::vector<std::shared_ptr<Thread_Task>> tasks;
for (int i = 0; i < 100; ++i) {
    auto task = pool.submit([i]() {
        std::cout << "任务 " << i << " 执行中..." << std::endl;
    });
    tasks.push_back(task);
}

// 等待所有任务完成
pool.wait_for_idle();
```

### 使用 RAII 封装

```cpp
Thread_Pool pool;

{
    // 使用 RAII 封装，自动管理任务
    Thread_Pool_Task_RAII task_raii(pool, []() {
        std::cout << "RAII 任务执行中..." << std::endl;
    });
    
    // 可以检查任务状态
    if (task_raii.is_valid()) {
        task_raii.wait(); // 等待任务完成
    }
} // task_raii 析构时自动清理
```

## 📖 API 文档

### Thread_Pool 类

#### 构造函数

```cpp
Thread_Pool(
    size_t min_threads = 5,                    // 最小线程数
    size_t max_threads = 20,                   // 最大线程数
    std::chrono::seconds task_timeout = 5,     // 任务获取超时时间（秒）
    std::chrono::seconds idle_timeout = 300,   // 线程空闲超时时间（秒）
    size_t queue_capacity = 0                  // 任务队列容量（0表示无限制）
)
```

#### 主要方法

##### `submit(task_func)` - 提交异步任务

提交一个任务到线程池，返回任务指针。

```cpp
std::shared_ptr<Thread_Task> submit(std::function<void()> task_func)
```

**参数：**
- `task_func`: 要执行的任务函数（`std::function<void()>`）

**返回值：**
- `std::shared_ptr<Thread_Task>`: 任务指针，可用于查询任务状态

**异常：**
- `std::runtime_error`: 线程池已关闭或任务队列已满
- `std::invalid_argument`: 任务函数为空

**示例：**
```cpp
auto task = pool.submit([]() {
    // 执行一些工作
});
```

##### `execute(task_func)` - 同步执行任务

提交任务并等待其完成。

```cpp
void execute(std::function<void()> task_func)
```

**参数：**
- `task_func`: 要执行的任务函数

**示例：**
```cpp
pool.execute([]() {
    // 执行一些工作
});
// 执行到这里时，任务已经完成
```

##### `wait_for_idle()` - 等待所有任务完成

阻塞直到所有任务完成且线程池空闲。

```cpp
void wait_for_idle()
```

**示例：**
```cpp
// 提交多个任务
for (int i = 0; i < 10; ++i) {
    pool.submit([i]() { /* ... */ });
}

// 等待所有任务完成
pool.wait_for_idle();
```

##### `get_stats()` - 获取统计信息

获取线程池的详细统计信息。

```cpp
std::string get_stats() const
```

**返回值：**
- 包含以下信息的字符串：
  - 总线程数
  - 空闲线程数
  - 忙碌线程数
  - 等待任务的线程数
  - 总任务数
  - 已完成任务数
  - 等待中任务数
  - 被拒绝任务数

**示例：**
```cpp
std::cout << pool.get_stats() << std::endl;
```

##### `get_config()` - 获取配置

获取线程池的配置信息。

```cpp
PoolConfig get_config() const
```

**返回值：**
- `PoolConfig` 结构体，包含所有配置参数

### Thread_Task 类

任务封装类，用于表示线程池中的任务。

#### 主要方法

- `execute()`: 执行任务（由线程池内部调用）
- `is_valid()`: 检查任务是否有效
- `is_running()`: 检查任务是否正在运行
- `is_completed()`: 检查任务是否已完成
- `get_last_submit_time()`: 获取任务提交时间
- `get_last_execute_time()`: 获取任务执行时间

### Thread_Pool_Task_RAII 类

RAII 封装类，自动管理任务生命周期。

#### 构造函数

```cpp
Thread_Pool_Task_RAII(Thread_Pool &pool, std::function<void()> task_func)
```

#### 主要方法

- `get_task()`: 获取任务指针
- `is_valid()`: 检查任务是否有效
- `is_running()`: 检查任务是否正在运行
- `is_completed()`: 检查任务是否已完成
- `wait()`: 等待任务完成

## ⚙️ 配置说明

### 线程数配置

- **min_threads**: 最小线程数，线程池始终保持至少这么多线程
- **max_threads**: 最大线程数，线程池不会创建超过这个数量的线程

### 超时配置

- **task_timeout**: 工作线程等待任务的超时时间。如果超时且线程数大于最小值，线程会被回收
- **idle_timeout**: 线程空闲超时时间。清理线程会定期检查并回收空闲时间超过此值的线程

### 队列配置

- **queue_capacity**: 任务队列容量
  - `0`: 无限制（默认）
  - `> 0`: 限制队列大小，超出时提交任务会抛出异常

## 📝 使用示例

### 示例 1: 计算密集型任务

```cpp
#include "Thread_Pool.h"
#include <vector>
#include <iostream>

int main() {
    Thread_Pool pool(4, 8); // 4-8 个线程，适合 CPU 密集型任务
    
    std::vector<std::shared_ptr<Thread_Task>> tasks;
    
    // 提交计算任务
    for (int i = 0; i < 100; ++i) {
        auto task = pool.submit([i]() {
            long long sum = 0;
            for (int j = 0; j < 1000000; ++j) {
                sum += j;
            }
            std::cout << "任务 " << i << " 完成，结果: " << sum << std::endl;
        });
        tasks.push_back(task);
    }
    
    // 等待所有任务完成
    pool.wait_for_idle();
    
    // 打印统计信息
    std::cout << pool.get_stats() << std::endl;
    
    return 0;
}
```

### 示例 2: I/O 密集型任务

```cpp
#include "Thread_Pool.h"
#include <fstream>
#include <string>

int main() {
    // 更多线程用于 I/O 密集型任务
    Thread_Pool pool(10, 50);
    
    std::vector<std::string> files = {"file1.txt", "file2.txt", "file3.txt"};
    
    for (const auto& filename : files) {
        pool.submit([filename]() {
            std::ifstream file(filename);
            if (file.is_open()) {
                std::string content((std::istreambuf_iterator<char>(file)),
                                   std::istreambuf_iterator<char>());
                // 处理文件内容
                std::cout << "处理文件: " << filename 
                          << "，大小: " << content.size() << " 字节" << std::endl;
            }
        });
    }
    
    pool.wait_for_idle();
    return 0;
}
```

### 示例 3: 带队列限制的线程池

```cpp
#include "Thread_Pool.h"

int main() {
    // 限制队列大小为 100
    Thread_Pool pool(5, 20, 
                     std::chrono::seconds(5),   // task_timeout
                     std::chrono::seconds(300), // idle_timeout
                     100);                      // queue_capacity
    
    try {
        for (int i = 0; i < 200; ++i) {
            pool.submit([i]() {
                std::this_thread::sleep_for(std::chrono::milliseconds(100));
            });
        }
    } catch (const std::runtime_error& e) {
        std::cerr << "任务队列已满: " << e.what() << std::endl;
    }
    
    return 0;
}
```

## ⚠️ 注意事项

1. **线程池生命周期**：确保线程池对象在任务完成前不被销毁
2. **异常处理**：任务中的异常会被捕获，不会影响线程池运行
3. **任务函数**：确保任务函数是线程安全的
4. **资源管理**：线程池析构时会等待所有任务完成
5. **队列容量**：设置队列容量时，注意处理队列满的异常情况
6. **线程数设置**：根据实际需求设置合适的线程数，过多或过少都会影响性能

## 🔧 实现细节

- 使用 `std::mutex` 和 `std::condition_variable` 实现线程同步
- 任务执行在锁外进行，减少锁竞争
- 使用原子变量 (`std::atomic`) 维护统计信息
- 独立的清理线程定期回收空闲线程
- 工作线程在等待任务超时后自动退出（如果线程数大于最小值）

## 📄 许可证

请查看 LICENSE 文件了解许可证信息。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📧 联系方式

如有问题或建议，请通过 GitHub Issues 联系。


# 类图 (Class Diagram)

## 图表类型
Mermaid 类图（UML）

## 用途
展示面向对象系统的类结构、类之间的关系，常用于软件设计文档。

## 关键特性
- 使用 `classDiagram` 关键字
- 支持属性和方法定义
- 支持继承、实现、组合、聚合等关系
- 支持访问修饰符（+ public、- private、# protected）
- 适合技术文档和设计说明

## Mermaid 代码

```mermaid
classDiagram
    class Animal {
        -String name
        -int age
        +getName() String
        +setName(String name)
        +eat()
        +sleep()
    }
    
    class Dog {
        -String breed
        +bark()
        +fetch()
    }
    
    class Cat {
        -bool indoor
        +meow()
        +scratch()
    }
    
    class Owner {
        -String name
        -String phone
        +getPets() List~Animal~
        +addPet(Animal pet)
    }
    
    Animal <|-- Dog : 继承
    Animal <|-- Cat : 继承
    Owner o-- Animal : 拥有
    
    class Pet {
        <<interface>>
        +play()
        +feed()
    }
    
    Pet <|.. Dog : 实现
    Pet <|.. Cat : 实现
```

## 建议用处
- **系统设计**: 软件架构的类结构设计
- **代码文档**: 为复杂代码生成可视化文档
- **设计模式**: 展示设计模式的类关系
- **数据模型**: 展示实体关系（类似ER图）
- **API设计**: 展示接口和实现类的关系

## 使用技巧
- **关系类型**: 
  - `<|--` 继承
  - `<|..` 实现接口
  - `o--` 聚合
  - `*--` 组合
  - `-->` 关联
- **访问修饰符**: `+` 公有、`-` 私有、`#` 受保护
- **抽象类**: 使用斜体或 `<<abstract>>`
- **接口**: 使用 `<<interface>>`
- **泛型**: 使用 `~` 符号，如 `List~String~`

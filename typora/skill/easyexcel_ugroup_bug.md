# EasyExcel 2.2.6 + Lombok `uXxx` 字段写出为空 Bug 分析

## 问题现象

字段 `uGroup` 在数据库查询时能正常取到值，赋值给 VO 对象后调用 EasyExcel 导出，
Excel 中"小组名称"列始终为空。

**复现代码：**

```java
// VO 类（Lombok @Data 自动生成 getter/setter）
@Data
@ColumnWidth(20)
public class CrmArchitectureExportVO {

    @ExcelProperty(value = "小组名称", index = 4)
    private String uGroup;   // ← 问题字段
}

// Service 层赋值
CrmArchitectureExportVO vo = new CrmArchitectureExportVO();
vo.setUGroup(item.getuGroup());  // 值不为 null，确实有数据

// 导出
EasyExcel.write(os, CrmArchitectureExportVO.class)
         .excelType(ExcelTypeEnum.XLSX)
         .sheet("Sheet1")
         .doWrite(exportList);
// 结果：Excel 中小组名称列全部为空
```

---

## 根本原因

问题链条由三个部分共同构成：

### 1. EasyExcel 2.2.6 用 `cglib BeanMap` 读取字段值

通过反编译 `easyexcel-2.2.6.jar` 中的
`com.alibaba.excel.write.executor.ExcelWriteAddExecutor`，
可以看到常量池和字节码中的完整调用链：

**常量池（关键条目）：**

```
// ① 创建 BeanMap
#48 = net/sf/cglib/beans/BeanMap.create:(Ljava/lang/Object;)Lnet/sf/cglib/beans/BeanMap;

// ② 获取字段名
#56 = ExcelContentProperty.getField:()Ljava/lang/reflect/Field;
#57 = java/lang/reflect/Field.getName:()Ljava/lang/String;

// ③ 用字段名在 BeanMap 里做 containsKey 判断
#58 = net/sf/cglib/beans/BeanMap.containsKey:(Ljava/lang/Object;)Z

// ④ 命中才取值写 Excel
#60 = net/sf/cglib/beans/BeanMap.get:(Ljava/lang/Object;)Ljava/lang/Object;
```

**关键字节码（addOneRowOfDataToExcel 方法内）：**

```
// 第 424 行：field.getName() 取字段名，存入局部变量 filedName
424: invokevirtual #57   // Field.getName() → "uGroup"
427: astore 13           // filedName = "uGroup"

// 第 433 行：用字段名去 BeanMap 查
429: aload  6            // 压入 beanMap
431: aload  13           // 压入 "uGroup"
433: invokevirtual #58   // BeanMap.containsKey("uGroup")
436: ifeq  463           // 如果 false → 跳到 463，标记 uselessData=true，跳过写入

// 第 248 行：containsKey 为 true 时才调用 get 取值
248: invokevirtual #60   // BeanMap.get(fieldName) → 写入 Excel
```

结论：**EasyExcel 用 `field.getName()` 作为 key 去 BeanMap 里查，查不到就跳过，不写任何值。**

---

### 2. cglib `BeanMap` 通过 `Introspector` 注册属性名

cglib `BeanMap.create(object)` 内部调用 `java.beans.Introspector.getBeanInfo(clazz)`
来发现所有属性，属性名由 `Introspector.decapitalize()` 从 getter 方法名推导而来。

**JDK 8 `Introspector.decapitalize()` 源码（`java/beans/Introspector.java`）：**

```java
public static String decapitalize(String name) {
    if (name == null || name.length() == 0) {
        return name;
    }
    // ★ 关键规则：若前两个字符都是大写，则原样返回，不做转换
    if (name.length() > 1 && Character.isUpperCase(name.charAt(1)) &&
                    Character.isUpperCase(name.charAt(0))) {
        return name;
    }
    char chars[] = name.toCharArray();
    chars[0] = Character.toLowerCase(chars[0]);
    return new String(chars);
}
```

---

### 3. Lombok `@Data` 对 `uGroup` 生成的 getter 名触发上述规则

Lombok 生成 getter 时，将字段名第一个字符大写后拼接 `"get"`：

```
字段名：uGroup
大写首字母：UGroup
生成 getter：getUGroup()
```

`BeanMap` 用 `Introspector.decapitalize()` 解析 `getUGroup()`：

```
getUGroup()
  → 去掉前缀 "get" → "UGroup"
  → decapitalize("UGroup")：
      charAt(0) = 'U' → 大写 ✓
      charAt(1) = 'G' → 大写 ✓
      前两个字符都是大写 → 原样返回 "UGroup"（不转换！）

BeanMap 注册的属性 key = "UGroup"（大写 U）
```

而 EasyExcel 查找时用的是 `field.getName()` = `"uGroup"`（小写 u）：

```
BeanMap.containsKey("uGroup")
  → BeanMap 里只有 "UGroup"
  → "uGroup" ≠ "UGroup"
  → 返回 false
  → 跳过写入 → Excel 单元格为空
```

---

## 完整调用链示意

```
EasyExcel.doWrite(list)
  └─ ExcelWriteAddExecutor.addOneRowOfDataToExcel(vo, ...)
       ├─ beanMap = BeanMap.create(vo)
       │    └─ Introspector.getBeanInfo(CrmArchitectureExportVO.class)
       │         └─ 发现 getter: getUGroup()
       │              └─ decapitalize("UGroup") → "UGroup"  ← 注册 key="UGroup"
       │
       └─ for each field with @ExcelProperty:
            filedName = field.getName()          → "uGroup"
            beanMap.containsKey("uGroup")        → false ❌（只有 "UGroup"）
            → uselessData = true → 跳过 → 单元格写空
```

---

## 修复方案

在 `CrmArchitectureExportVO` 中，用 `@Getter(AccessLevel.NONE)` 阻止 Lombok
生成 `getUGroup()`，改为手写 `getuGroup()`（小写 u）：

```java
import lombok.AccessLevel;
import lombok.Data;
import lombok.Getter;

@Data
@ColumnWidth(20)
public class CrmArchitectureExportVO {

    @ExcelProperty(value = "小组名称", index = 4)
    @Getter(AccessLevel.NONE)          // ← 阻止 Lombok 生成 getUGroup()
    private String uGroup;

    public String getuGroup() {        // ← 手写，首字母小写
        return uGroup;
    }

    // 其余字段无需改动，Lombok @Data 正常生成 ...
}
```

**修复后调用链：**

```
BeanMap.create(vo)
  └─ Introspector 发现 getter: getuGroup()
       └─ 去掉 "get" → "uGroup"
            └─ decapitalize("uGroup")：
                 charAt(0) = 'u' → 小写
                 → 小写首字母（已是小写，无变化）→ "uGroup"
                 
BeanMap 注册 key = "uGroup" ✓

EasyExcel：
  filedName = field.getName() → "uGroup"
  beanMap.containsKey("uGroup") → true ✓
  beanMap.get("uGroup") → 取到值 ✓ → 正常写入 Excel
```

---

## 影响范围

所有满足以下条件的字段都会触发该 Bug：

| 条件 | 说明 |
|---|---|
| 使用 Lombok `@Data` 或 `@Getter` | 自动生成 getter |
| 字段名形如 `xYyyy`（单个小写字母 + 大写字母开头的词） | 如 `uGroup`、`eType`、`iPhone`... |
| 使用 EasyExcel 2.x（cglib BeanMap 方案） | 3.x 已改用其他反射方案，不受影响 |

**常见字段举例：** `uGroup`、`uGroupCode`、`eName`、`iPhone`、`xCount`

---

## 参考

- JDK 8 源码：`java/beans/Introspector.java` → `decapitalize()`
- EasyExcel 2.2.6 字节码：`com/alibaba/excel/write/executor/ExcelWriteAddExecutor.class`
- cglib：`net/sf/cglib/beans/BeanMap`

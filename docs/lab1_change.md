# 实验一改动记录

## 实现目标

- **必做（30分）**：`f32` 浮点类型 + `as` 类型转换
- **三选一（60分）**：多维数组

通过的新测试（共 10 个）：

| 测试 | 类别 |
|------|------|
| `float_basic` | 必做 |
| `float_arith` | 必做 |
| `float_cmp` | 必做 |
| `float_cast` | 必做 |
| `float_func` | 必做 |
| `array_2d_basic` | 三选一（多维数组） |
| `array_2d_init` | 三选一（多维数组） |
| `array_2d_matmul` | 三选一（多维数组） |
| `array_3d` | 三选一（多维数组） |
| `attention` | 三选一（多维数组） |

---

## 改动文件清单

### 1. `src/tealang.pest`

**新增规则：**

- `kw_f32`：关键字 `f32`，使用前瞻断言防止误匹配标识符前缀
- `kw_as`：关键字 `as`，后跟空白（确保 `asset` 不被误识别）
- `float_literal`：浮点字面量（原子规则），匹配 `[0-9]*\.[0-9]+`，例如 `3.14`、`.5`、`2.0`
- `array_type`：数组类型 `[type_spec; num]`，支持递归嵌套，例如 `[[i32; 4]; 3]`
- `cast_expr`：类型转换表达式，`expr_unit (as type_spec)?`

**修改规则：**

- `type_spec`：新增 `array_type`（在 `ref_type` 之后）和 `kw_f32`（在 `kw_i32` 之前）
- `arith_term`：操作数从 `expr_unit` 改为 `cast_expr`，使 `as` 的优先级高于 `*`/`/`
- `expr_unit`：新增 `op_sub ~ float_literal`（负浮点）和 `float_literal`（浮点字面量），均放在对应的整数选项之前，避免 `3.14` 的整数部分被 `num` 先匹配

---

### 2. `src/ast/types.rs`

- `BuiltIn` 枚举新增 `Float` 变体（对应 `f32`）
- `TypeSpecifierInner` 枚举新增 `Array { inner: Box<TypeSpecifier>, len: usize }` 变体，递归表示多维数组类型

---

### 3. `src/ast/expr.rs`

- 新增 `CastExpr` 结构体：`{ expr: Box<ExprUnit>, target_type: Box<TypeSpecifier> }`
- `ExprUnitInner` 枚举新增两个变体：
  - `Float(f32)`：浮点字面量
  - `Cast(Box<CastExpr>)`：类型转换表达式

---

### 4. `src/ast.rs`

- 在 `pub use expr::{...}` 中导出 `CastExpr`

---

### 5. `src/parser/common.rs`

- 新增 `parse_float(pair: Pair) -> ParseResult<f32>`：从 `float_literal` 节点解析 `f32` 值

---

### 6. `src/parser/decl.rs`

- `parse_type_spec()` 新增两个 match 分支（均在 `kw_i32` 之前）：
  - `Rule::array_type`：递归解析内层 `type_spec` 和数组长度 `num`，构造 `TypeSpecifierInner::Array`
  - `Rule::kw_f32`：构造 `TypeSpecifierInner::BuiltIn(BuiltIn::Float)`

---

### 7. `src/parser/expr.rs`

- 引入 `parse_float` 函数
- `parse_arith_term()`：调用 `parse_cast_expr()` 替换原来的 `parse_expr_unit()`，对应 grammar 中 `arith_term` 的修改
- 新增 `parse_cast_expr()`：解析 `cast_expr` 节点，若有 `as type_spec` 则返回 `ExprUnitInner::Cast`，否则直接返回内层 `ExprUnit`
- `parse_expr_unit()`：在 `-num` 检测之前新增 `-float_literal` 分支，在 `num` 检测之前新增 `float_literal` 分支

---

### 8. `src/ast/display.rs`

- `BuiltIn::Display`：`Float` 显示为 `"f32"`（同时修正 `Int` 从 `"int"` 改为 `"i32"`）
- `TypeSpecifierInner::Display`：`Array { inner, len }` 显示为 `"[inner; len]"`
- `ExprUnitInner::Display`：新增 `Float(v)` 和 `Cast(c)` 两个分支

---

### 9. `src/ast/tree.rs`

- `ExprUnit::fmt_tree()` 中 `ExprUnitInner` 的 match 新增两个分支：
  - `Float(v)`：输出 `Float({v})`
  - `Cast(c)`：输出 `Cast(as {target_type})`

---

### 10. `src/ir/gen/conversions.rs`（桩代码）

- `base_dtype()` 和 `Dtype::from(&TypeSpecifier)` 新增 `TypeSpecifierInner::Array` → `todo!()` 桩，使编译通过（IR 生成超出本实验范围）

---

### 11. `src/ir/gen/function_gen.rs`（桩代码）

- `handle_expr_unit()` 新增 `ExprUnitInner::Float` 和 `ExprUnitInner::Cast` → `todo!()` 桩

---

## 测试指令

```bash
# 编译检查
cargo build

# 必做：f32 + as 全部测试
cargo test float_

# 三选一：多维数组全部测试
cargo test array_
cargo test attention

# 单独运行某个测试
cargo test float_basic
cargo test float_arith
cargo test float_cmp
cargo test float_cast
cargo test float_func
cargo test array_2d_basic
cargo test array_2d_init
cargo test array_2d_matmul
cargo test array_3d
cargo test attention

# 查看某个文件的 AST 输出（手动验证）
cargo run -- tests/float_basic/float_basic.tea --emit ast
cargo run -- tests/float_cast/float_cast.tea --emit ast
cargo run -- tests/array_2d_basic/array_2d_basic.tea --emit ast
cargo run -- tests/array_3d/array_3d.tea --emit ast
cargo run -- tests/attention/attention.tea --emit ast

# 跑全部测试（注意：for_* / struct_method_* 和 compile-run 类测试会失败，属预期）
cargo test
```

---

## 设计说明

### 多维数组类型的递归解析

`[[i32; 4]; 3]` 在语法上是：外层 `array_type` 包含 `type_spec`，而该 `type_spec` 又解析为内层 `array_type`。`type_spec` 规则的修改使得这种递归天然成立，`var_decl`/`typed_var_decl` 规则无需改动。

### 多维数组索引无需改动

`mat[i][j]` 已经被现有的 `identifier ~ expr_suffix*` 链式结构支持，每个 `[...]` 是一个 `expr_suffix`，通过 `parse_expr_suffix()` 递归构建 `ArrayExpr` 嵌套节点。

### cast 的运算符优先级

`cast_expr` 位于 `arith_term` 内部、`expr_unit` 之上，因此 `as` 的绑定力高于 `*`/`/`，高于 `+`/`-`。`a + b as i32` 等价于 `a + (b as i32)`，符合规范。

### float_literal 顺序

在 `expr_unit` 中，`float_literal` 选项必须出现在 `num` 之前。PEG 有序选择保证了 `3.14` 会整体被 `float_literal` 匹配，而不会先被 `num` 吃掉 `3`，留下无法解析的 `.14`。

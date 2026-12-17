# toy-compiler

用 Go 写的玩具编译器：手写词法和语法分析，把代码解析成语法树，再翻译成 LLVM IR 文本，可以用 `lli` 直接运行。

A toy compiler written in Go: a hand-written lexer and parser build an AST, which is then translated into LLVM IR text.

## 怎么跑

```bash
go run main.go
```

仓库里没有 `go.mod`，如果运行时提示找不到 `go.mod`，先执行 `go mod init toy-compiler`。

程序会依次输出三段内容：每个示例语句的语法树、实际执行的两条语句、以及生成的 LLVM IR。把最后一段 IR 保存成 `code.ll`，用 `lli code.ll` 可以运行它。

## 目录结构

| 目录 | 内容 |
|---|---|
| `token/` | 词法分析 |
| `ast/` | 语法分析，生成语法树 |
| `translater/` | 把语法树翻译成 LLVM IR |

## 进度

这是个没有完成的实验。词法里定义了加减乘除和 `if` / `then`，但示例只演示了函数定义、函数调用、加法和字符串字面量；没有看到变量和流程控制的实现。

> **状态**：个人实验项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。

## 原始说明

用go写的玩具编译器，最终目标是后端套用LLVM生成本机字节码

## Code:
```go
parseCode("def test()")
parseCode("def test(p1,p2)")
parseCode("a1")
parseCode("1+1")
parseCode("p1(a,b)+p2(a,b)")
parseCode("1+(2+3)")
parseCode("def test(p1,p2) p1(a,b)+p2(a,b)")
parseCode("def showMessge(msg) toy_print(msg)")
parseCode("showMessge('test')")
```

## AST:
```go
command>def test(), 解析AST：def-()-(SIG)test()Body Expr: empty-()
command>def test(p1,p2), 解析AST：def-()-(SIG)test(p1,p2,)Body Expr: empty-()
command>a1, 解析AST：identifier-a1()
command>1+1, 解析AST：Operator-(+)(LHS: 1)numeric-()---(RHS: 1)numeric-()---
command>p1(a,b)+p2(a,b), 解析AST：Operator-(+)(LHS: 0)identifier-p1()-(CALL)p1(a,b,)---(RHS: 0)identifier-p2()-(CALL)p2(a,b,)---
command>1+(2+3), 解析AST：Operator-(+)(LHS: 1)numeric-()---(RHS: 0)Operator-(+)(LHS: 2)numeric-()---(RHS: 3)numeric-()------
command>def test(p1,p2) p1(a,b)+p2(a,b), 解析AST：def-()-(SIG)test(p1,p2,)Body Expr: Operator-(+)(LHS: 0)identifier-p1()-(CALL)p1(a,b,)---(RHS: 0)identifier-p2()-(CALL)p2(a,b,)---
command>def showMessge(msg) toy_print(msg), 解析AST：def-()-(SIG)showMessge(msg,)Body Expr: identifier-toy_print()-(CALL)toy_print(msg,)
command>showMessge('test'), 解析AST：identifier-showMessge()-(CALL)showMessge('test',)


*********RUN CODE**********
CODE 2 RUN>def showMessge(msg) toy_print(msg)
CODE 2 RUN>showMessge('test')
```

## LLVM IR:
``` llvm ir

declare i32 @puts(i8* nocapture) nounwind



@.test = private unnamed_addr constant [6 x i8] c"test\0A\00"



define void @showMessge(){
;

	%cast210 = getelementptr [6 x i8], [6 x i8]* @.test, i64 0, i64 0
	call i32 @puts(i8* %cast210)

	ret void
}



define i32 @main(){
;


	call void @showMessge()
	ret i32 0
}
```

## lli
```
>>lli code.ll
>>test
```

# Assignments for the InfiniTensor Winter Training Camp

## 学习路径

■ 视频课程<br>
→ 冬季训练营先导课程录播与习题详解见：<https://www.infinitensor.com/camp/winter2026/stage/0/course/programming-basics>

■ 编程实践<br>
→ C++ 习题库：<https://github.com/InfiniTensor/learning-cxx>

■ 自动评分<br>
→ 系统使用指南：<https://github.com/InfiniTensor/learning-tools>

## 晋级机制

- [ ] 完成 C++ 全部基础作业
- [ ] 提交成绩至课程平台

## 作业目录

当前只做 C++ 基础作业，全部放在 [`C++ Exercises`](<C++ Exercises/>) 中。题目保留官方初始模板，由本人独立完成。

## 开始写作业

电脑需要先有 C++ 工具链（Windows 上可用 MSVC，或其他平台对应的 GCC/Clang）和 [xmake](https://xmake.io/)。进入作业目录：

```powershell
cd "C++ Exercises"
xmake
```

按题号练习并查看当前这一题的测试结果：

```powershell
xmake run learn 0
```

把 `0` 换成要练习的题号即可（基础作业为 `0` 到 `33`）。全部写完或想查看进度时：

```powershell
xmake run summary
```

`learning-tools` 是额外的本地评测封装；它评测 `learning-cxx` 时调用的也正是 `xmake run summary`。写题本身只需要 xmake 和 C++ 工具链，不要求先安装 `learning-tools`。官方详细说明见 [`C++ Exercises/README.md`](<C++ Exercises/README.md>)。

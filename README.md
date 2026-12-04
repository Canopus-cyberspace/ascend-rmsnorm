# AddRmsNormBias

基于 Ascend C 的残差相加、RMS 归一化与偏置融合算子。核函数按尾维和片上缓冲区预算选择分块、对齐和多核切分。仓库包含 v29 算子源码及本地验证入口。

在安装对应 CANN 工具链的 Linux/Ascend 环境中加载 `set_env.sh`。Python 数据脚本需安装 NumPy，再按目标架构执行以下构建命令。

```bash
cmake -S . -B build -DNPU_ARCH=dav-2201
cmake --build build --parallel
```

运行默认小样本的生成、执行和结果比较使用 `bash run.sh`。性能和扩展输入尺寸取决于芯片、CANN 版本和测试用例。

`main.asc`、数据生成和校验入口沿用赛事模板，`kernel.asc` 包含工程实现。

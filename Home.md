### Motivation

当前，vllm-ascend社区包含以下自动化测试：

1. UT测试，包含了可以在CPU运行的UT测试，用于对函数实现做基本的单元测试。
2. E2E测试，包含了单卡测试、多卡测试、文档测试、精度测试等在昇腾NPU环境上运行的测试。

当前的E2E测试主要存在以下GAP：

**1. 缺少在线测试：**当前面向开发态场景的测试较多，但从用户视角出发的门槛测试较少，例如在线场景的serving测试等。
**2. 缺少每日冒烟测试：**当前的每日冒烟测试仅包含文档测试、精度测试，质量看护力度不足

因此，我们希望新增每日冒烟测试（nightly test），通过冒烟测试看护每日代码质量，并且在vLLM版本升级、关键依赖升级、版本转测、发布阶段，提供重要的参考。

### Proposed Change

在社区增加每日冒烟测试（nightly test），原有的用例以及CI保持不变。同时我们建议：

1. 冒烟测试反映了最基础的版本质量，RC版本及正式版本发布前，应当通过全量冒烟测试。
2. 冒烟测试失败后，所有PR禁止合入直到问题解决，开发人员应该第一时间解决冒烟问题，如发现问题引入PR可选择修复或回退。

### 1，开源用例与运行策略

第一批计划上线冒烟用例如下表：

| 用例名称                                                      | 资源        | 耗时估计(成功) |
| --------------------------------------------------------------- | ------------- | ---------------- |
| vllm-单算子_Qwen3-32B  A2单机混部功能验证                    | A2单机四卡  | 5min           |
| vllm-图模式aclgraph_Qwen3-32B  A2单机混部功能验证            | A2单机四卡  | 6min           |
| vlm-图模式aclgraph-qwen3-32B W8A8单机混部A2性能               | A2单机四卡  | 19min          |
| vllm图模式aclgraph_Qwen3-32B-w8A8单机A2混部精度验证aime2024  | A2单机四卡  | 22min          |
| vllm-单算子_Qwen3-32B  A3单机混部功能验证                    | A3单机4die  | 6min           |
| vllm-图模式aclgraph_Qwen3-32B  A3单机混部功能验证            | A3单机4die  | 6min           |
| vlm-图模式aclgraph-qwen3-32B W8A8单机A3混部性能               | A3单机4die  | 16min          |
| vllm图模式aclgraph_Qwen3-32B-w8A8单机A3混部精度验证aime2024  | A3单机4die  | 27min          |
| vllm-单算子_DeepSeekR1-A3单机混部功能验证                    | A3单机16die | 12min          |
| vllm-图模式torchair_DeepSeekR1-A3单机混部功能验证            | A3单机16die | 12min          |
| vllm-图模式torchair_DeepSeekR1-A3单机混部性能测试            | A3单机16die | 16min          |
| vllm图模式torchair_deepseek_R1_w8A8单机A3混部精度验证gsm8k | A3单机16die | 8min           |
| vllm-单算子_DeepSeekR1-A2双机混部功能验证                    | A2双机16卡  | 6min           |
| vllm-图模式torchair_DeepSeekR1-A2双机混部功能验证            | A2双机16卡  | 13min          |
| vllm图模式torchair_deepseek_R1_w8A8双机A2混部精度验证gsm8k | A2双机16卡  | 5min           |

- 用例主要涉及功能，性能和精度。其中功能用例为以特定配置拉起服务后测试请求返回，性能和精度使用Aisbench测试，精度按照版本要求判断是否达标，性能用例对比基线不劣化
- 硬件形态涉及A2单双机，A3单机，后续会新增A2四机，A3双机PD分离等其他场景用例
- 现有ut与e2e定义为开发自测试，每个pr触发，主要集中在白天；新增的nightly test每天凌晨环境空闲后定时触发，总时间约为2-3小时
- 随时更新用例

### 2，开源测试代码设计

#### 2.1 测试方式与目录设计

测试框架采用pytest，所有用例均为在线测试（与目标场景对齐）

功能测试用例写法参考
https://github.com/vllm-project/vllm/blob/36429096171ff8785645c40c662d859dddedd829/tests/utils.py

性能精度用例使用aisbench

在tests目录的e2e目录下增加nightly目录，大致结构如下：

```
vllm-ascend/tests/e2e/nightly/
    configs/ #存放性能精度用例配置
        *.yaml
    models/  #存放模型的性能精度测试
        test_*.py
    feature/  # 特性强相关用例
        function_call/
        prefix_cache/
        ...
    conftest.py
```

#### 2.2 流水线和环境部署

与存量用例保持一致，环境基于上游基础镜像搭建。基础镜像是上一个商发版本，包含了cann和pta。

单机任务：增加.github/workflows/vllm_ascend_nightly_test.yaml，同时覆盖A2和A3单机多卡的任务

多机任务：增加.github/workflows/vllm_ascend_nightly_test_multinode.yaml。
当前社区仅有A3多机资源，社区方案为使用k8s调度，PD分离的proxy在主节点启动，性能精度测试也在主节点的pod进行

#### 2.3 模型权重

与存量用例保持一致，权重统一从modelscope的vllm-ascend仓获取：
https://modelscope.cn/organization/vllm-ascend

如该仓中无用例所需权重，先将权重上传到modelscope，首次运行时下载并缓存到服务器

#### 2.4 aisbench性能精度测试

在vllm-ascend的tools目录下放置aisbench公共方法，性能精度用例调用

与存量用例保持一致，用例使用的数据集从huggingface获取，自制数据集上传到huggingface，首次运行时下载并缓存到服务器

aisbench环境在每次流水线启动后搭建，搭建过程约10min+，计划后续优化至环境上固化aisbench环境，不在每次运行前搭建

nightly test中的性能精度测试暂时不以出性能精度数据为目的，后续可考虑将数据对接每日看板

#### 2.5 扩展与演进

新增用例对框架代码改动尽量少，目标态为：

- 功能用例的新增：仅需增加模型路径，配置
- 性能精度用例的新增：仅需增加aisbench的配置项和命令

nightly test中如识别到经常由于代码修改引入bug导致失败的用例，可以转变为pr级e2e用例

外部测试贡献：所有新增用例都作为样例供外部参考

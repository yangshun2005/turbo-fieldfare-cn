### 构建顺序

1. 配置工具链
    - 安装 Xcode 26
    - 选择工具链
        - `xcode-select --switch`
        - 使用 `swift --version` 验证
2. 构建包
    1. `swift build`
    2. `swift build --build-tests`
3. 运行聚焦过滤器

*   三空格标记一级
    *   四空格嵌套二级
        *   三级
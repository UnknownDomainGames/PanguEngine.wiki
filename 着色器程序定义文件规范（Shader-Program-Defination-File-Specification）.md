shader.json
```json
{
    "Parent": "<继承的着色器文件>",
    "Enable": ["<启用的GL功能>"],
    "Blend": {
        "SFactor": "",
        "DFactor": ""
    },
    "CullFace": "",
    "Vertex": "<顶点着色器文件名>",
    "Fragment": "<片元着色器文件名>",
    "PreProcessor": "<着色器预处理脚本>"
}
```
示例Shader（`world.json`)：
```json
{
    "Enable": ["CULL_FACE", "DEPTH_TEST", "BLEND", "TEXTURE0"],
    "Blend": {
        "SFactor": "SRC_ALPHA",
        "DFactor": "ONE_MINUS_SRC_ALPHA"
    },
    "CullFace": "BACK",
    "Vertex": "world.vert",
    "Fragment": "world.frag"
}
```

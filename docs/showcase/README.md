# IFC Viewer Pro: Actual IFC model inspection / 真实 IFC 模型查看

Source: `0a4bb5ace68e70b80e1c81fd0c49055ece34425f` (unmodified production build). Linux x64, Chromium 158, software WebGL (SwiftShader), 1600×900 at DPR 1. `npm ci` and `npm run build` succeeded. The app was tested through its actual file input and model-tree controls using the production preview path. Original samples are already included under [public/samples](../../public/samples/).

| Bundled IFC | Actual result |
|---|---|
| Structure_Model.ifc (686,731 bytes) | Visible geometry; model tree beam search and selection; property panel retrieved Express ID 10668, GlobalId, description 250*1200, material CONCRETE/C30 and quantity fields; X clipping visibly trimmed geometry. |
| Wellness_Center.ifc (20,873,456 bytes) | Visible building and terrain; zoomed view captured after loading. |
| LED_Screen.ifc (5,114,836 bytes) | File and hierarchy appeared in the app; software-renderer screenshot timed out. WebIFC logged self-intersecting composite curves. No geometry correctness claim. |

[Beam selection EN](selected-beam-en.png) · [中文构件属性](selected-beam-zh.png) · [Section EN](structure-section-en.png) · [中文剖切](structure-section-zh.png) · [Wellness Center EN](wellness-detail-en.png) · [中文建筑模型](wellness-detail-zh.png)

中文：实际运行仓库自带文件，验证结构树搜索、构件选取、原始 IFC 属性读取和剖切；Wellness Center 成功显示。LED 样例虽打开了文件及结构树，但软件渲染截图超时且 WebIFC 报曲线自交。部分源文件分类/属性呈现为 Unknown、Undefined 或中文原字段，未声称语义和几何全量校验；保留原始截图。测试为软件渲染环境，不代表显卡性能。

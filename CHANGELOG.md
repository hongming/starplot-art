# 0.2.1

- 已在 macOS / Python 3.13 环境中验证兼容 StarPlot 0.23.1；与 0.22.0 对照时，原有 53 项测试均通过。
- 五种绘图类、全部 13 种投影及 NakedEye 的代表性配置验证通过。
- 将安装依赖范围更新为 `starplot>=0.21.4,<0.24`，修正旧 wheel 无法与 0.23.1 同时安装的问题。
- 更新中英文 README；绘图实现、插画资源及使用方式保持不变。

---

- Verified compatibility with StarPlot 0.23.1 on macOS / Python 3.13; all 53 existing tests pass against both 0.22.0 and 0.23.1.
- Validated representative configurations of all five plot classes, all 13 projections, and NakedEye.
- Update the dependency range to `starplot>=0.21.4,<0.24`, allowing installation alongside 0.23.1.
- Update the bilingual README; plotting implementation, artwork assets, and usage remain unchanged.

# 0.2.0

- 支持 StarPlot 0.22.0，并保留 0.21.4 兼容性。
- 新增 Mercator、ObliqueMercator、PlateCarree、Robinson；覆盖全部 13 种官方投影。
- 用 SVG Canvas 接口检查替代固定版本字符串检查；安装依赖范围为 `starplot>=0.21.4,<0.23`。
- 渲染缓存区分 StarPlot 版本，避免跨版本复用。
- 新增 `run_demo_projections.py`，默认生成全部 13 种投影的 PNG。
- 增加原生 NakedEye 肉眼视场示例与 30°/50°/60° 验证（需要 StarPlot 0.22.0）；仍使用 OpticPlot。
- 五种绘图类、资源和 `ArtConfig` 用法保持一致。

Mercator 的天极奇点、各投影的适用范围和原生绘图类的限制仍然适用；测试代表性参数不等于验证所有参数组合。

---

- Support StarPlot 0.22.0, retaining compatibility with 0.21.4.
- Add Mercator, ObliqueMercator, PlateCarree and Robinson: all 13 documented projections.
- Check the SVG Canvas interface instead of an exact version string; dependency range: `starplot>=0.21.4,<0.23`.
- Separate render caches by StarPlot version.
- Add `run_demo_projections.py` to export PNG examples of all 13 projections.
- Add a native NakedEye demo and 30/50/60-degree validation (StarPlot 0.22.0 required), using OpticPlot.
- Keep the five plot classes, artwork assets and `ArtConfig` workflow.

Native projection domains and plot-class restrictions still apply. Validation covers representative configurations, not every possible parameter combination.

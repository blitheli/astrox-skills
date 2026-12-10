---
name: earth2moon
description: 地月/月地转移轨道计算(TLI 高度/倾角/FPA 与近月点高度/Btheta)。用户需要按 TLI 与近月点约束设计地月转移、考虑发射点经纬度修正发射/TLI 时刻、或读取 FSD/TLI/LOI 特征点星历时使用。
---

# 地月转移轨道技能 (Earth2Moon)

通过 Astrox WebAPI 的 `POST /Earth2Moon/E2M_AltFpaInc_AltBtheta` 与 `POST /Earth2Moon/E2M_AltFpaInc_AltBtheta_Launch`,封装库函数 `E2MBase.E2M_AltFpaInc_AltBtheta` / `E2MBase.E2M_AltFpaInc_AltBtheta_Launch`。已知 TLI 点高度、轨道倾角、飞行路径角(FPA),以及近月点(LOI)高度与 Btheta,求解地月或月地转移轨道。

- `Tof > 0`: 地月转移
- `Tof < 0`: 月地转移
- `_Launch` 变体要求 `Tof > 0`,并根据发射点经纬度、升降轨发射与最短滑行时长修正发射时刻和 TLI 时刻,再用二体圆轨道补充 FSD→TLI 段

接口调用前服务端加载 JPL DE430 历表(与现有单元测试一致)。字段以 ASTROX Web API(`http://astrox.cn:8765/scalar/v1`, OpenAPI `/openapi/v1.json`)为准,不自行编造。

## 核心指令 (Core Instructions)

1. **输入解析**:识别 TLI 历元 `TliEpoch`、飞行时间 `Tof`(小时)、`TliAltitude`/`TliInclination`/`TliFPA`/`TliOutNorth`、近月 `LoiAlt`/`LoiBtheta`;若用户给出发射点,再取 `FsdLon`/`FsdLat`/`IsJiang`/`MinDtHx` 并改调 `_Launch` 端点。
2. **端点选择**:无发射点约束用 `/Earth2Moon/E2M_AltFpaInc_AltBtheta`;有发射点约束且 `Tof>0` 用 `/Earth2Moon/E2M_AltFpaInc_AltBtheta_Launch`。
3. **单位**:高度 `km`,角度 `deg`,飞行时间 `hour`,滑行/主动段时长 `MinDtHx` 为 `s`;输出 RV 为 `m`/`m/s`,`Params` 字典单位为 `km`/`km/s`/`deg`。
4. **API 调用逻辑**:向 `{BASE_URL}/Earth2Moon/...` 发送 `POST`,`Content-Type: application/json`。
5. **结果判定**:HTTP 200 且 `IsMCSSuccess === true`(注意本接口成功字段名为 `IsMCSSuccess`,不是 `IsSuccess`)。
6. **不要编造字段**:库侧 `UpdateFSD`/`UpdateLLO` 等后处理不在 API 请求体中;请求只传 OpenAPI schema 列出的字段。

## API 规范 (Tool Definition)

### 接口 1:`POST /Earth2Moon/E2M_AltFpaInc_AltBtheta`

地月转移轨道计算(TLI 倾角, 近月点高度与 Btheta)。对应 `E2MBase.E2M_AltFpaInc_AltBtheta`。

#### 输入 (`E2M_AltFpaInc_AltBtheta_Input`)

| 参数名 | 类型 | 必须 | 缺省值示例 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `TliEpoch` | string | 否 | `2029-07-17T04:00:00.000Z` | TLI 历元时刻(UTCG),格式 `yyyy-MM-ddTHH:mm:ss.fffZ` |
| `Tof` | number | 否 | `72` | 地月飞行时间(hour);`>0` 地月转移,`<0` 月地转移 |
| `TliAltitude` | number | 否 | `170` | TLI 处高度(km) |
| `TliInclination` | number | 否 | `45` | TLI 处轨道倾角(deg) |
| `TliFPA` | number | 否 | `0` | TLI 处飞行路径角 FPA(deg) |
| `TliOutNorth` | int32 | 否 | `1` | `1`:北半球出发、升轨;`-1`:南半球出发、降轨 |
| `LoiAlt` | number | 否 | `200` | 近月处高度(km) |
| `LoiBtheta` | number | 否 | `0` | 近月处 Btheta(deg) |

### 接口 2:`POST /Earth2Moon/E2M_AltFpaInc_AltBtheta_Launch`

考虑发射点约束的地月转移轨道计算。对应 `E2MBase.E2M_AltFpaInc_AltBtheta_Launch`。要求 `Tof > 0`。

#### 输入 (`E2M_AltFpaInc_AltBtheta_Launch_Input`)

在接口 1 字段基础上增加:

| 参数名 | 类型 | 必须 | 缺省值示例 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `FsdLon` | number | 否 | `111.01` | 发射点经度(deg) |
| `FsdLat` | number | 否 | `19.7` | 发射点纬度(deg) |
| `IsJiang` | boolean | 否 | `true` | `true`:降轨发射 |
| `MinDtHx` | number | 否 | `3000` | 从 TLI 点往后推的时长(s),包含滑行段和火箭主动段时长 |
| *(其余)* | | | | 与接口 1 同名同义:`TliEpoch`/`Tof`/`TliAltitude`/`TliInclination`/`TliFPA`/`TliOutNorth`/`LoiAlt`/`LoiBtheta` |

### 输出 (`E2M_Output`,对应 `E2MResults`)

| 字段名 | 类型 | 说明 |
| :--- | :--- | :--- |
| `IsMCSSuccess` | boolean | 是否运行成功 |
| `Message` | string \| null | 相关信息 |
| `EpochFSD` | string \| null | 地球发射点(或着陆点)历元(UTCG);未计算时不输出 |
| `EpochTLI` | string \| null | TLI 历元(UTCG) |
| `EpochLOI` | string \| null | 月球近月点历元(UTCG) |
| `EpochLLO` | string \| null | LOI 点往前或往后递推一段时长的历元;未计算时不输出 |
| `RV_FSD` | number[] \| null | `EpochFSD` 时刻地心惯性系 `[x,y,z,vx,vy,vz]`(m,m/s) |
| `RV_TLI` | number[] \| null | TLI 处地心惯性系位置速度(m,m/s) |
| `RV_LOI` | number[] \| null | LOI 处月心惯性系位置速度(m,m/s) |
| `RV_LLO` | number[] \| null | `EpochLLO` 月心惯性系位置速度(m,m/s) |
| `ListT` | number[] \| null | 地心惯性系全程时间数组(距 `EpochTLI` 的秒数) |
| `ListRV` | number[][] \| null | 与 `ListT` 对应的位置速度数组(m,m/s) |
| `ListX` | number[][] \| null | 优化过程自变量 |
| `ListFvalue` | number[][] \| null | 优化过程函数值 |
| `RootXF_Head` | string \| null | 自变量、函数值表头 |
| `Params` | object \| null | `E2MResults.GetDic()`:FSD/TLI/LOI 参数字典(单位 km,km/s,deg) |

## 注意事项

- 时间字符串使用 UTCG ISO8601,例如 `2025-01-07T04:00:00.000Z`。
- `_Launch` 端点要求 `Tof > 0`;月地转移(`Tof < 0`)只用基础端点。
- 成功判定字段是 **`IsMCSSuccess`**,不要误用其它接口的 `IsSuccess`。
- `Params` 中常见键包括 `TliLat`/`TliLon`/`TliAlt`/`TliVelMag`/`TliVelAz`/`LoiAlt`/`LoiVelMag`/`LoiVelAz`/`TofHours` 等;以实际响应为准。
- OpenAPI 示例默认值对齐文昌发射点算例(`Tof=72`,`TliAltitude=170`);月地算例见 fixture `e2m-alt-fpa-inc-alt-btheta-min.json`。
- 摘要结果时应报告 `IsMCSSuccess`、`EpochFSD`/`EpochTLI`/`EpochLOI`、`Params` 中关键量,以及可选的 `RV_TLI`/`RV_LOI`。

## 标准执行流程

1. 参数预检:确认 `TliEpoch` 与 `Tof` 语义正确;有发射点时 `Tof>0` 且经纬度齐全。
2. 请求构造:只填 OpenAPI 字段;省略字段则使用服务端缺省。
3. 结果判定:HTTP 200 + `IsMCSSuccess === true`。
4. 输出归一化:摘要历元、`Params` 关键量、必要时截取 `ListT`/`ListRV` 长度说明。

## 调用示例

### 示例 1:月地转移(基础端点)

对应上游测试 `E2M_AltFpaInc_AltBtheta_Test_20200623`。`Tof=-72` 为月地转移;TLI 历元 `2025-01-07T04:00:00.000Z`。

```bash
export BASE_URL=http://astrox.cn:8765
curl "${BASE_URL}/Earth2Moon/E2M_AltFpaInc_AltBtheta" \
  --request POST \
  --header 'Content-Type: application/json' \
  --data-binary @skills/earth2moon/fixtures/e2m-alt-fpa-inc-alt-btheta-min.json
```

实测参考(直连服务,2026-12-10):`IsMCSSuccess=true`;`Params.TliLat≈-1.6797`,`TliVelMag≈10.9314`,`TliVelAz≈45.0243`,`LoiVelMag≈2.5225`,`LoiVelAz≈262.40`。

### 示例 2:文昌发射点约束的地月转移

对应上游测试 `E2M_AltFpaInc_AltBtheta_LaunchTest`。发射点 lon=`111.01` lat=`19.7`,`IsJiang=true`,`MinDtHx=3000`。

```bash
export BASE_URL=http://astrox.cn:8765
curl "${BASE_URL}/Earth2Moon/E2M_AltFpaInc_AltBtheta_Launch" \
  --request POST \
  --header 'Content-Type: application/json' \
  --data-binary @skills/earth2moon/fixtures/e2m-alt-fpa-inc-alt-btheta-launch-wenchang.json
```

实测参考(直连服务,2026-12-10):`IsMCSSuccess=true`;服务端修正后 `EpochFSD≈2029-07-17T09:23:26Z`,`EpochTLI≈2029-07-17T10:23:13Z`,`EpochLOI≈2029-07-20T10:23:13Z`;`Params.TliLat≈25.5805`,`TliVelMag≈10.9502`,`TliVelAz≈51.6141`。

## Fixtures

- `skills/earth2moon/fixtures/e2m-alt-fpa-inc-alt-btheta-min.json`:月地转移最小请求(`Tof=-72`),对齐 `E2M_AltFpaInc_AltBtheta_Test_20200623` 的 API 输入(不含库侧 `UpdateFSD`)。
- `skills/earth2moon/fixtures/e2m-alt-fpa-inc-alt-btheta-launch-wenchang.json`:文昌发射点地月转移,对齐 `E2M_AltFpaInc_AltBtheta_LaunchTest`。

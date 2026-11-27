# 新生儿听筛设备现场交接与复筛办理

fixtures/site.json 保存场地、设备和业务约定。fixtures/shift.ndjson 为合成班次记录，所有人、设备及凭据编号用于室内联调。

## 现场记录

全部信息是演练编号，计数仅描述设备自己的数据完整性。方案允许的 probe_family、qual_window 和 join_sites 为示例交接规则，result 是厂商给出的演练码，任何流程不从这些码推断健康。at 为点位统一时间秒，attempt 只在 boot 内有效。contact 给的是实际佩戴范围，测量须在完整接触窗口内。
booking 对应实际场地与能力，probe_move 是可核对的实物转借。qual_correction 的 valid_s 覆盖同一个设备校验窗口的更正范围。旧回执 issue 保留当时签出和引用的原始测次号。

## 本地回放

使用 Python 3.11 或更新版本，程序仅依赖标准库。在仓库根目录运行 `python3 -m unittest -v` 可检查数据与回放连接。运行 `python3 device_feed.py inspect` 查看设备消息数。`python3 device_feed.py serve` 在本机 9060 端口开启 HTTP 服务。可通过 --port、--trace 和 --outbox 调整监听端口、输入记录和发件文件。

设备信封每行包含 cursor、device、event 和 payload。cursor 从 1 开始，表示消息到达顺序；设备自身的时刻、序列和身份保留在 payload。可能晚到的现场消息按样本中的到达顺序回放。

GET /events 的 after 参数是最后读到的 cursor，缺省为 0，limit 在 1 到 250 之间。返回 events 以及可供下次读取的 after。POST /outbox 接收包含 device 和 payload 的 JSON 对象，返回 HTTP 202 表示发件已记入本地文件。实际设备的接收、读回和动作由各设备输入提供。

## 补充现场字段

方案的 same_visit 为真时，要求左右侧能在同一个到场窗接续。capacity 给出该点位、探头及有效时间内可办理的侧。booking 中的 visit 为现场确认过的到场单号。

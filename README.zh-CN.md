# 嵌入式开源软件真实缺陷发现荣誉墙

> **声明**：此荣誉墙中所有 BUG 均由本人研发的嵌入式软件测试验证解决方案**自动发现并提交精确最小修复**——“自动定位缺陷 → 确定性复现 → 精确最小修复 → 回归闭环”正是我们 **Co-TDD（智能化研测一体）研发范式**的必要基座。如需商务咨询或开源社区合作，欢迎私信（DM）、微信：`wescerliu`、致信 [wescerliu@gmail.com](mailto:wescerliu@gmail.com) 或联系 X（Twitter）：[@LWescer89104](https://x.com/LWescer89104)。

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <img alt="开源项目" src="https://img.shields.io/badge/%E8%A6%86%E7%9B%96%E6%97%97%E8%88%B0%E9%A1%B9%E7%9B%AE-13-0969da?style=flat-square" />
  <img alt="公开提案" src="https://img.shields.io/badge/%E5%85%AC%E5%BC%80%20PR%20%2F%20Issue-43-1f883d?style=flat-square" />
  <img alt="独立缺陷" src="https://img.shields.io/badge/%E7%8B%AC%E7%AB%8B%E7%9C%9F%E5%AE%9E%E7%BC%BA%E9%99%B7-75-cf222e?style=flat-square" />
  <img alt="发现周期" src="https://img.shields.io/badge/%E5%8F%91%E7%8E%B0%E5%91%A8%E6%9C%9F-3%E5%A4%A9%20(12--29~31)-bf8700?style=flat-square" />
  <img alt="上游已合入" src="https://img.shields.io/badge/%E4%B8%8A%E6%B8%B8%E5%B7%B2%E5%90%88%E5%85%A5%20Merged-3-8250df?style=flat-square" />
  <img alt="维护者批准" src="https://img.shields.io/badge/%E7%BB%B4%E6%8A%A4%E8%80%85%E5%B7%B2%E6%89%B9%E5%87%86%20Approved-5-1a7f37?style=flat-square" />
</p>

本仓库公开记录在 **3 天内（`2026-12-29` ~ `2026-12-31`）** 对 **13 个旗舰高可信与安全关键（Safety-Critical）开源项目最新主分支**自动发现并提交**精确最小修复与回归验证**的 **75 个独立真实缺陷**，全部直链上游公开 PR / Issue。

> **为什么这份实证具有代际说服力**：上述顶级开源库此前既经历了**传统静/动态分析工具多年的持续扫描**，也在**今年经历了多波 AI 驱动的开源社区集中挖掘**。在 72 小时内仍能自动化检出 75 个真实缺陷并给出可直接合入主线的精确最小修复，不仅表明高可信软件中依然存在大量未被暴露的深层隐患，也用公开可复核的真实案例实证了本方案相对传统方案与常规 AI 扫描的显著优越性。

- **实证与精确最小修复口径（Co-TDD 基座）**：不止于缺陷检出——每条记录均附带代码级根因分析、最小复现/回归测试与面向主线合入标准的**精确最小修复补丁**，直链上游公开 PR / Issue；问题类型采用 **MITRE CWE + 高可信嵌入式工程通用缺陷分类**，多缺陷合一 PR 以 `①②③` 逐项拆分精确计数。
- **负责任披露原则**：涉及安全敏感、正处于上游协调披露期的私有安全通告（Private Advisory / 待公开 CVE）**绝不提前录入本公开仓库**，仅待上游完成修复并正式公开后纳入“已公开安全通告”章节。

> **实测战绩汇总**（截至 `2026-12-31`）：覆盖 **13 个**旗舰开源嵌入式项目 · 累计公开提交 **43 项**上游 PR / Issue · 实测确认 **75 个**独立真实缺陷（其中 **3 项 PR 已获上游合入 Merged**、**5 项 PR 已获核心维护者批准 Approved**、**2 项 Issue 获维护者复现确认**）。

---

## 按项目汇总

| 项目 | 领域 | 公开提案数 | 独立缺陷数 | 上游最新进展 |
| :--- | :--- | :---: | :---: | :--- |
| **Apache NuttX** (`apache/nuttx`) | POSIX 嵌入式 RTOS | 10 | **24** | **已批准 1 项**（`#24555`），9 项 PR 审阅中 |
| **RIOT-OS** (`RIOT-OS/RIOT`) | 物联网 / MCU RTOS | 6 | **11** | **已合入 1 项**（`#23411`），5 项 PR 审阅中 |
| **libcoap** (`obgm/libcoap`) | CoAP / 物联网协议栈 | 5 | **8** | 5 项 PR 审阅中（`#2431`–`#2435`） |
| **Zephyr RTOS** (`zephyrproject-rtos/zephyr`) | 高安全与物联网 RTOS | 5 | **7** | 2 项 Issue 维护者确认，3 项 PR 审阅中 |
| **Eclipse Paho Embedded C** (`eclipse-paho/paho.mqtt.embedded-c`) | MQTT 协议栈 | 3 | **6** | 3 项 PR 与 2 项 Issue 待审 |
| **CANopenNode** (`CANopenNode/CANopenNode`) | 工业总线 CANopen 协议栈 | 3 | **4** | 社区 7 小时内响应提交 PR `#681`，2 项 PR 待审 |
| **Contiki-NG** (`contiki-ng/contiki-ng`) | 低功耗物联网 OS | 3 | **4** | **全部 3 项 PR 获维护者批准**（`#3381`/`#3382`/`#3383`） |
| **LVGL** (`lvgl/lvgl`) | 嵌入式图形库 | 2 | **4** | 2 项 PR 活跃审阅中 |
| **Eclipse ThreadX** (`eclipse-threadx/threadx`) | 安全认证 RTOS | 2 | **2** | **全部 2 项 PR 已合入**（`#955`、`#956`） |
| **FreeRTOS-Plus-TCP** (`FreeRTOS/FreeRTOS-Plus-TCP`) | 嵌入式 TCP/IP 协议栈 | 1 | **2** | 1 项 PR 审阅中（附 5 项回归单测） |
| **TinyUSB** (`hathach/tinyusb`) | 嵌入式 USB 协议栈 | 1 | **1** | **官方修复 PR `#4929` 已批准**（2 小时内采纳） |
| **Mbed TLS** (`Mbed-TLS/mbedtls`) | TLS 与 PSA 密码学库 | 1 | **1** | 1 项 PR 审阅中（附 `ChangeLog.d`） |
| **littlefs** (`littlefs-project/littlefs`) | 掉电安全 Flash 文件系统 | 1 | **1** | 1 项 Issue 与 1 项 PR 待审 |
| **合计（13 个旗舰项目）** | **RTOS · 协议栈 · 文件系统 · 密码库 · GUI** | **43** | **75** | **3 已合入 · 5 维护者批准 · 2 已确认** |

---

## 真实开源缺陷明细表

| 项目 | 缺陷 | 状态与发现日 | 问题类型与分项缺陷明细 | 链接 |
| :--- | :---: | :---: | :--- | :--- |
| **Eclipse ThreadX** (`eclipse-threadx/threadx`) | **1** | **已合入 Merged**<br><sub>发现 2026-12-31</sub> | **模块停止线程创建失败未检查致空解引用/双删缺陷（CWE-252 / CWE-476 / CWE-415）**<br>① `common_modules/module_manager/src/txm_module_manager_stop.c` `_txm_module_manager_stop()` 丢弃 `_txm_module_manager_thread_create()` 失败返回值，随后无条件终止并删除未创建/已删线程 | [PR #955](https://github.com/eclipse-threadx/threadx/pull/955) |
| **Eclipse ThreadX** (`eclipse-threadx/threadx`) | **1** | **已合入 Merged**<br><sub>发现 2026-12-31</sub> | **模块部分启动失败遗漏释放内核栈内存泄漏缺陷（CWE-401）**<br>① `common_modules/module_manager/src/txm_module_manager_start.c` `_txm_module_manager_start()` 在回调线程创建失败时未释放已挂入 `txm_module_instance_object_list_head` 的用户态内核栈 | [PR #956](https://github.com/eclipse-threadx/threadx/pull/956) |
| **RIOT-OS** (`RIOT-OS/RIOT`) | **1** | **已合入 Merged**<br><sub>发现 2026-12-31</sub> | **条件断言误写赋值导致契约守卫失效（CWE-481）**<br>① `sys/suit/transport/worker.c:247` `suit_worker_trigger_prepared()` 将 `assert(buffer == _manifest_buf)` 误写为 `assert(buffer = _manifest_buf)`，因静态数组地址恒非空致断言永真且被宏括号屏蔽 `-Wparentheses` 告警 | [PR #23411](https://github.com/RIOT-OS/RIOT/pull/23411) |
| **TinyUSB** (`hathach/tinyusb`) | **1** | **已批准 Approved**<br><sub>发现 2026-12-29</sub> | **缓冲区与队列边界缺陷（CWE-682）**<br>① `tu_fifo_discard_n()` 溢出覆写型 FIFO 未修正读指针导致残留旧数据（官方 2 小时内采纳并提交修复 PR `#4929`，已获批准） | [Issue #4926](https://github.com/hathach/tinyusb/issues/4926) · [官方 PR #4929](https://github.com/hathach/tinyusb/pull/4929) |
| **Contiki-NG** (`contiki-ng/contiki-ng`) | **1** | **已批准 Approved**<br><sub>发现 2026-12-30</sub> | **缓冲区越界读缺陷（CWE-125）**<br>① `stack_check_get_usage()` 两处循环先解引用 `*p` 再检查 `p < GET_STACK_ORIGIN()`，栈满时越界读栈顶外内存 | [PR #3381](https://github.com/contiki-ng/contiki-ng/pull/3381) |
| **Contiki-NG** (`contiki-ng/contiki-ng`) | **1** | **已批准 Approved**<br><sub>发现 2026-12-30</sub> | **数值解析溢出校验失效缺陷（CWE-190 / CWE-252）**<br>① `aql-lexer.c` `next_real()` 误写 `if(long_value == 0 && errno != 0)`，对 `strtol()` `ERANGE` 溢出与空解析均失效 | [PR #3382](https://github.com/contiki-ng/contiki-ng/pull/3382) |
| **Contiki-NG** (`contiki-ng/contiki-ng`) | **2** | **已批准 Approved**<br><sub>发现 2026-12-30</sub> | **格式化截断偏移越界与协议越界发包缺陷（CWE-125 / CWE-252）**<br>`coap-res-well-known-core.c` `ADD_STRING_IF_POSSIBLE`：① 未校验 `snprintf()` 截断返回值；② 未将 `bufpos` 限幅到 `preferred_size` 致 CoAP Block2 向外发送超长旧缓冲数据 | [PR #3383](https://github.com/contiki-ng/contiki-ng/pull/3383) |
| **Zephyr RTOS** (`zephyrproject-rtos/zephyr`) | **1** | **已确认 Confirmed**<br><sub>发现 2026-12-29</sub> | **状态机与控制流逻辑缺陷（CWE-841）**<br>① `smf_execute_all_entry_actions()` 祖先入口动作重定向后继续进入废弃子状态（维护者复现确认，关联在审 PR `#130369`） | [Issue #131144](https://github.com/zephyrproject-rtos/zephyr/issues/131144) · [PR #130369](https://github.com/zephyrproject-rtos/zephyr/pull/130369) |
| **Zephyr RTOS** (`zephyrproject-rtos/zephyr`) | **1** | **已确认 Confirmed**<br><sub>发现 2026-12-30</sub> | **异常路径清理与状态守卫泄漏（CWE-459）**<br>① `smf_set_state()` 3 处退出动作提前返回漏清 `internal->is_exit`，导致后续状态切换永久误报 `SMF_ERR_TRANSITION_IN_EXIT`（维护者受邀独立提交） | [Issue #131201](https://github.com/zephyrproject-rtos/zephyr/issues/131201) |
| **Zephyr RTOS** (`zephyrproject-rtos/zephyr`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **数值解析溢出与负值回绕缺陷（CWE-190 / CWE-681）**<br>① `lib/utils/json.c` `decode_uint32()`/`decode_uint64()` 接受负数 JSON 回绕写入无符号字段；② LP64 平台缺失 `value > UINT32_MAX` 校验导致越界整数静默截断（附 `ZTEST` 单测） | [PR #131273](https://github.com/zephyrproject-rtos/zephyr/pull/131273) |
| **Zephyr RTOS** (`zephyrproject-rtos/zephyr`) | **1** | 审阅中<br><sub>发现 2026-12-30</sub> | **缓冲区容量校验乘法溢出缺陷（CWE-190 / CWE-787）**<br>① `lib/utils/hex.c` `bin2hex()` 以 `(buflen * 2U) + 1U` 校验输出容量，超大 `buflen` 回绕绕过检查引发写越界 | [PR #131274](https://github.com/zephyrproject-rtos/zephyr/pull/131274) |
| **Zephyr RTOS** (`zephyrproject-rtos/zephyr`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **HTTP OTA 协议头数值解析与范围校验缺陷（CWE-190 / CWE-20）**<br>① `subsys/mgmt/fota_http/fota_http.c` `parse_content_range()` 缺失负号/空白/`ERANGE`/非数字校验致畸形头回绕 `SIZE_MAX`；② 缺失 `start <= range_end < total` 区间一致性校验 | [PR #131290](https://github.com/zephyrproject-rtos/zephyr/pull/131290) |
| **Apache NuttX** (`apache/nuttx`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **端口数值解析缩窄截断与空串放行缺陷（CWE-681 / CWE-20）**<br>① `libs/libc/netdb/lib_getaddrinfo.c` 将 64 位 `strtol()` 先缩窄至 32 位 `int port` 再校验 `0..65535`（LP64 下 `"4294967376"` 截断为 `80`）；② 空串 `""` 与 `"-0"` 被接受为端口 `0` | [PR #24554](https://github.com/apache/nuttx/pull/24554) |
| **Apache NuttX** (`apache/nuttx`) | **3** | **已批准 Approved**<br><sub>发现 2026-12-30</sub> | **多处缓冲区写越界与下溢缺陷（CWE-787 / CWE-191）**<br>`libs/libc/stream/lib_libbsprintf.c` `lib_bsprintf()`：① `%s` 先写 8 字节指针再判边界；② `%*` 漏边界校验；③ `size == 0` 触发 `size - 1` 下溢绕过全部保护 | [PR #24555](https://github.com/apache/nuttx/pull/24555) |
| **Apache NuttX** (`apache/nuttx`) | **3** | 审阅中<br><sub>发现 2026-12-30</sub> | **内核跟踪驱动栈缓冲区越界写缺陷（CWE-121 / CWE-787）**<br>`drivers/note/note_driver.c` `note_driver_vprintf_ip()`：① `NOTE_PRINTF_UINT32` 先写 `var` 再判容量；② `NOTE_PRINTF_DOUBLE` 先写再判；③ `NOTE_PRINTF_STRING` 先写再判，引发内核栈越界写 | [PR #24556](https://github.com/apache/nuttx/pull/24556) |
| **Apache NuttX** (`apache/nuttx`) | **3** | 审阅中<br><sub>发现 2026-12-30</sub> | **NAND 驱动下溢与无上限缓冲区越界写缺陷（CWE-191 / CWE-787）**<br>`drivers/mtd/mtd_nandscheme.c` `nandscheme_build4096()`：① `eccoffset + eccsize` 无符号加法回绕；② 小 OOB `sparesize - eccsize - 2` 下溢为 254；③ 大 OOB 未校验 `xbytepos[78]` 上限 | [PR #24559](https://github.com/apache/nuttx/pull/24559) |
| **Apache NuttX** (`apache/nuttx`) | **3** | 审阅中<br><sub>发现 2026-12-30</sub> | **内存输出流零长度下溢越界写与容量回绕缺陷（CWE-191 / CWE-787 / CWE-190）**<br>`lib_memoutstream.c` 与 `lib_memsostream.c`：① `buflen == 0` 无条件 `buflen - 1` 下溢并越界写 `buffer[0]`；② `memsostream_puts()` 二次减 1 误返 `-1`；③ `offset + len + 1` 加法回绕 | [PR #24561](https://github.com/apache/nuttx/pull/24561) |
| **Apache NuttX** (`apache/nuttx`) | **1** | 审阅中<br><sub>发现 2026-12-31</sub> | **异常路径 IOB 缓冲链双重释放缺陷（CWE-415）**<br>① `net/ipfrag/ipfrag.c` `ip_fragout_slice()` 中 `reorg` 已由 `ip_fragout_allocfragbuf()` 挂入 `fragq`，`allocfail` 路径先 `iob_free_chain(reorg)` 再 `iob_free_queue(fragq)` 导致双重释放 | [PR #24583](https://github.com/apache/nuttx/pull/24583) |
| **Apache NuttX** (`apache/nuttx`) | **1** | 审阅中<br><sub>发现 2026-12-31</sub> | **IPv6 分片头指针错指前序扩展头缺陷（CWE-704 / CWE-823）**<br>① `net/ipfrag/ipv6_frag.c` `ipv6_fragin_getinfo()` 遍历扩展头后误将指向前序扩展头的 `exthdr`（而非 `payload`）强转为分片头 | [PR #24584](https://github.com/apache/nuttx/pull/24584) |
| **Apache NuttX** (`apache/nuttx`) | **1** | 审阅中<br><sub>发现 2026-12-31</sub> | **无符号变量误做 `< 0` 死错误检查缺陷（CWE-570 / CWE-195）**<br>① `drivers/usbhost/usbhost_enumerate.c` `usbhost_enumerate()` 将 `int` 返回值赋给 `uint8_t funcaddr` 后判 `funcaddr < 0`（永假），分配失败时发送非法设备地址并误返陈旧 `ret` | [PR #24585](https://github.com/apache/nuttx/pull/24585) |
| **Apache NuttX** (`apache/nuttx`) | **3** | 审阅中<br><sub>发现 2026-12-31</sub> | **USB 复合设备描述符循环下溢、移位 UB 与备用接口漏滤缺陷（CWE-191 / CWE-190 / CWE-670）**<br>`drivers/usbhost/usbhost_composite.c` `usbhost_composite()`：① 两处循环 `desclen - sizeof(...)` 在 `desclen < 2` 下溢 `size_t`；② `iad->nifs == 31/32` 及 `ifno == 31` 有符号左移 UB；③ Pass 2 遗漏 `ifdesc->alt == 0` 过滤致合法备用接口设备枚举失败 | [PR #24586](https://github.com/apache/nuttx/pull/24586) |
| **Apache NuttX** (`apache/nuttx`) | **4** | 审阅中<br><sub>发现 2026-12-31</sub> | **GPT 分区解析错误吞没、LBA 区间下溢、步长错配与大端序偏差（CWE-252 / CWE-191 / CWE-198）**<br>`fs/partition/fs_gpt.c` `parse_gpt_partition()`：① 备用 GPT 头有效但分区项校验失败时误返 `0 (OK)`；② 未检 `starting_lba <= ending_lba` 致 `nblocks` 下溢；③ 未按 `sizeof_partition_entry` 步长索引分区项；④ 大端序下对未转换 `ending_lba` 先加 1 | [PR #24587](https://github.com/apache/nuttx/pull/24587) |
| **Mbed TLS** (`Mbed-TLS/mbedtls`) | **1** | 审阅中<br><sub>发现 2026-12-31</sub> | **PSA 多段对称加密错误路径遗漏 `psa_cipher_abort()` 资源泄漏缺陷（CWE-404 / CWE-401）**<br>① `library/ssl_msg.c` `mbedtls_ssl_encrypt_buf()` 与 `mbedtls_ssl_decrypt_buf()` 在 `psa_cipher_set_iv/update/finish` 失败时直接返回，未按 PSA 规范中止活动操作上下文（附 `ChangeLog.d`） | [PR #11170](https://github.com/Mbed-TLS/mbedtls/pull/11170) |
| **FreeRTOS-Plus-TCP** (`FreeRTOS/FreeRTOS-Plus-TCP`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **二进制流读写边界无符号加法回绕缺陷（CWE-190 / CWE-787 / CWE-125）**<br>`source/FreeRTOS_BitConfig.c`：① `xBitConfig_read_uc()` `(uxIndex + uxNeeded) <= uxSize` 加法回绕；② `vBitConfig_write_uc()` 同类加法回绕（附 5 项回归单测） | [PR #1445](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/pull/1445) |
| **RIOT-OS** (`RIOT-OS/RIOT`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **认证加密解密长度下溢越界读与密钥残留缺陷（CWE-191 / CWE-125 / CWE-226）**<br>`sys/crypto/chacha20poly1305.c` `chacha20poly1305_decrypt()`：① 缺失 `cipherlen < 16` 校验致 `size_t` 下溢堆越界读；② 解密后未擦除栈上密钥上下文 `ctx`（附回归单测） | [PR #23404](https://github.com/RIOT-OS/RIOT/pull/23404) |
| **RIOT-OS** (`RIOT-OS/RIOT`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **环形缓冲区边界加法回绕与回绕偏移差 2 字节缺陷（CWE-190 / CWE-125）**<br>`sys/chunked_ringbuffer/chunked_ringbuffer.c` `crb_peek_bytes()`：① `offset + len` 无符号加法回绕绕过边界检查；② 跨尾回绕 `start - buffer_end + 1` 偏移差 2 字节且构造越界指针（附回归单测） | [PR #23405](https://github.com/RIOT-OS/RIOT/pull/23405) |
| **RIOT-OS** (`RIOT-OS/RIOT`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **CoAP 资源目录报文解析 4 处越界读缺陷（CWE-125）**<br>`sys/net/application_layer/cord/ep/cord_ep.c` `_on_discover()`：① 两处循环先解引用 `*start`/`*end` 再判 `< limit`；② 循环外未判 `>= limit` 解引用尾后 1 字节 | [PR #23406](https://github.com/RIOT-OS/RIOT/pull/23406) |
| **RIOT-OS** (`RIOT-OS/RIOT`) | **1** | 审阅中<br><sub>发现 2026-12-30</sub> | **有符号最小负数取反未定义行为缺陷（CWE-190）**<br>① `sys/fmt/fmt.c` `fmt_s32_dfp()` 直接对 `int32_t` 执行 `-val`，当 `val == INT32_MIN`（`-2147483648`）时触发有符号整数溢出 UB | [PR #23407](https://github.com/RIOT-OS/RIOT/pull/23407) |
| **RIOT-OS** (`RIOT-OS/RIOT`) | **3** | 审阅中<br><sub>发现 2026-12-30</sub> | **EEPROM 注册表搬移差一损坏、空间加法回绕与冷启陈旧指针缺陷（CWE-193 / CWE-190 / CWE-908）**<br>`sys/eepreg/eepreg.c`：① `_move_data()` `len - count` 差一漏拷首字节并越界覆写 1 字节（删首项后 `"1234"` 变为 `"A234"`）；② `_new_entry()` `meta_len + data_len` 32 位回绕与 `uint8_t` 名称截断；③ `eepreg_write()` 初始化前读取陈旧 `reg_end` | [PR #23408](https://github.com/RIOT-OS/RIOT/pull/23408) |
| **CANopenNode** (`CANopenNode/CANopenNode`) | **1** | 审阅中<br><sub>发现 2026-12-29</sub> | **数值计算与精度截断缺陷（CWE-681）**<br>① `CO_fifo_cpyTok2R64()` 误用单精度 `strtof()` 解析 64 位双精度浮点数 `REAL64` 致精度丢失与大数溢出 `+inf`（社区 7 小时内响应提交修复 PR `#681`） | [Issue #680](https://github.com/CANopenNode/CANopenNode/issues/680) · [PR #681](https://github.com/CANopenNode/CANopenNode/pull/681) |
| **CANopenNode** (`CANopenNode/CANopenNode`) | **1** | 审阅中<br><sub>发现 2026-12-30</sub> | **协议解析与输入边界缺陷（CWE-670）**<br>① `CO_fifo_cpyTok2Hex`/`Vs`/`B64` 8 处 `CO_fifo_trimSpaces() \|\| (c == DELIM_COMMAND)` 短路顺序反转，注释换行后吞掉下一条命令 | [Issue #682](https://github.com/CANopenNode/CANopenNode/issues/682) · [PR #685](https://github.com/CANopenNode/CANopenNode/pull/685) |
| **CANopenNode** (`CANopenNode/CANopenNode`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **数值计算与算术溢出缺陷（CWE-190 / CWE-681）**<br>`CO_fifo_cpyTok2U*/I*`：① 缺失 `ERANGE` 与负号校验；② LP64 缩窄截断未检查导致越界整数静默写入 | [Issue #683](https://github.com/CANopenNode/CANopenNode/issues/683) · [PR #684](https://github.com/CANopenNode/CANopenNode/pull/684) |
| **littlefs** (`littlefs-project/littlefs`) | **1** | 审阅中<br><sub>发现 2026-12-30</sub> | **内存分配尺寸乘法溢出缺陷（CWE-190 / CWE-680）**<br>① `lfs_rambd_create()` 对 `erase_size * erase_count` 未做 32 位乘法溢出校验，回绕后分配小块内存致堆越界 | [Issue #1265](https://github.com/littlefs-project/littlefs/issues/1265) · [PR #1266](https://github.com/littlefs-project/littlefs/pull/1266) |
| **Eclipse Paho Embedded C** (`eclipse-paho/paho.mqtt.embedded-c`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **缓冲区边界与格式化越界写缺陷（CWE-120 / CWE-787）**<br>① `MQTTStringFormat_connect()`/`ack()` 连续累加 `snprintf()` 返回值未校验截断致负长度与越界写；② `MQTTFormat_toServerString()` 末尾 `strbuf[strbuflen] = '\0'` 越界写 1 字节 | [Issue #281](https://github.com/eclipse-paho/paho.mqtt.embedded-c/issues/281) · [PR #283](https://github.com/eclipse-paho/paho.mqtt.embedded-c/pull/283) |
| **Eclipse Paho Embedded C** (`eclipse-paho/paho.mqtt.embedded-c`) | **1** | 审阅中<br><sub>发现 2026-12-30</sub> | **协议报文类型与错误状态校验缺陷（CWE-670 / CWE-755）**<br>① `MQTTDeserialize_unsuback()` 仅写 `if (type == UNSUBACK) rc = 1;` 缺少 `else rc = 0;`，把非 `UNSUBACK` 与截断报文均误判成功 | [Issue #282](https://github.com/eclipse-paho/paho.mqtt.embedded-c/issues/282) · [PR #284](https://github.com/eclipse-paho/paho.mqtt.embedded-c/pull/284) |
| **Eclipse Paho Embedded C** (`eclipse-paho/paho.mqtt.embedded-c`) | **3** | 审阅中<br><sub>发现 2026-12-31</sub> | **有符号长度负值转无符号拷贝溢出、长度加法溢出与空指针未定义行为（CWE-195 / CWE-190 / CWE-476）**<br>`MQTTPacket/src/MQTTSerializePublish.c` `MQTTSerialize_publish()` / `MQTTSerialize_publishLength()`：① 负 `payloadlen` 绕过 `buflen` 校验并在 `memcpy()` 转为 `SIZE_MAX` 导致崩溃；② 大 `payloadlen` 触发 32 位有符号加法溢出绕过边界检查；③ `payload == NULL` 触发 `memcpy` 空指针解引用及零长 `memcpy(ptr, NULL, 0)` 未定义行为（兼容 MQTT v3.1.1 与 MQTTV5） | [PR #285](https://github.com/eclipse-paho/paho.mqtt.embedded-c/pull/285) |
| **LVGL** (`lvgl/lvgl`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **异常路径内存泄漏与空指针解引用缺陷（CWE-401 / CWE-476）**<br>① `lv_checkbox_set_text()` `lv_realloc` 原地覆写致 OOM 泄漏；② `lv_keyboard_update_ctrl_map()` `lv_malloc` 未判空直接 `lv_memcpy` | [PR #11331](https://github.com/lvgl/lvgl/pull/11331) |
| **LVGL** (`lvgl/lvgl`) | **2** | 审阅中<br><sub>发现 2026-12-30</sub> | **异常路径内存泄漏与空指针解引用缺陷（CWE-401 / CWE-476）**<br>① `lv_anim_timeline_add()` 先自增计数再原地 `lv_realloc` 且未判空；② `_lv_tree_class_create_node()` 先倍增容量再原地 `lv_realloc` 且未判空 | [PR #11332](https://github.com/lvgl/lvgl/pull/11332) |
| **libcoap** (`obgm/libcoap`) | **1** | 审阅中<br><sub>发现 2026-12-31</sub> | **代理转发错误路径未摘链回滚致资源泄漏与 `cache_key` 双重释放缺陷（CWE-401 / CWE-415）**<br>① `src/coap_proxy.c` `coap_proxy_forward_request_lkd()` 在 `proxy_req` 入链后遇错跳 `failed:` 未摘链释放亦未回滚 `proxy_cache->ref`，致僵尸节点/PDU 引用泄漏、清理期发出幽灵 `5.04` 响应并重复释放调用方持有的 `cache_key` | [PR #2431](https://github.com/obgm/libcoap/pull/2431) |
| **libcoap** (`obgm/libcoap`) | **2** | 审阅中<br><sub>发现 2026-12-31</sub> | **Q-Block 区间删尾差一丢块与 OOM `sent_pdu` 空指针解引用缺陷（CWE-193 / CWE-476）**<br>`src/coap_block.c`：① `blocks_delete_entry()` 删尾块执行 `end--` 后误判 `begin == end` 整段删除，致 `[k, k+1]` 删 `k+1` 时静默丢失块 `k`；② `coap_block_delete_lg_xmit()` 在 `coap_add_data_large_internal()` 早期失败路径直接解引用为空的 `lg_xmit->sent_pdu` 并遗留悬垂 `pdu->lg_xmit` | [PR #2432](https://github.com/obgm/libcoap/pull/2432) |
| **libcoap** (`obgm/libcoap`) | **1** | 审阅中<br><sub>发现 2026-12-31</sub> | **URI 点段检测百分号解码赋值错位缺陷（CWE-670）**<br>① `src/coap_uri.c` `coap_check_dots()` 两处将 `p = '.'` 误置于 `%2e`/`%2E` 判断之外，将合法字面段 `"%%2e"` 误判为 `".."` 导致前一级路径段被错误折叠 | [PR #2433](https://github.com/obgm/libcoap/pull/2433) |
| **libcoap** (`obgm/libcoap`) | **2** | 审阅中<br><sub>发现 2026-12-31</sub> | **OOM 复位发包与 4.02 错误响应空指针解引用缺陷（CWE-476）**<br>`src/coap_net.c`：① `coap_send_rst_lkd()` 未判空 `request`，当 `coap_handle_dgram()` 中 `coap_pdu_init()` OOM 返回 NULL 时直接解引用 `request->type`；② `coap_new_error_response()` 在 `4.02` 分支无条件解引用可为空的 `opts` | [PR #2434](https://github.com/obgm/libcoap/pull/2434) |
| **libcoap** (`obgm/libcoap`) | **2** | 审阅中<br><sub>发现 2026-12-31</sub> | **大端架构 `Hop-Limit` 选项编码错误与默认宏误用缺陷（CWE-198 / CWE-704）**<br>① `src/coap_pdu.c` `coap_add_option_internal()` 将 `size_t` 强转为 `(uint8_t *)` 写入 1 字节且误用 `COAP_OPTION_HOP_LIMIT` 替代 `COAP_DEFAULT_HOP_LIMIT`，大端序下恒编码为 `0`；② `src/coap_net.c` `prepend_508_ip()` 同类强转 `size_t` `255` 致大端序编码为 `0` | [PR #2435](https://github.com/obgm/libcoap/pull/2435) |
| **合计（13 个开源项目 · 43 项提案）** | **75** | **3 已合入 · 5 已批准**<br><sub>2026-12-29 ~ 12-31</sub> | 覆盖内存越界写/读、双重释放、整数回绕/下溢/UB、有符号转无符号拷贝溢出、空指针/泄漏、协议/URI/分区/USB 解析、大端编码错误、状态机守卫泄漏、断言赋值失效、EEPROM/FIFO 数据损坏与 PSA 加密上下文释放等核心嵌入式缺陷族 | 43 项上游 PR / Issue |

---

## 已公开安全通告 / CVE

*本节预留给已完成上游协调披露、官方已正式公布修复与编号的 CVE / GHSA 安全通告。*

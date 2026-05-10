---
name: learned-android-reverse-engineering
description: 安卓逆向工程速查——APK 反编译、Frida Hook、动态静态分析。触发：逆向安卓、分析 APK、Hook Java 方法、Frida 脚本
---

# 安卓逆向工程速查手册

## 来源
- 学习日期：2026-05-05
- 学习时长：25min
- 知识条目：8 条

## 核心工具速查

| 工具 | 用途 | 安装 |
|------|------|------|
| Apktool | APK 反编译/重打包 | `brew install apktool` 或下载 jar |
| JADX | Dex → Java 反编译 | 需 JDK 17+，下载 release |
| Frida | 动态插桩 Hook | `pip install frida-tools` |
| objection | Frida 交互式 REPL | `pip install objection` |

## 常用命令

### Apktool
```bash
apktool d app.apk                    # 反编译 APK（资源 + smali）
apktool d -f -s app.apk              # 只解资源，不反编译 dex
apktool b app_folder                  # 重打包为 APK
```

### JADX
```bash
jadx-gui app.apk                      # 图形化反编译器
jadx -d output_dir app.apk            # 命令行反编译
```

### Frida
```bash
frida -U -l hook.js com.example.app   # USB 模式注入脚本
frida-ps -U                           # 列出运行中进程
frida-trace -U -i "secret*" com.example.app  # 跟踪函数
```

### objection
```bash
objection -g com.example.app explore  # 进入交互式 REPL
# REPL 内常用：
android hooking list activities        # 列出所有 Activity
android hooking list classes           # 列出所有类
android hooking watch method com.example.app.Login.login  # 监控方法调用
```

## Frida Hook 模板

### Hook Java 方法
```javascript
Java.perform(function() {
    var cls = Java.use("com.example.app.Login");
    cls.verifyPassword.implementation = function(input) {
        console.log("[*] Input: " + input);
        var result = this.verifyPassword(input);
        console.log("[*] Result: " + result);
        return result;
    };
});
```

### 绕过反调试
```javascript
Java.perform(function() {
    var Debug = Java.use("android.os.Debug");
    Debug.isDebuggerConnected.implementation = function() {
        return false;
    };
});
```

### Hook 构造函数
```javascript
Java.perform(function() {
    var cls = Java.use("com.example.app.Config");
    cls.$init.implementation = function() {
        console.log("[*] Config created");
        this.$init();
    };
});
```

## 逆向分析工作流

```
APK 文件
├── 静态分析
│   ├── Apktool d → 资源文件 + AndroidManifest.xml
│   ├── jadx-gui → Java 源码 + 交叉引用
│   └── 代码审计 → 定位关键函数/加密逻辑
├── 动态分析
│   ├── Frida 注入 → Hook 目标函数
│   ├── objection REPL → 运行时探索
│   └── 行为监控 → 网络请求/文件读写/权限调用
└── 混合验证
    ├── 静态定位 → 动态 Hook 验证
    └── Smali 修改 → 重打包 → 测试
```

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| APK 有壳保护 | 先脱壳（Frida dump / FDex2），再反编译 |
| 反编译代码混淆严重 | 结合 Frida 动态分析，观察运行时值 |
| 目标有反调试 | Frida 绕过 `isDebuggerConnected`、`ptrace` 检测 |
| 无法连接 Frida | 确认 `frida-server` 版本匹配，检查 SELinux |
| 重打包后闪退 | 检查签名、检查完整性校验、patch smali |

## 重要资源

- [Apktool](https://github.com/iBotPeaches/Apktool) — APK 反编译/重打包
- [JADX](https://github.com/skylot/jadx) — Dex→Java 反编译器
- [Frida](https://github.com/frida/frida) — 动态插桩框架
- [objection](https://github.com/sensepost/objection) — Frida 交互式 REPL
- [OWASP MASTG](https://github.com/OWASP/owasp-mastg) — 移动安全测试指南
- [Frida CodeShare](https://codeshare.frida.re/) — 社区 Frida 脚本库

# Health Reminder

<img src="./assets/readme/hero.svg" width="100%" alt="一条绿色弧线快要走满，末端是一个休息的圆点">

这是一个放在菜单栏或系统托盘里的健康提醒。默认按屏幕亮着的时间累计，也可以改成按你真正在动键盘和鼠标的时间。提醒响过之后，下一轮自己开始。

Mac 和 Windows 都有。

## 怎么用

Mac 上最省事的办法：从 GitHub Releases 下载最新的 DMG，把 `HealthReminder.app` 放进「应用程序」，再打开。

想从源码自己打包：

```bash
bash Scripts/package_app.sh
ditto build/HealthReminder.app /Applications/HealthReminder.app
open /Applications/HealthReminder.app
```

覆盖已经在跑的版本之前，先退出 HealthReminder。`build` 里的那个 app 只适合临时看一眼。

常用设置可以在菜单栏的「设置...」里改，也可以自己建一份配置：

```bash
mkdir -p ~/.config/HealthReminder
cp config.example.env ~/.config/HealthReminder/config.env
```

配置只认 `KEY=value`。写 `15 * 60` 这种算式不会生效。

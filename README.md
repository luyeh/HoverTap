<div align="center">

# HoverTap · 悬停轻点

**你来决定点哪里，让食指歇一会儿。**  
*You do the pointing. Give your clicking finger a break.*

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-2563EB?style=flat-square) ![Preview](https://img.shields.io/badge/v0.3.0-preview-0F766E?style=flat-square) ![Offline](https://img.shields.io/badge/Offline-no%20telemetry-475569?style=flat-square)

[版本与下载 · Releases](https://github.com/luyeh/HoverTap/releases)　·　[说说你的体验 · Feedback](https://github.com/luyeh/HoverTap/issues)

</div>

HoverTap 是一款 Windows 悬停点击工具。把指针移到想点的地方，停稳半秒左右，它就替你按一次左键。哪怕你留在原地想了很久，它也只点这一次。

HoverTap is a Windows dwell clicker. Rest the pointer on a target for about half a second and it clicks once. Take as long as you like to think. It won’t click again until you move away.

> **[下载 Windows 免安装版 · Download for Windows](https://github.com/luyeh/HoverTap/releases/download/v0.3.0-preview/HoverTap-0.3.0-Windows.zip)**　·　[完整源码 · Full source](https://github.com/luyeh/HoverTap/releases/download/v0.3.0-preview/HoverTap-0.3.0-full-source.zip)  
> 解压后运行 `HoverTap.exe`，默认只预演。首次使用建议先打开 `practice.html`。  
> Extract the ZIP and launch `HoverTap.exe`. Preview is on by default. Try `practice.html` first.

## 期末补网课，先累的是食指 · How it started

说来有点不好意思，HoverTap 的起因是我在期末补网课，抄答案抄累了。

A slightly embarrassing confession. I made HoverTap because I got tired of copying answers while catching up on an online course at the end of the semester.

我把两个窗口并排放着，右边看答案，左边点选项、点提交、点下一题。然后回到右边，点一下「下一题」。

I had two windows side by side. Check the answer on the right, pick it on the left, click Submit, click Next. Then back to the right to click Next over there, too.

一道题也就点这么几下。问题是，期末攒下来的题实在太多了。点到后来，我连按一下左键都嫌累。

A few clicks per question sounded like nothing. Then I saw how many questions I’d left until the end of the semester. Eventually, even pressing the mouse button felt like a chore.

一开始我想，弄个连点器不就行了？结果第一版做出来，鼠标倒是能自己点了，可它只会点我提前记好的几个位置。下一题换个选项，我还得重新教它一遍。

My first thought was to make an auto-clicker. It worked, as long as the next answer happened to be in exactly the same spot. Otherwise, I had to teach it where to click all over again.

**我自己挪鼠标就行啊。挪到哪儿，停一下，能不能帮我点一下？**

**I’m happy to move the mouse myself. Could it just click once wherever I stop?**

这就是 HoverTap。至于为什么停着只点一次？因为「提交」和「下一题」偏偏长在同一个地方。

That’s HoverTap. Why just one click? Because Submit and Next happened to be in exactly the same spot.

## 先看一眼，再决定要不要点 · Try it without clicking

| 看到什么 · What you see | 会发生什么 · What happens |
| --- | --- |
| 🟡 金色圆环 · Gold ring | 默认预演，只看倒计时，鼠标不会点击。<br>Preview is on by default. Watch the countdown without sending a click. |
| 🟢 青绿色圆环 · Teal ring | 停稳后单击一次。倒计时结束前移开，就能取消这一次。<br>Stay still for one click. Move away before the ring fills to cancel. |
| ⏸ 停在原地 · Staying put | 点击后需移动至少 15 像素，才能触发下一次。<br>Move at least 15 pixels after a click to arm the next one. |

## 给自己一分钟 · A one-minute test

1. **先试手点。** 解压 Windows 包，打开 `practice.html`，从中间开始点完 12 个目标，再选“悬停练习”。  
   **Try it by hand.** Extract the ZIP, open `practice.html` and follow the 12 targets from the center. Choose the second practice mode.
2. **先看金色圆环。** 打开 `HoverTap.exe`，指向练习窗口按 F6，按 F8 启动，再移到目标上。  
   **Watch the gold ring.** Run `HoverTap.exe`, point at the practice window, press F6, then F8. Move to a target.
3. **准备好了再点。** 按 F8 暂停，取消勾选“预演模式”，再按 F8。默认等待 550 毫秒。  
   **Go live when ready.** Press F8 to pause, clear the preview checkbox and press F8 again. The default delay is 550 ms.

两轮下来，除了看耗时和误点次数，也留意一下自己的手。慢了几秒，但做完一轮更舒服，对我来说也算赢。

Compare time and misses, then notice how your hand feels. If a round takes a few seconds longer but feels easier, I’d still call that a win.

## 顺手的几个键 · Shortcuts

| 快捷键 · Key | 中文 | English |
| --- | --- | --- |
| <kbd>F6</kbd> / <kbd>F7</kbd> | 暂停时绑定第一个、第二个窗口，只绑一个也行 | Bind one or two windows while paused |
| <kbd>F8</kbd> | 启动或暂停，保留绑定 | Start or pause without losing bindings |
| <kbd>F9</kbd> | 停止，清空窗口和区域 | Stop and clear bindings and area |
| <kbd>Shift</kbd> + <kbd>F6</kbd> / <kbd>F7</kbd> | 暂停时依次标出左上角和右下角，两次都按住 Shift | Hold Shift for both keys to mark the top-left and bottom-right corners while paused |
| <kbd>Ctrl</kbd> | 按住临时避开点击，松开后移动 15 像素 | Hold to suppress clicks, then move 15 pixels after release |

> [!IMPORTANT]
> **留一块不会点到的地方。** 比如筛照片时，只框住评分按钮，把“删除”留在外面。范围固定在屏幕上，不会跟着窗口移动。滚动、切换标签或挪动窗口前，先按 F8。  
> **Leave a safe space.** When sorting photos, frame the rating controls and leave Delete outside. The rectangle stays fixed on screen. Pause with F8 before scrolling, switching tabs or rearranging windows.

## 小字也值得读 · A few honest limits

界面目前是中文，程序尚未签名。它只知道指针停在哪里，读不懂按钮的意思。部分窗口第一次点击只会获得焦点，多屏混合缩放还需要更多实测。

The interface is currently in Chinese and the build is unsigned. HoverTap knows where you pause, not what a button means. Some apps use the first click to take focus. Mixed-DPI setups still need more testing.

程序离线运行，不收集使用统计。只有等待时间会保存到本机。窗口标题显示在面板上，发截图前记得遮住私人信息。

The app works offline, collects no analytics and saves only the delay locally. Window titles appear in the panel, so please redact private details before sharing screenshots.

---

### 有哪一下，你也想省掉？ · Which click would you skip?

如果你愿意，来 [Issues](https://github.com/luyeh/HoverTap/issues) 留一句话就好。比如“我在给照片打星，想停下来看一眼的时候，它却提前点了”。这样的细节能帮我决定下一版先改哪里。

A single sentence in [Issues](https://github.com/luyeh/HoverTap/issues) is enough. Something like “I was rating photos and it clicked while I was still deciding” tells me exactly where to start improving it.

谢谢你愿意试试这个从一道选择题开始的小工具。  
*Thanks for giving this little project a try. It all started with a multiple-choice question.*

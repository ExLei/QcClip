# GPUI 拖拽与命中框

本仓库用 gpui-ce（`Cargo.toml` 里 pin 了 rev）。下面三条坑的现象离真因都很远。

## 1. `hitbox.is_hovered()` 会被前方的 `occlude` 截断

`is_hovered` 等价于 `hit_test().iter_hovered().contains(id)`：从最前面的命中框往后走，遇到 `HitboxBehavior::BlockMouse`（`.occlude()`）就停。子元素带 `occlude`，它的**祖先**同样算「未悬停」。

现象：同一个判定在文本条目上成立、在图片条目上不成立；拿命中框判「松手是否在窗口内」会得到 false。

做法：用几何判定（指针 vs 视口、行矩形），不做命中框判定。

## 2. 任意窗口的一次 `MouseUp` 都会清掉全局 `cx.active_drag`

`Window::dispatch_mouse_event` 派发结束后对 MouseUp 无条件 `cx.active_drag = None`。应用有多个窗口（主窗、通知、预览、无障碍）时，别处先收到的那次抬键就会让拖拽消失。

现象：drop 监听器全部静默返回，`on_mouse_up` 里 `cx.has_active_drag()` 已经是 false。

做法：提交逻辑用列表自己的状态（源 id + 已解析落点），不依赖 `active_drag` 是否还在。

## 3. 渲染借用期内 `Entity::update` 必然失败

pre-paint / paint 阶段窗口已经借出实体，`WeakEntity::update` 返回错误。用 `let _ =` 吞掉它，等于那段代码从来没执行。

现象：状态一直是默认值，日志里什么都没有。

做法：几何这类每帧数据写在 `Rc<RefCell<…>>` 上，或者在输入事件里算。

## 合成鼠标不是验证手段

`SetCursorPos` 对 GPUI 不可见（它走 raw input）。短距离合成拖拽常常连 `on_drag` 都不触发，长距离（0.5 s、20+ 个点）才稳定，用它验证等于掷硬币。

验证走 `docs/agents/ui-input-tests.md`；手感确认再交给人工。

# UI 输入测试

改拖拽、点击、落点这类视图行为时，用 `gpui::test` + `simulate_mouse_*` 验证。

## 骨架

```rust
#[gpui::test]
fn <行为>_<条件>_<期望>(cx: &mut gpui::TestAppContext) {
    let fixture = Fixture::new(cx);            // 临时数据库 + 真实 MainWindow
    let window = fixture.open_window(cx);       // 真渲染
    let [history, _favorites] = fixture.panes(cx);
    let mut visual = gpui::VisualTestContext::from_window(window, cx);

    // 按下并越过拖拽阈值：这一步之后才有 active_drag
    visual.simulate_mouse_down(start, gpui::MouseButton::Left, Modifiers::default());
    visual.simulate_mouse_move(
        start + gpui::point(px(8.0), px(0.0)),
        Some(gpui::MouseButton::Left),
        Modifiers::default(),
    );
    assert!(cx.update(|cx| cx.has_active_drag()));

    visual.simulate_mouse_up(release, gpui::MouseButton::Left, Modifiers::default());
    cx.run_until_parked();
}
```

## 一次算通过要断言三层

1. **内存顺序**：`pane.list_order_ids`
2. **拖拽状态收干净**：`pane.list_drop_target.is_none()`、`!pane.is_list_drag_source(id)`、`!cx.has_active_drag()`
3. **数据库真的写了**：`fixture.history.query(&HistoryQuery::default())` 的顺序

漏掉第 3 层，就会放过「界面看着排了、库里没写」这一类。

## 每个改动分支配一条用例

`cargo test` 绿只说明已有分支没退化。改动涉及的新分支各写一条：

- 平台先收掉拖拽：`visual.update(|window, cx| { cx.stop_active_drag(window); })` 之后再松手，仍要提交
- 松手位置不在行上：行间隙、行边缘、工具栏、标题栏
- 快速拖拽：按下后只发一次 `simulate_mouse_move` 就松手

## 现成例子

`src/windows/main/state/split/tests.rs`：

- `releasing_clipboard_drag_outside_or_with_another_button_restores_order`
- `releasing_clipboard_drag_on_the_split_divider_commits_the_source_pane`
- `releasing_clipboard_drag_after_the_platform_dropped_it_still_commits`
- 辅助：`begin_clipboard_drag_preview`

## 合成鼠标只作手感确认

验证拖拽用 `gpui::test`；`windows_computer_use` 的合成拖拽对这个应用不可靠，原因见 `docs/gpui-drag-and-drop.md`。

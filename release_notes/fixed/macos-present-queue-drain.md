gpui_platform_macos: On macOS 14 and later, a window that redraws continuously
no longer blocks the main thread in `nextDrawable` for most of every frame once
its present queue fills up, and its frames reach the screen a refresh sooner.
When a frame waits too long for a drawable, the next display-link tick draws
nothing, so the queue drains. Ticks aren't skipped when the GPU can't keep up
with the display.

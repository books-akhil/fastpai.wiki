- Logging is to see what happened in the request. It makes easy to debug.
- Too many logs may leave budget. If you log too much, reduce readability of code.
- Balance is what you need.
- Setup alerts and dashboards, when a certain logs happen.

There is `Logger` to which one or more `Handler` is connected. Each `Handler` is connected to one `Formatter`.

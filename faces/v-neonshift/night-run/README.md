# Night Run

A free two-page Omalauncher face. Your remaining Codex limits set the speed and traffic density on a six-lane neon highway. When a limit runs out, the car pulls over with its hazards on. The second page compares recent five-hour and weekly windows. Switch periods by tapping the tabs.

## Local data

Requires OWL 21, Bash and Python. Use Codex CLI locally to populate usage. The preview uses fictional numbers. Without compatible Codex logs the live face waits for data.

Every 30 seconds the face checks local Codex sessions and archived sessions for token_count events. It uses usage totals and reset timestamps. Token counts include cached input and may differ from account billing. The face makes no network requests and stores no chat text or credentials. A private local cache in ~/.local/state/omalauncher/night-run-v1.json keeps per-file progress, log filenames and usage totals. Both pages share it. After uninstalling, you can remove that file and night-run-v1.lock to clear local history.

## Русский

Бесплатный заезд и журнал расхода Codex. Чем меньше остаток лимита, тем плотнее поток. При исчерпании лимита машина останавливается на обочине. Вторая страница показывает историю за пятичасовые и недельные периоды. Для работы нужны локальные журналы Codex CLI. В статистику входят кешированные токены. Данные остаются на устройстве. На превью приведены вымышленные значения.

## License

MIT License

Copyright (c) 2026 v-neonshift

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

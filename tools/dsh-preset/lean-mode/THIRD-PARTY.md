# Third-party notices

## DeepSeek Harness — MIT, Copyright (c) 2026 DeepSeek

`cordis.patch.yml` **restates the plugin composition of the shipped `standard` agent preset**
from DeepSeek Harness, so that "Lean mode" is a full, mountable preset rather than a
hand-written list. That composition is used under the MIT License; the full text is
reproduced below.

**What was changed:**

- the declaration's Loader row id (`preset-standard` → `preset-lean`) and its `config.id` (`standard` → `lean`);
- a `name` and `description` were added, and `order` changed from 1 to 8;
- everything under `config.plugins` is the shipped list, unmodified.

Nothing else in this repository is derived from DeepSeek Harness:

- `index.mjs` is original work. It calls documented Harness APIs
  (`ctx.on('system-prompt/assemble')`, `ctx.get('agentPresets')`) but contains no Harness source.
- The measurements in the READMEs are the author's own.

## No endorsement

This is an independent plugin. It is **not** published by, affiliated with, or endorsed by
DeepSeek.

## MIT License text (DeepSeek Harness composition)

```text
MIT License

Copyright (c) 2026 DeepSeek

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
```

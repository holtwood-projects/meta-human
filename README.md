**English** | [中文](#chinese)

<a id="top"></a>

# MetaHuman Engine

A browser-based 3D digital-human demo. It combines speech input, speech playback, streaming chat, facial expression, and body motion in one page. The built-in avatar and local mock replies let you try it without an API key.

[Live demo](https://holtwood-projects.github.io/meta-human/#/app)

![MetaHuman chat interface](docs/screenshots/viewer-chat.png)

## What it does

- Runs a procedural 3D avatar in the browser, with support for importing GLB/GLTF models.
- Replies token by token over SSE, with a typewriter-style display.
- Moves the mouth while speech is playing and links simple expressions or motions to the conversation.
- Uses the Web Speech API for microphone input and speech output; rate, pitch, and volume are adjustable.
- Includes several preset personas.
- Falls back to local mock replies when the backend is unavailable.

## Run it

Requires Node.js 22 or newer.

```bash
git clone https://github.com/holtwood-projects/meta-human.git
cd meta-human
npm install
npm run dev
```

Open `http://localhost:5173/#/app`. Drag to rotate the view, scroll to zoom, and press `R` to reset the camera.

## Connect a real backend

The frontend uses mock replies by default. A small FastAPI reference backend is included in `examples/backend-python/`:

```bash
cd examples/backend-python
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # add OPENAI_API_KEY, or leave it empty for mock mode
uvicorn app.main:app --reload --port 8000
```

Then open the `config` tab in the settings panel and enter `http://localhost:8000`, or set `VITE_API_BASE_URL=http://localhost:8000` in the frontend `.env` file.

## Development

```bash
npm run dev          # development server
npm run typecheck    # TypeScript checks
npm run lint         # ESLint
npm run test:run     # unit tests
npm run build        # production build
```

The main stack is React 19, TypeScript, Vite, Three.js / React Three Fiber, Zustand, and Tailwind CSS. Architecture notes are in [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# MetaHuman Engine

一个在浏览器里运行的 3D 数字人示例，把语音输入、语音播放、流式对话、表情和动作放在同一个页面里。项目自带程序化头像和本地模拟回复，不配置 API Key 也能直接体验。

[在线体验](https://holtwood-projects.github.io/meta-human/#/app)

![MetaHuman 对话界面](docs/screenshots/viewer-chat.png)

## 能做什么

- 在浏览器中渲染程序化 3D 头像，也可以导入自己的 GLB/GLTF 模型。
- 通过 SSE 逐字返回回复，界面有打字机效果。
- 播放语音时同步驱动嘴部动作，并根据对话联动简单表情和肢体动作。
- 使用 Web Speech API 做麦克风输入和语音播报，语速、音调、音量都可以调。
- 内置几种人物设定。
- 后端不可用时自动退回本地模拟回复，基本交互不会中断。

## 运行

需要 Node.js 22 或更高版本。

```bash
git clone https://github.com/holtwood-projects/meta-human.git
cd meta-human
npm install
npm run dev
```

打开 `http://localhost:5173/#/app`。鼠标拖拽旋转视角，滚轮缩放，按 `R` 重置相机。

## 接入真实后端

前端默认使用本地模拟回复。仓库在 `examples/backend-python/` 里提供了一个 FastAPI 参考后端：

```bash
cd examples/backend-python
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # 填入 OPENAI_API_KEY；留空则继续用 Mock
uvicorn app.main:app --reload --port 8000
```

然后打开右上角设置面板的 `config` 标签，填入 `http://localhost:8000`；也可以在前端 `.env` 中设置 `VITE_API_BASE_URL=http://localhost:8000`。

## 开发

```bash
npm run dev          # 开发服务器
npm run typecheck    # TypeScript 类型检查
npm run lint         # ESLint
npm run test:run     # 单元测试
npm run build        # 生产构建
```

主要技术栈是 React 19、TypeScript、Vite、Three.js / React Three Fiber、Zustand 和 Tailwind CSS。架构说明见 [AGENTS.md](AGENTS.md)。

## 许可证

[MIT](LICENSE)

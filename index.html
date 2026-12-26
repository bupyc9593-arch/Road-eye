<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Road Eye — живое описание дороги</title>
  <style>
    :root { color-scheme: dark; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; padding: 16px; background: #111; color: #f3f4f6; max-width: 720px; margin-inline: auto; }
    video { width: 100%; border-radius: 12px; background: #000; aspect-ratio: 4 / 3; object-fit: cover; }
    .panel { display: grid; gap: 10px; margin-top: 14px; }
    label { display: grid; gap: 4px; font-size: 14px; color: #d1d5db; }
    input, textarea, button, select { font: inherit; padding: 10px; border-radius: 8px; border: 1px solid #374151; background: #1f2937; color: #fff; }
    .row { display: flex; gap: 10px; align-items: center; }
    .row > * { flex: 1; }
    .checkbox-label { display: flex; align-items: center; gap: 8px; }
    button { cursor: pointer; font-weight: 600; border: none; }
    #startBtn { background: #16a34a; }
    #stopBtn { background: #dc2626; }
    #snapBtn { background: #2563eb; }
    #testBtn { background: #7c3aed; }
    button:disabled { opacity: 0.5; cursor: not-allowed; }
    #status { font-size: 13px; color: #9ca3af; margin-top: 8px; min-height: 1.2em; }
    #output { margin-top: 12px; padding: 14px; border-radius: 10px; background: #1f2937; min-height: 72px; line-height: 1.5; white-space: pre-wrap; }
    #warn { margin-top: 8px; font-size: 13px; color: #fbbf24; min-height: 1.2em; white-space: pre-wrap; }
    .hint { font-size: 12px; color: #6b7280; }
    #diag { margin-top: 10px; padding: 10px; border-radius: 8px; background: #0f172a; font-size: 12px; color: #93c5fd; white-space: pre-wrap; display: none; }
  </style>
</head>
<body>
  <video id="video" autoplay playsinline muted></video>
  <canvas id="canvas" hidden></canvas>

  <div id="status">Статус: ожидание</div>
  <div id="warn"></div>
  <div id="output">Здесь появится описание дороги.</div>
  <div id="diag"></div>

  <div class="panel">
    <div class="row">
      <button id="startBtn" type="button">Старт</button>
      <button id="stopBtn" type="button" disabled>Стоп</button>
      <button id="snapBtn" type="button" disabled>Снимок</button>
    </div>
    <div class="row">
      <button id="testBtn" type="button">Проверить соединение</button>
    </div>

    <label>
      Провайдер
      <select id="provider">
        <option value="local-proxy">Локальный прокси (рекомендуется)</option>
        <option value="gemini-native">Gemini (нативный API, ?key=)</option>
        <option value="gemini-openai">Gemini через OpenAI-совместимый endpoint</option>
        <option value="openrouter">OpenRouter</option>
        <option value="openai">OpenAI</option>
        <option value="custom">Другой endpoint</option>
      </select>
    </label>

    <label>
      API Endpoint
      <input id="endpoint" type="url" value="http://localhost:8787/gemini" />
    </label>

    <label>
      API Key (для прокси можно оставить пустым)
      <input id="apiKey" type="password" placeholder="AQ... или AIza..." autocomplete="off" />
    </label>

    <div class="row">
      <label>
        Модель
        <input id="model" type="text" value="gemini-2.0-flash" />
      </label>
      <label>
        Интервал (сек)
        <input id="intervalSec" type="number" min="3" max="60" value="6" />
      </label>
    </div>

    <label>
      Промпт
      <textarea id="prompt" rows="4">Ты — помощник водителя. Кратко, в 1–2 предложениях опиши, что происходит на дороге впереди: пешеходы, транспорт, светофоры, препятствия. Если видишь опасность — скажи об этом первым. Не давай команд по рулю и тормозам, только описание.</textarea>
    </label>

    <label class="checkbox-label">
      <input id="speakEnabled" type="checkbox" checked />
      Озвучивать описания
    </label>

    <div class="hint">
      Для локального прокси сначала запустите в терминале:<br/>
      <code>npx p5-llm-proxy --key ВАШ_КЛЮЧ</code><br/>
      Затем откройте эту страницу через http://localhost или HTTPS.
    </div>
  </div>

  <script>
    const elements = {
      video: document.getElementById("video"),
      canvas: document.getElementById("canvas"),
      status: document.getElementById("status"),
      warn: document.getElementById("warn"),
      output: document.getElementById("output"),
      diag: document.getElementById("diag"),
      startBtn: document.getElementById("startBtn"),
      stopBtn: document.getElementById("stopBtn"),
      snapBtn: document.getElementById("snapBtn"),
      testBtn: document.getElementById("testBtn"),
      provider: document.getElementById("provider"),
      endpoint: document.getElementById("endpoint"),
      apiKey: document.getElementById("apiKey"),
      model: document.getElementById("model"),
      intervalSec: document.getElementById("intervalSec"),
      prompt: document.getElementById("prompt"),
      speakEnabled: document.getElementById("speakEnabled"),
    };

    const state = {
      stream: null,
      running: false,
      timerId: null,
      abortController: null,
      speaking: false,
      speakQueue: [],
    };

    elements.provider.addEventListener("change", () => {
      const p = elements.provider.value;
      if (p === "local-proxy") {
        elements.endpoint.value = "http://localhost:8787/gemini";
        elements.model.value = "gemini-2.0-flash";
      } else if (p === "gemini-native") {
        elements.endpoint.value = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent";
        elements.model.value = "gemini-2.0-flash";
      } else if (p === "gemini-openai") {
        elements.endpoint.value = "https://generativelanguage.googleapis.com/v1beta/openai/chat/completions";
        elements.model.value = "gemini-2.0-flash";
      } else if (p === "openrouter") {
        elements.endpoint.value = "https://openrouter.ai/api/v1/chat/completions";
        elements.model.value = "google/gemini-2.0-flash-001";
      } else if (p === "openai") {
        elements.endpoint.value = "https://api.openai.com/v1/chat/completions";
        elements.model.value = "gpt-4o-mini";
      }
    });

    function setStatus(m) { elements.status.textContent = `Статус: ${m}`; }
    function setWarn(m) { elements.warn.textContent = m || ""; }
    function showDiag(m) { elements.diag.style.display = "block"; elements.diag.textContent = m; }
    function hideDiag() { elements.diag.style.display = "none"; elements.diag.textContent = ""; }
    function setRunningUI(isRunning) {
      elements.startBtn.disabled = isRunning;
      elements.stopBtn.disabled = !isRunning;
      elements.snapBtn.disabled = !isRunning;
    }

    function readConfig() {
      const provider = elements.provider.value;
      const endpoint = elements.endpoint.value.trim();
      const apiKey = elements.apiKey.value.trim();
      const model = elements.model.value.trim();
      const prompt = elements.prompt.value.trim();
      const intervalSec = Number(elements.intervalSec.value);

      if (!endpoint) throw new Error("Нужен API Endpoint.");
      if (provider !== "local-proxy" && !apiKey) throw new Error("Нужен API Key.");
      if (!model) throw new Error("Нужно имя модели.");
      if (!Number.isFinite(intervalSec) || intervalSec < 3) throw new Error("Интервал — не меньше 3 секунд.");

      return { provider, endpoint, apiKey, model,
        prompt: prompt || "Опиши, что происходит на дороге.",
        intervalMs: intervalSec * 1000, speak: elements.speakEnabled.checked };
    }

    async function startCamera() {
      if (!navigator.mediaDevices?.getUserMedia) throw new Error("Камера недоступна. Откройте по HTTPS или localhost.");
      const stream = await navigator.mediaDevices.getUserMedia({
        video: { facingMode: { ideal: "environment" }, width: { ideal: 1280 }, height: { ideal: 720 } },
        audio: false,
      });
      elements.video.srcObject = stream;
      await elements.video.play();
      return stream;
    }

    function stopCamera() {
      if (!state.stream) return;
      for (const t of state.stream.getTracks()) t.stop();
      elements.video.srcObject = null;
      state.stream = null;
    }

    function captureFrameDataUrl(maxWidth = 640, quality = 0.7) {
      const { video, canvas } = elements;
      if (!video.videoWidth) throw new Error("Кадр камеры ещё не готов.");
      const scale = Math.min(1, maxWidth / video.videoWidth);
      canvas.width = Math.round(video.videoWidth * scale);
      canvas.height = Math.round(video.videoHeight * scale);
      const ctx = canvas.getContext("2d");
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
      return canvas.toDataURL("image/jpeg", quality);
    }

    function base64ToInlineData(dataUrl) {
      const parts = dataUrl.split(",");
      const mime = parts[0].match(/data:(.*?);base64/)[1];
      return { mime_type: mime, data: parts[1] };
    }

    async function describeLocalProxy(imageDataUrl, config, signal) {
      const response = await fetch(config.endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: config.model,
          prompt: config.prompt,
          image: imageDataUrl,
        }),
        signal,
      });

      if (!response.ok) {
        const t = await response.text().catch(() => "");
        throw new Error(`Proxy ${response.status}: ${t || response.statusText}`);
      }

      const data = await response.json();
      const text = data?.text || data?.description || data?.choices?.[0]?.message?.content?.trim();
      if (!text) throw new Error("Прокси вернул пустое описание.");
      return text;
    }

    async function describeGeminiNative(imageDataUrl, config, signal) {
      const url = `${config.endpoint}?key=${encodeURIComponent(config.apiKey)}`;
      const inline = base64ToInlineData(imageDataUrl);
      const body = {
        contents: [{ role: "user", parts: [{ text: config.prompt }, { inline_data: inline }] }],
        generationConfig: { maxOutputTokens: 150 },
      };
      const response = await fetch(url, {
        method: "POST", headers: { "Content-Type": "application/json" },
        body: JSON.stringify(body), signal,
      });
      if (!response.ok) {
        const t = await response.text().catch(() => "");
        throw new Error(`Gemini ${response.status}: ${t || response.statusText}`);
      }
      const data = await response.json();
      const text = data?.candidates?.[0]?.content?.parts?.map(p => p.text).join(" ").trim();
      if (!text) throw new Error("Gemini вернул пустое описание.");
      return text;
    }

    async function describeOpenAICompatible(imageDataUrl, config, signal) {
      const response = await fetch(config.endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${config.apiKey}` },
        body: JSON.stringify({
          model: config.model,
          max_tokens: 150,
          messages: [{ role: "user", content: [
            { type: "text", text: config.prompt },
            { type: "image_url", image_url: { url: imageDataUrl } },
          ]}],
        }),
        signal,
      });
      if (!response.ok) {
        const t = await response.text().catch(() => "");
        throw new Error(`API ${response.status}: ${t || response.statusText}`);
      }
      const data = await response.json();
      const text = data?.choices?.[0]?.message?.content?.trim();
      if (!text) throw new Error("API вернул пустое описание.");
      return text;
    }

    async function describeFrame(imageDataUrl, config, signal) {
      if (config.provider === "local-proxy") return describeLocalProxy(imageDataUrl, config, signal);
      if (config.provider === "gemini-native") return describeGeminiNative(imageDataUrl, config, signal);
      return describeOpenAICompatible(imageDataUrl, config, signal);
    }

    function speakText(text) {
      if (!("speechSynthesis" in window)) return;
      state.speakQueue.push(text);
      if (!state.speaking) { state.speaking = true; playNextSpeech(); }
    }
    function playNextSpeech() {
      const next = state.speakQueue.shift();
      if (!next) { state.speaking = false; return; }
      const u = new SpeechSynthesisUtterance(next);
      u.lang = "ru-RU";
      u.onend = () => playNextSpeech();
      u.onerror = () => playNextSpeech();
      window.speechSynthesis.speak(u);
    }
    function clearSpeech() {
      state.speakQueue = []; state.speaking = false;
      if ("speechSynthesis" in window) window.speechSynthesis.cancel();
    }

    function scheduleNextCycle(delayMs) {
      if (!state.running) return;
      state.timerId = window.setTimeout(runAnalysisCycle, delayMs);
    }

    async function runAnalysisCycle() {
      if (!state.running) return;
      let config;
      try { config = readConfig(); }
      catch (err) { setStatus(`Ошибка конфигурации: ${err.message}`); stopSession(); return; }

      state.abortController = new AbortController();
      try {
        setStatus("Захват и анализ кадра...");
        const frame = captureFrameDataUrl();
        const description = await describeFrame(frame, config, state.abortController.signal);
        elements.output.textContent = description;
        setWarn(""); hideDiag();
        setStatus(`Обновлено в ${new Date().toLocaleTimeString()}`);
        if (config.speak) speakText(description);
      } catch (err) {
        if (err.name === "AbortError") return;
        setStatus(`Ошибка: ${err.message}`);
        showDiag([
          `Провайдер: ${config.provider}`,
          `Endpoint: ${config.endpoint}`,
          `Ошибка: ${err.message}`,
          location.protocol === "file:" ? "⚠ file:// — fetch может блокироваться. Откройте через localhost." : "",
          "Если в консоли F12 CORS / net::ERR — это блокировка сети или CORS.",
        ].filter(Boolean).join("\n"));
      } finally {
        state.abortController = null;
        scheduleNextCycle(config.intervalMs);
      }
    }

    async function testConnection() {
      let config;
      try { config = readConfig(); }
      catch (err) { setStatus(`Ошибка конфигурации: ${err.message}`); return; }

      setStatus("Проверка соединения...");
      hideDiag();
      try {
        const frame = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+/p9sAAAAASUVORK5CYII=";
        const text = await describeFrame(frame, config, undefined);
        setStatus("Соединение OK");
        elements.output.textContent = `Тест: ${text}`;
      } catch (err) {
        setStatus(`Ошибка соединения: ${err.message}`);
        showDiag([
          `Провайдер: ${config.provider}`,
          `Endpoint: ${config.endpoint}`,
          `Ошибка: ${err.message}`,
          location.protocol === "file:" ? "⚠ file:// — fetch может блокироваться." : "",
        ].filter(Boolean).join("\n"));
      }
    }

    async function startSession() {
      try {
        readConfig();
        setRunningUI(true);
        setStatus("Запрос доступа к камере...");
        state.stream = await startCamera();
        state.running = true;
        await runAnalysisCycle();
      } catch (err) {
        setStatus(`Не удалось запустить: ${err.message}`);
        stopSession();
      }
    }

    function stopSession() {
      state.running = false;
      if (state.timerId !== null) { clearTimeout(state.timerId); state.timerId = null; }
      if (state.abortController) { state.abortController.abort(); state.abortController = null; }
      clearSpeech();
      stopCamera();
      setRunningUI(false);
      if (!elements.status.textContent.startsWith("Статус: Ошибка") &&
          !elements.status.textContent.startsWith("Статус: Не удалось")) {
        setStatus("Остановлено");
      }
    }

    elements.startBtn.addEventListener("click", startSession);
    elements.stopBtn.addEventListener("click", stopSession);
    elements.testBtn.addEventListener("click", testConnection);
    elements.snapBtn.addEventListener("click", () => {
      try {
        const dataUrl = captureFrameDataUrl(1280, 0.9);
        const a = document.createElement("a");
        a.href = dataUrl;
        a.download = `road-eye-${Date.now()}.jpg`;
        a.click();
      } catch (err) { setStatus(`Снимок не удался: ${err.message}`); }
    });
    window.addEventListener("beforeunload", stopSession);
  </script>
</body>
</html>

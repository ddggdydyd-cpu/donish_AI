{
  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "engines": {
    "node": ">=22.18.0"
  },
  "scripts": {
    "dev": "tsx server.ts",
    "build": "node scripts/generate-icons.mjs && vite build",
    "start": "node server.ts",
    "preview": "vite preview",
    "clean": "rm -rf dist server.js",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^3.6.1",
    "@tailwindcss/vite": "^4.3.3",
    "@vitejs/plugin-react": "^6.1.1",
    "dotenv": "^17.2.3",
    "express": "^4.21.2",
    "highlight.js": "^11.12.0",
    "lucide-react": "^0.546.0",
    "motion": "^12.23.24",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "react-markdown": "^10.1.0",
    "remark-gfm": "^4.0.1",
    "vite": "^8.3.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/node": "^22.14.0",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.25.0",
    "tailwindcss": "^4.3.3",
    "tsx": "^4.21.0",
    "typescript": "^7.0.2",
    "vite-plugin-pwa": "^2.0.0"
  }
}22node_modules/
build/
dist/
coverage/
.DS_Store
*.log
.env*
!.env.example# GEMINI_API_KEY: Required for Gemini AI API calls.
# AI Studio automatically injects this at runtime from user secrets.
# Users configure this via the Secrets panel in the AI Studio UI.
GEMINI_API_KEY="MY_GEMINI_API_KEY"

# APP_URL: The URL where this applet is hosted.
# AI Studio automatically injects this at runtime with the Cloud Run service URL.
# Used for self-referential links, OAuth callbacks, and API endpoints.
APP_URL="MY_APP_URL"services:
  - type: web
    name: donish-ai-pwa
    runtime: node
    plan: free
    buildCommand: npm install --include=dev && npm run build
    startCommand: npm start
    healthCheckPath: /api/health
    envVars:
      - key: NODE_ENV
        value: production
      - key: GEMINI_API_KEY
        sync: false{
  "name": "Дониш AI — Ёвари Ҳушманд",
  "description": "Ёвари ҳушманди тоҷикӣ бо Gemini API барои муошират, тарҷума, омӯзиш ва навиштани код.",
  "requestFramePermissions": [],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
}{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "types": ["vite/client", "vite-plugin-pwa/client"],
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": [
        "./*"
      ]
    },
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "exclude": ["dist"]
}import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import fs from 'fs';
import path from 'path';
import {defineConfig} from 'vite';
import {VitePWA} from 'vite-plugin-pwa';

export default defineConfig(() => {
  return {
    plugins: [
      react(),
      tailwindcss(),
      VitePWA({
        registerType: 'autoUpdate',
        manifestFilename: 'manifest.json',
        includeAssets: [
          'icon.svg',
          'apple-touch-icon.png',
          'pwa-192x192.png',
          'pwa-512x512.png',
          'pwa-maskable-512x512.png',
        ],
        manifest: {
          id: '/',
          name: 'Дониш AI — Ёвари Ҳушманд',
          short_name: 'Дониш AI',
          description:
            'Ёвари ҳушманди тоҷикӣ бо Gemini API барои муошират, тарҷума, омӯзиш ва навиштани код.',
          theme_color: '#080C18',
          background_color: '#080C18',
          display: 'standalone',
          orientation: 'portrait-primary',
          lang: 'tg',
          start_url: '/',
          scope: '/',
          icons: [
            {
              src: '/pwa-192x192.png',
              sizes: '192x192',
              type: 'image/png',
              purpose: 'any',
            },
            {
              src: '/pwa-512x512.png',
              sizes: '512x512',
              type: 'image/png',
              purpose: 'any',
            },
            {
              src: '/pwa-maskable-512x512.png',
              sizes: '512x512',
              type: 'image/png',
              purpose: 'maskable',
            },
          ],
        },
        workbox: {
          globPatterns: ['**/*.{js,css,html,ico,png,svg,woff,woff2}'],
          maximumFileSizeToCacheInBytes: 4 * 1024 * 1024,
          navigateFallbackDenylist: [/^\/api\//],
          runtimeCaching: [
            {
              urlPattern: /^https:\/\/fonts\.googleapis\.com\/.*/i,
              handler: 'CacheFirst',
              options: {
                cacheName: 'google-fonts-cache',
                expiration: {
                  maxEntries: 10,
                  maxAgeSeconds: 60 * 60 * 24 * 365,
                },
                cacheableResponse: {
                  statuses: [0, 200],
                },
              },
            },
            {
              urlPattern: /^https:\/\/fonts\.gstatic\.com\/.*/i,
              handler: 'CacheFirst',
              options: {
                cacheName: 'gstatic-fonts-cache',
                expiration: {
                  maxEntries: 10,
                  maxAgeSeconds: 60 * 60 * 24 * 365,
                },
                cacheableResponse: {
                  statuses: [0, 200],
                },
              },
            },
          ],
        },
        devOptions: {
          enabled: true,
          type: 'module',
        },
      }),
      // Copies src/assets into dist/ so root-relative URLs like
      // "/src/assets/images/..." (e.g. generate_image output) still resolve
      // in production builds. Do not remove.
      {
        name: 'copy-unbundled-src-assets',
        apply: 'build',
        closeBundle(error?: Error): void {
          if (error) {
            return;
          }
          const distDir = path.resolve(__dirname, 'dist');
          const srcAssets = path.resolve(__dirname, 'src/assets');
          const distAssets = path.resolve(distDir, 'src/assets');
          if (fs.existsSync(distDir) && fs.existsSync(srcAssets)) {
            fs.cpSync(srcAssets, distAssets, {recursive: true, force: true});
          }
        },
      },
    ],
    resolve: {
      alias: {
        '@': path.resolve(__dirname, '.'),
      },
    },
    server: {
      // HMR is disabled in AI Studio via DISABLE_HMR env var.
      // Do not modify—file watching is disabled to prevent flickering during agent edits.
      hmr: process.env.DISABLE_HMR !== 'true',
      // Disable file watching when DISABLE_HMR is true to save CPU during agent edits.
      watch: process.env.DISABLE_HMR === 'true' ? null : {},
    },
  };
});<!doctype html>
<html lang="tg" class="dark">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
    <title>Дониш AI — Ёвари Ҳушманд</title>
    <meta name="description" content="Ёвари ҳушманди тоҷикӣ бо Gemini API барои муошират, тарҷума, омӯзиш ва навиштани код." />
    <meta name="theme-color" content="#080C18" />
    <meta name="mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
    <meta name="apple-mobile-web-app-title" content="Дониш AI" />
    <link rel="icon" type="image/svg+xml" href="/icon.svg" />
    <link rel="apple-touch-icon" href="/apple-touch-icon.png" />
    <meta property="og:title" content="Дониш AI — Ёвари Ҳушманд" />
    <meta property="og:description" content="Ёвари ҳушманди тоҷикӣ бо Gemini API барои муошират, тарҷума, омӯзиш ва навиштани код." />
    <meta property="og:type" content="website" />
    <meta name="twitter:card" content="summary_large_image" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Manrope:wght@400;500;600;700&family=Noto+Sans:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />
  </head>
  <body class="bg-[#080C18] text-[#EDF2FF] antialiased selection:bg-violet-500/30 selection:text-white">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>import 'dotenv/config';
import express from 'express';
import path from 'node:path';
import fs from 'node:fs';
import { fileURLToPath } from 'node:url';
import { GoogleGenAI, ThinkingLevel, type Content, type Part } from '@google/genai';

type AssistantMode = 'chat' | 'translate' | 'learn' | 'code';

interface IncomingAttachment {
  name: string;
  mimeType: string;
  data: string;
}

interface IncomingMessage {
  role: 'user' | 'model';
  text: string;
  attachments?: IncomingAttachment[];
}

interface TranslationConfig {
  sourceLang: string;
  targetLang: string;
  style: 'natural' | 'literary' | 'detailed';
}

interface ChatStreamBody {
  messages?: IncomingMessage[];
  mode?: AssistantMode;
  translationConfig?: TranslationConfig;
}

interface TitleRequestBody {
  prompt?: string;
  mode?: AssistantMode;
}

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const MODEL_NAME = 'gemini-4-hydrogen';

function getGeminiClient(): GoogleGenAI {
  const apiKey = process.env.GEMINI_API_KEY;
  if (!apiKey || apiKey === 'MY_GEMINI_API_KEY') {
    throw new Error('MISSING_API_KEY');
  }
  return new GoogleGenAI({
    apiKey,
    httpOptions: {
      headers: {
        'User-Agent': 'aistudio-build',
      },
    },
  });
}

function buildSystemInstruction(mode: AssistantMode, translationConfig?: TranslationConfig): string {
  const baseIdentity =
    'Ту «Дониш AI» ҳастӣ — ёвари ҳушманди муосир, босавод ва боэҳтиром. ' +
    'Забони асосии муоширати ту забони адабии тоҷикӣ (бо ҳуруфи кириллии тоҷикӣ: ғ, ӣ, қ, ў, ҳ, ҷ) мебошад. ' +
    'Ҳамеша дақиқ, равшан, муташаккил ва бо истифода аз Markdown (сарлавҳаҳо, рӯйхатҳо, ҷадвалҳо ва блокҳои код) посух деҳ. ' +
    'Агар корбар бо забони дигар нависад ва тарҷума напурсад, ба забони тоҷикӣ ҷавоб деҳ, магар ин ки худаш забони дигарро дархост кунад.';

  switch (mode) {
    case 'translate': {
      const source = translationConfig?.sourceLang || 'Худкор (муайян карда шавад)';
      const target = translationConfig?.targetLang || 'Тоҷикӣ';
      const style = translationConfig?.style || 'natural';
      const styleGuide =
        style === 'literary'
          ? 'Тарҷума бояд бо услуби адабӣ, зебо ва равони китобӣ анҷом шавад.'
          : style === 'detailed'
            ? 'Тарҷумаи дақиқро пешниҳод кун ва баъдан дар зер бахши кӯтоҳи «Тавзеҳи вожаҳо ва ибораҳо»-ро бо забони тоҷикӣ илова намо.'
            : 'Тарҷума бояд табиӣ, равон ва ба маънои аслӣ содиқ бошад.';

      return (
        `${baseIdentity}\n\n` +
        `Ҳоло ту дар реҷаи «Тарҷума» кор мекунӣ.\n` +
        `- Забони манбаъ: ${source}\n` +
        `- Забони ҳадаф: ${target}\n` +
        `- Услуб: ${styleGuide}\n` +
        `Матни корбарро бе муқаддимаҳои зиёдатӣ ба забони «${target}» тарҷума кун. ` +
        `Агар дар матн ибораҳои душвор ё маъноҳои дугона бошанд, дар охир бо забони тоҷикӣ шарҳи мухтасар деҳ.`
      );
    }

    case 'learn':
      return (
        `${baseIdentity}\n\n` +
        `Ҳоло ту дар реҷаи «Омӯзиш» (муаллим ва роҳнамои илмӣ) кор мекунӣ.\n` +
        `- Мавзӯъро зина ба зина, аз сода ба мураккаб бо забони фаҳмои тоҷикӣ фаҳмон.\n` +
        `- Барои ҳар як мафҳуми асосӣ мисоли амалӣ ё қиёси зинда биёр.\n` +
        `- Қоидаҳо, формулаҳо ё нуқтаҳои муҳимро дар рӯйхат ё ҷадвали равшан ҷудо кун.\n` +
        `- Дар анҷоми шарҳ 1–2 саволи санҷишӣ ё машқи кӯтоҳ пешниҳод кун, то донишҷӯ фаҳмишашро бисанҷад.`
      );

    case 'code':
      return (
        `${baseIdentity}\n\n` +
        `Ҳоло ту дар реҷаи «Навиштани код» (муҳандиси аршади нармафзор) кор мекунӣ.\n` +
        `- Шарҳу тавзеҳотро бо забони тоҷикии фаҳмо ва истилоҳоти дурусти барномасозӣ навис.\n` +
        `- Кодро ҳамеша тоза, мукаммал, бехатар ва дар дохили блоки Markdown бо нишони дақиқи забони барномасозӣ (масалан \`\`\`typescript, \`\`\`python, \`\`\`tsx) пешниҳод кун.\n` +
        `- Дар дохили худи код шарҳҳои муҳимро барои фаҳмо будан илова намо.\n` +
        `- Ҳангоми ислоҳи хато (debug), сабаби аслии хато ва роҳи беҳтарини ҳалли онро мухтасар фаҳмон.`
      );

    case 'chat':
    default:
      return (
        `${baseIdentity}\n\n` +
        `Ҳоло ту дар реҷаи «Суҳбат» ҳастӣ. Ба ҳама гуна саволҳои корбар — аз масъалаҳои рӯзмарра, эҷодкорӣ, таҳлил ва маслиҳат то маълумоти умумӣ — посухи дақиқ, муфид ва муаддабона бо забони тоҷикӣ бидиҳ.`
      );
  }
}

function mapErrorToTajik(error: unknown): { status: number; message: string } {
  const errObj = error as { status?: number; message?: string; code?: number };
  const rawMessage = errObj?.message || String(error);
  const status = errObj?.status || errObj?.code || 500;

  if (rawMessage === 'MISSING_API_KEY') {
    return {
      status: 500,
      message:
        'Калиди Gemini API дар сервер танзим нашудааст. Лутфан дар бахши Settings > Secrets калиди GEMINI_API_KEY-ро илова кунед.',
    };
  }

  if (
    status === 403 ||
    status === 400 && (rawMessage.includes('API_KEY_INVALID') || rawMessage.includes('API key')) ||
    rawMessage.includes('PERMISSION_DENIED')
  ) {
    return {
      status: 403,
      message:
        'Калиди Gemini API нодуруст аст ё иҷозати дастрасӣ надорад. Лутфан калидро дар Settings > Secrets санҷед.',
    };
  }

  if (status === 429 || rawMessage.includes('RESOURCE_EXHAUSTED')) {
    return {
      status: 429,
      message:
        'Меъёри ройгони истифодаи API ба анҷом расид (хатои 429). Шумо метавонед дар бахши Settings > Secrets калиди дорои ҳисоби пардохтӣ интихоб кунед ё баъдтар дубора кӯшиш намоед.',
    };
  }

  if (status === 404 || rawMessage.includes('NOT_FOUND')) {
    return {
      status: 404,
      message: 'Модели дархостшуда ёфт нашуд. Лутфан танзимоти моделро дар сервер санҷед.',
    };
  }

  if (status === 503 || rawMessage.includes('UNAVAILABLE') || rawMessage.includes('high demand')) {
    return {
      status: 503,
      message:
        'Сервери Gemini ҳоло муваққатан серодам аст (хатои 503). Лутфан пас аз чанд сония дубора кӯшиш кунед.',
    };
  }

  return {
    status: 500,
    message: 'Ҳангоми пайваст ба хидмати Gemini хатогӣ рух дод. Лутфан боз як бор кӯшиш кунед.',
  };
}

function isRetryableError(error: unknown): boolean {
  const errObj = error as { status?: number; message?: string; code?: number };
  const status = errObj?.status || errObj?.code;
  const msg = errObj?.message || String(error);
  return (
    status === 503 ||
    status === 500 ||
    msg.includes('UNAVAILABLE') ||
    msg.includes('high demand') ||
    msg.includes('ECONNRESET') ||
    msg.includes('ETIMEDOUT')
  );
}

function shouldFallbackModel(error: unknown): boolean {
  const errObj = error as { status?: number; message?: string; code?: number };
  const status = errObj?.status || errObj?.code;
  const msg = errObj?.message || String(error);
  return (
    isRetryableError(error) ||
    status === 429 ||
    msg.includes('RESOURCE_EXHAUSTED')
  );
}

function sleep(ms: number): Promise<void> {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

function toGeminiContents(messages: IncomingMessage[]): Content[] {
  const validMessages = messages.filter(
    (m) => (m.role === 'user' || m.role === 'model') && (m.text.trim().length > 0 || (m.attachments && m.attachments.length > 0)),
  );

  return validMessages.map((msg) => {
    const parts: Part[] = [];
    if (msg.attachments && msg.attachments.length > 0) {
      for (const att of msg.attachments) {
        if (att.data && att.mimeType) {
          parts.push({
            inlineData: {
              mimeType: att.mimeType,
              data: att.data,
            },
          });
        }
      }
    }
    if (msg.text.trim().length > 0) {
      parts.push({ text: msg.text });
    }
    return {
      role: msg.role,
      parts,
    };
  });
}

async function startServer() {
  const app = express();
  const port = Number(process.env.PORT) || 3000;

  app.use(express.json({ limit: '15mb' }));

  app.get('/api/health', (_req, res) => {
    res.json({ ok: true });
  });

  app.post('/api/chat/stream', async (req, res) => {
    const body = req.body as ChatStreamBody;
    const messages = Array.isArray(body?.messages) ? body.messages : [];
    const mode: AssistantMode =
      body?.mode === 'translate' || body?.mode === 'learn' || body?.mode === 'code' ? body.mode : 'chat';

    if (messages.length === 0) {
      res.status(400).json({ error: 'Паём холӣ буда наметавонад.' });
      return;
    }

    const contents = toGeminiContents(messages);
    if (contents.length === 0) {
      res.status(400).json({ error: 'Лутфан матн ё тасвирро ворид кунед.' });
      return;
    }

    let ai: GoogleGenAI;
    try {
      ai = getGeminiClient();
    } catch (err) {
      const mapped = mapErrorToTajik(err);
      res.status(mapped.status).json({ error: mapped.message });
      return;
    }

    res.setHeader('Content-Type', 'text/event-stream; charset=utf-8');
    res.setHeader('Cache-Control', 'no-cache, no-transform');
    res.setHeader('Connection', 'keep-alive');
    res.flushHeaders?.();

    let clientClosed = false;
    res.on('close', () => {
      if (!res.writableEnded) {
        clientClosed = true;
      }
    });

    const systemInstruction = buildSystemInstruction(mode, body?.translationConfig);
    const modelsToTry = [MODEL_NAME, 'gemini-3.1-flash-lite'];
    let lastError: unknown = null;
    let hasContent = false;

    for (const model of modelsToTry) {
      for (let attempt = 0; attempt < 2; attempt++) {
        if (clientClosed) break;
        try {
          const stream = await ai.models.generateContentStream({
            model,
            contents,
            config: {
              systemInstruction,
            },
          });

          for await (const chunk of stream) {
            if (clientClosed) {
              break;
            }
            const chunkText = chunk.text;
            if (chunkText) {
              hasContent = true;
              res.write(`data: ${JSON.stringify({ text: chunkText })}\n\n`);
            }
          }

          if (hasContent || clientClosed) {
            lastError = null;
            break;
          }
        } catch (err) {
          lastError = err;
          const errStatus = (err as { status?: number })?.status ?? 'unknown';
          console.warn(`[Gemini API] model=${model} attempt=${attempt + 1} status=${errStatus}`);
          if (!isRetryableError(err) || clientClosed) {
            break;
          }
          await sleep(800 * (attempt + 1));
        }
      }

      if (hasContent || clientClosed || (lastError && !shouldFallbackModel(lastError))) {
        break;
      }
    }

    if (!clientClosed && !res.writableEnded) {
      if (hasContent) {
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
      } else if (lastError) {
        const mapped = mapErrorToTajik(lastError);
        res.write(`data: ${JSON.stringify({ error: mapped.message })}\n\n`);
      } else {
        res.write(
          `data: ${JSON.stringify({
            error: 'Модел ҷавобе барнагардонд. Лутфан саволро бо тарзи дигар нависед.',
          })}\n\n`,
        );
      }
      res.end();
    }
  });

  app.post('/api/chat/title', async (req, res) => {
    const body = req.body as TitleRequestBody;
    const prompt = typeof body?.prompt === 'string' ? body.prompt.trim() : '';
    if (!prompt) {
      res.status(400).json({ error: 'Матн барои сарлавҳа зарур аст.' });
      return;
    }

    try {
      const ai = getGeminiClient();
      const response = await ai.models.generateContent({
        model: 'gemini-3.1-flash-lite',
        contents: `Барои ин паёми корбар як сарлавҳаи хеле кӯтоҳи 2 то 5 калима бо забони тоҷикӣ (бе нохунак ва бе нуқта дар охир) бинавис:\n\n"${prompt.slice(0, 400)}"`,
        config: {
          thinkingConfig: {
            thinkingLevel: ThinkingLevel.LOW,
          },
        },
      });
      const title = (response.text || '').replace(/["«»*#]/g, '').trim().slice(0, 60);
      res.json({ title: title || prompt.slice(0, 40) });
    } catch {
      res.json({ title: prompt.slice(0, 40) });
    }
  });

  const distPath = path.resolve(__dirname, 'dist');
  const isProduction =
    process.env.NODE_ENV === 'production' || process.env.npm_lifecycle_event === 'start';

  if (!isProduction) {
    const { createServer: createViteServer } = await import('vite');
    const vite = await createViteServer({
      server: { middlewareMode: true },
      appType: 'spa',
    });
    app.use(vite.middlewares);
  } else if (fs.existsSync(distPath)) {
    app.use(
      express.static(distPath, {
        setHeaders: (res, filePath) => {
          if (filePath.endsWith('sw.js') || filePath.endsWith('manifest.json')) {
            res.setHeader('Cache-Control', 'no-cache, no-store, must-revalidate');
          }
        },
      }),
    );
    app.get('*', (_req, res) => {
      res.sendFile(path.join(distPath, 'index.html'));
    });
  }

  app.listen(port, '0.0.0.0', () => {
    console.log(`Server listening on http://0.0.0.0:${port}`);
  });
}

startServer().catch((err) => {
  console.error('Failed to start server:', err);
  process.exit(1);
});import fs from 'node:fs';
import zlib from 'node:zlib';

fs.mkdirSync('public', { recursive: true });

function crc32(buf) {
  let c = 0xffffffff;
  for (let i = 0; i < buf.length; i++) {
    c ^= buf[i];
    for (let k = 0; k < 8; k++) {
      c = (c >>> 1) ^ (c & 1 ? 0xedb88320 : 0);
    }
  }
  return (c ^ 0xffffffff) >>> 0;
}

function makeChunk(type, data) {
  const len = Buffer.alloc(4);
  len.writeUInt32BE(data.length, 0);
  const t = Buffer.from(type, 'ascii');
  const crcBuf = Buffer.concat([t, data]);
  const crc = Buffer.alloc(4);
  crc.writeUInt32BE(crc32(crcBuf), 0);
  return Buffer.concat([len, t, data, crc]);
}

function encodePng(width, height, rgba) {
  const sig = Buffer.from([137, 80, 78, 71, 13, 10, 26, 10]);
  const ihdr = Buffer.alloc(13);
  ihdr.writeUInt32BE(width, 0);
  ihdr.writeUInt32BE(height, 4);
  ihdr[8] = 8;
  ihdr[9] = 6;
  ihdr[10] = 0;
  ihdr[11] = 0;
  ihdr[12] = 0;

  const stride = width * 4;
  const raw = Buffer.alloc((stride + 1) * height);
  for (let y = 0; y < height; y++) {
    raw[y * (stride + 1)] = 0;
    rgba.copy(raw, y * (stride + 1) + 1, y * stride, (y + 1) * stride);
  }
  const idat = zlib.deflateSync(raw, { level: 9 });
  return Buffer.concat([
    sig,
    makeChunk('IHDR', ihdr),
    makeChunk('IDAT', idat),
    makeChunk('IEND', Buffer.alloc(0)),
  ]);
}

function lerp(a, b, t) {
  return a + (b - a) * Math.max(0, Math.min(1, t));
}

function mixColor(c1, c2, t) {
  return [lerp(c1[0], c2[0], t), lerp(c1[1], c2[1], t), lerp(c1[2], c2[2], t)];
}

function blendPixel(buf, idx, r, g, b, a) {
  if (a <= 0) return;
  const sa = a / 255;
  const da = buf[idx + 3] / 255;
  const outA = sa + da * (1 - sa);
  if (outA <= 0) return;
  buf[idx] = Math.round((r * sa + buf[idx] * da * (1 - sa)) / outA);
  buf[idx + 1] = Math.round((g * sa + buf[idx + 1] * da * (1 - sa)) / outA);
  buf[idx + 2] = Math.round((b * sa + buf[idx + 2] * da * (1 - sa)) / outA);
  buf[idx + 3] = Math.round(outA * 255);
}

function sdRoundBox(px, py, bx, by, r) {
  const dx = Math.abs(px) - bx + r;
  const dy = Math.abs(py) - by + r;
  return Math.hypot(Math.max(dx, 0), Math.max(dy, 0)) + Math.min(Math.max(dx, dy), 0) - r;
}

function sdDiamond(px, py, rx, ry) {
  const ax = Math.abs(px) / rx;
  const ay = Math.abs(py) / ry;
  const norm = Math.hypot(1 / rx, 1 / ry);
  return (ax + ay - 1) / norm;
}

function renderIcon(size, { maskable = false, rounded = true } = {}) {
  const buf = Buffer.alloc(size * size * 4);
  const scale = maskable ? 0.68 : 0.86;
  const cBlue = [96, 165, 250];
  const cIndigo = [99, 102, 241];
  const cViolet = [168, 85, 247];
  const cLightBlue = [147, 197, 253];
  const cLightViolet = [192, 132, 252];

  for (let y = 0; y < size; y++) {
    for (let x = 0; x < size; x++) {
      const idx = (y * size + x) * 4;
      const nx = (x + 0.5) / size - 0.5;
      const ny = (y + 0.5) / size - 0.5;
      const gradT = (x + y) / (2 * size);

      const bgR = lerp(8, 20, gradT);
      const bgG = lerp(12, 29, gradT);
      const bgB = lerp(24, 62, gradT);

      let bgAlpha = 255;
      if (rounded && !maskable) {
        const boxDist = sdRoundBox(nx, ny, 0.5, 0.5, 0.22) * size;
        bgAlpha = Math.max(0, Math.min(1, 0.5 - boxDist)) * 255;
      }

      buf[idx] = Math.round(bgR);
      buf[idx + 1] = Math.round(bgG);
      buf[idx + 2] = Math.round(bgB);
      buf[idx + 3] = Math.round(bgAlpha);

      if (bgAlpha <= 0) continue;

      const distCenter = Math.hypot(nx, ny);
      if (distCenter < 0.45) {
        const glowA = Math.pow(1 - distCenter / 0.45, 2) * 58;
        const [gr, gg, gb] = mixColor(cBlue, cViolet, gradT);
        blendPixel(buf, idx, gr, gg, gb, glowA);
      }

      if (!maskable && rounded) {
        const borderDist = Math.abs(sdRoundBox(nx, ny, 0.455, 0.455, 0.19) * size);
        const strokeW = Math.max(1.2, size * 0.014);
        const borderA = Math.max(0, Math.min(1, strokeW * 0.5 + 0.5 - borderDist)) * 110;
        const [br, bg, bb] = mixColor(cBlue, cViolet, gradT);
        blendPixel(buf, idx, br, bg, bb, borderA);
      }

      const outerRx = (0.28 * scale) / 0.86;
      const outerRy = (0.34 * scale) / 0.86;
      const dOuter = Math.abs(sdDiamond(nx, ny, outerRx, outerRy) * size);
      const outerStroke = Math.max(2, size * 0.052 * (scale / 0.86));
      const outerA = Math.max(0, Math.min(1, outerStroke * 0.5 + 0.5 - dOuter)) * 255;
      if (outerA > 0) {
        const pt = Math.max(0, Math.min(1, (nx + ny + 0.4) / 0.8));
        const col =
          pt < 0.5
            ? mixColor(cBlue, cIndigo, pt * 2)
            : mixColor(cIndigo, cViolet, (pt - 0.5) * 2);
        blendPixel(buf, idx, col[0], col[1], col[2], outerA);
      }

      const innerRx = (0.145 * scale) / 0.86;
      const innerRy = (0.18 * scale) / 0.86;
      const dInner = sdDiamond(nx, ny, innerRx, innerRy) * size;
      const innerA = Math.max(0, Math.min(1, 0.5 - dInner)) * 240;
      if (innerA > 0) {
        const pt = Math.max(0, Math.min(1, (nx + ny + 0.25) / 0.5));
        const col = mixColor(cLightBlue, cLightViolet, pt);
        blendPixel(buf, idx, col[0], col[1], col[2], innerA);
      }
    }
  }
  return encodePng(size, size, buf);
}

fs.writeFileSync('public/pwa-192x192.png', renderIcon(192, { maskable: false, rounded: true }));
fs.writeFileSync('public/pwa-512x512.png', renderIcon(512, { maskable: false, rounded: true }));
fs.writeFileSync(
  'public/pwa-maskable-512x512.png',
  renderIcon(512, { maskable: true, rounded: false }),
);
fs.writeFileSync('public/apple-touch-icon.png', renderIcon(180, { maskable: false, rounded: false }));<svg viewBox="0 0 512 512" fill="none" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="512" y2="512" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#080C18" />
      <stop offset="100%" stop-color="#131B38" />
    </linearGradient>
    <linearGradient id="primary" x1="96" y1="96" x2="416" y2="416" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#60A5FA" />
      <stop offset="55%" stop-color="#6366F1" />
      <stop offset="100%" stop-color="#A855F7" />
    </linearGradient>
    <linearGradient id="inner" x1="176" y1="144" x2="336" y2="368" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#93C5FD" />
      <stop offset="100%" stop-color="#C084FC" />
    </linearGradient>
  </defs>
  <rect width="512" height="512" rx="112" fill="url(#bg)" />
  <rect x="24" y="24" width="464" height="464" rx="96" stroke="url(#primary)" stroke-width="10" stroke-opacity="0.45" />
  <path
    d="M256 96L384 256L256 416L128 256L256 96Z"
    stroke="url(#primary)"
    stroke-width="26"
    stroke-linejoin="round"
  />
  <path
    d="M256 172L324 256L256 340L188 256L256 172Z"
    fill="url(#inner)"
  />
</svg>@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));

@layer base {
  :root {
    --font-sans: 'Manrope', 'Noto Sans', -apple-system, BlinkMacSystemFont, sans-serif;
    --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    color-scheme: dark;
  }

  html,
  body,
  #root {
    height: 100%;
    font-family: var(--font-sans);
    background-color: #080c18;
    color: #edf2ff;
  }

  code,
  pre,
  kbd {
    font-family: var(--font-mono);
  }
}

/* Custom subtle scrollbars for dark indigo canvas */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: rgba(139, 92, 246, 0.22);
  border-radius: 9999px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(96, 165, 250, 0.42);
}

/* Highlight.js dark blue-purple syntax palette */
.hljs {
  color: #e2e8f0;
  background: transparent;
}

.hljs-comment,
.hljs-quote {
  color: #64748b;
  font-style: italic;
}

.hljs-keyword,
.hljs-selector-tag,
.hljs-subst {
  color: #c084fc;
  font-weight: 500;
}

.hljs-number,
.hljs-literal,
.hljs-variable,
.hljs-template-variable,
.hljs-tag .hljs-attr {
  color: #60a5fa;
}

.hljs-string,
.hljs-doctag {
  color: #34d399;
}

.hljs-title,
.hljs-section,
.hljs-selector-id {
  color: #93c5fd;
  font-weight: 600;
}

.hljs-type,
.hljs-class .hljs-title {
  color: #a78bfa;
}

.hljs-tag,
.hljs-name,
.hljs-attribute {
  color: #818cf8;
}

.hljs-regexp,
.hljs-link {
  color: #38bdf8;
}

.hljs-symbol,
.hljs-bullet {
  color: #f472b6;
}

.hljs-built_in,
.hljs-builtin-name {
  color: #38bdf8;
}

.hljs-meta {
  color: #94a3b8;
}

.hljs-addition {
  color: #34d399;
  background-color: rgba(16, 185, 129, 0.12);
}

.hljs-deletion {
  color: #fb7185;
  background-color: rgba(244, 63, 94, 0.12);
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}export type AssistantMode = 'chat' | 'translate' | 'learn' | 'code';

export interface Attachment {
  id: string;
  name: string;
  mimeType: string;
  data: string; // base64 without data: prefix
  previewUrl: string;
}

export interface ChatMessage {
  id: string;
  role: 'user' | 'model';
  text: string;
  timestamp: number;
  attachments?: Attachment[];
  isError?: boolean;
}

export type TranslationStyle = 'natural' | 'literary' | 'detailed';

export interface TranslationConfig {
  sourceLang: string;
  targetLang: string;
  style: TranslationStyle;
}

export interface Conversation {
  id: string;
  title: string;
  mode: AssistantMode;
  messages: ChatMessage[];
  createdAt: number;
  updatedAt: number;
  translationConfig?: TranslationConfig;
}import type { AssistantMode, TranslationConfig } from '../types/chat';

export interface PromptStarter {
  title: string;
  prompt: string;
}

export interface ModeMeta {
  id: AssistantMode;
  label: string;
  shortLabel: string;
  headline: string;
  description: string;
  placeholder: string;
  starters: PromptStarter[];
}

export const MODE_METADATA: Record<AssistantMode, ModeMeta> = {
  chat: {
    id: 'chat',
    label: 'Суҳбат',
    shortLabel: 'Суҳбат',
    headline: 'Чӣ гуна метавонам ба шумо кӯмак кунам?',
    description: 'Савол диҳед, андеша мубодила кунед ё матну нақшаҳоро бо забони тоҷикӣ омода созед.',
    placeholder: 'Саволи худро бо забони тоҷикӣ нависед...',
    starters: [
      {
        title: 'Нақшаи сафар ба Бадахшон',
        prompt: 'Барои сафари 5-рӯза ба Помир ва Бадахшон як нақшаи ҷолибу амалӣ тартиб деҳ.',
      },
      {
        title: 'Мактуби расмии корӣ',
        prompt: 'Як мактуби расмии тоҷикӣ барои пешниҳоди ҳамкорӣ ба шарики тиҷоратӣ навис.',
      },
      {
        title: 'Маслиҳати идоракунии вақт',
        prompt: 'Кадом усулҳои муосири идоракунии вақт барои баланд бардоштани самаранокӣ беҳтаранд?',
      },
      {
        title: 'Таърихи тамаддуни Сомониён',
        prompt: 'Дар бораи дастовардҳои илмӣ ва фарҳангии давраи Сомониён мухтасар нақл кун.',
      },
    ],
  },
  translate: {
    id: 'translate',
    label: 'Тарҷума',
    shortLabel: 'Тарҷума',
    headline: 'Тарҷумаи дақиқ ва равони матнҳо',
    description: 'Матнро ворид кунед ё тасвири ҳуҷҷатро замима намоед — тарҷумаи табиӣ ва адабӣ гиред.',
    placeholder: 'Матнро барои тарҷума дар ин ҷо ворид кунед...',
    starters: [
      {
        title: 'Аз англисӣ ба тоҷикӣ',
        prompt:
          'Ин матнро ба тоҷикӣ тарҷума кун: "Artificial intelligence is transforming education by making personalized learning accessible to every student."',
      },
      {
        title: 'Аз тоҷикӣ ба англисӣ',
        prompt:
          'Ин ҷумларо ба англисии расмӣ тарҷума кун: "Мо омодаем дар лоиҳаҳои инноватсионӣ ва рушди технологияҳои рақамӣ ҳамкорӣ намоем."',
      },
      {
        title: 'Аз русӣ ба тоҷикӣ',
        prompt:
          'Ин матнро ба тоҷикии равон тарҷума кун: "Системный подход к обучению позволяет быстрее освоить сложные профессиональные навыки."',
      },
      {
        title: 'Тарҷума бо тавзеҳи вожаҳо',
        prompt:
          'Ибораи "Break a leg" ва "Piece of cake"-ро ба тоҷикӣ тарҷума карда, маънои маҷозии онҳоро шарҳ деҳ.',
      },
    ],
  },
  learn: {
    id: 'learn',
    label: 'Омӯзиш',
    shortLabel: 'Омӯзиш',
    headline: 'Мавзӯъҳои илмӣ ва таълимиро осон омӯзед',
    description: 'Шарҳи зина ба зина, мисолҳои зинда ва саволҳои санҷишӣ барои дониши устувор.',
    placeholder: 'Кадом мавзӯъ ё мафҳумро омӯхтан мехоҳед?',
    starters: [
      {
        title: 'Асосҳои зеҳни сунъӣ',
        prompt: 'Шабакаҳои нейронии сунъӣ чӣ гуна кор мекунанд? Ба таври сода ва бо мисол фаҳмон.',
      },
      {
        title: 'Грамматикаи забони англисӣ',
        prompt: 'Фарқи байни Present Perfect ва Past Simple-ро бо мисолҳо ва машқи кӯтоҳ шарҳ деҳ.',
      },
      {
        title: 'Қонунҳои физикаи Нютон',
        prompt: 'Се қонуни ҳаракати Нютонро бо мисолҳои ҳаёти рӯзмарра фаҳмон.',
      },
      {
        title: 'Омодагӣ ба мусоҳибаи корӣ',
        prompt: 'Барои мусоҳибаи кории барномасоз 5 саволи муҳимро бо намунаи ҷавоби дуруст омода кун.',
      },
    ],
  },
  code: {
    id: 'code',
    label: 'Навиштани код',
    shortLabel: 'Код',
    headline: 'Меъморӣ, навиштани код ва ислоҳи хатоҳо',
    description: 'Коди тоза, таҳлили алгоритмҳо ва ҳалли масъалаҳои техникӣ бо шарҳи тоҷикӣ.',
    placeholder: 'Вазифаи барномасозӣ ё коди хатодори худро нависед...',
    starters: [
      {
        title: 'Компоненти React бо TypeScript',
        prompt: 'Барои ҷадвали корбарон бо ҷустуҷӯ ва саҳифабандӣ як компоненти тозаи React + TypeScript навис.',
      },
      {
        title: 'API бо Python FastAPI',
        prompt: 'Намунаи REST API барои сабти ном ва тасдиқи корбар бо Python (FastAPI) навис ва фаҳмон.',
      },
      {
        title: 'Дархости мураккаби SQL',
        prompt: 'Дар PostgreSQL дархости SQL навис, ки 5 маҳсулоти серхаридорро дар 30 рӯзи охир нишон диҳад.',
      },
      {
        title: 'Таҳлил ва суръатбахшии алгоритм',
        prompt: 'Алгоритми Binary Search-ро дар JavaScript навис ва мураккабии вақтии онро (Big O) фаҳмон.',
      },
    ],
  },
};

export const MODE_ORDER: AssistantMode[] = ['chat', 'translate', 'learn', 'code'];

export const TRANSLATION_LANGUAGES: string[] = [
  'Худкор',
  'Тоҷикӣ',
  'Англисӣ',
  'Русӣ',
  'Форсӣ',
  'Арабӣ',
  'Туркӣ',
  'Олмонӣ',
  'Фаронсавӣ',
  'Чинӣ',
];

export const TARGET_LANGUAGES: string[] = TRANSLATION_LANGUAGES.filter((l) => l !== 'Худкор');

export const DEFAULT_TRANSLATION_CONFIG: TranslationConfig = {
  sourceLang: 'Худкор',
  targetLang: 'Тоҷикӣ',
  style: 'natural',
};import { useEffect, useState } from 'react';

interface BeforeInstallPromptEvent extends Event {
  prompt: () => Promise<void>;
  userChoice: Promise<{ outcome: 'accepted' | 'dismissed'; platform: string }>;
}

export function usePWAInstall() {
  const [deferredPrompt, setDeferredPrompt] = useState<BeforeInstallPromptEvent | null>(null);
  const [isInstalled, setIsInstalled] = useState(false);
  const [isIOS, setIsIOS] = useState(false);
  const [isAndroid, setIsAndroid] = useState(false);

  useEffect(() => {
    const isStandalone =
      window.matchMedia('(display-mode: standalone)').matches ||
      (window.navigator as unknown as { standalone?: boolean }).standalone === true;
    setIsInstalled(isStandalone);

    const ua = window.navigator.userAgent.toLowerCase();
    setIsIOS(/iphone|ipad|ipod/.test(ua));
    setIsAndroid(/android/.test(ua));

    const handleBeforeInstallPrompt = (e: Event) => {
      e.preventDefault();
      setDeferredPrompt(e as BeforeInstallPromptEvent);
    };

    const handleAppInstalled = () => {
      setIsInstalled(true);
      setDeferredPrompt(null);
    };

    window.addEventListener('beforeinstallprompt', handleBeforeInstallPrompt);
    window.addEventListener('appinstalled', handleAppInstalled);

    return () => {
      window.removeEventListener('beforeinstallprompt', handleBeforeInstallPrompt);
      window.removeEventListener('appinstalled', handleAppInstalled);
    };
  }, []);

  const install = async (): Promise<boolean> => {
    if (!deferredPrompt) return false;
    await deferredPrompt.prompt();
    const { outcome } = await deferredPrompt.userChoice;
    if (outcome === 'accepted') {
      setIsInstalled(true);
      setDeferredPrompt(null);
      return true;
    }
    return false;
  };

  return {
    isInstallable: Boolean(deferredPrompt),
    isInstalled,
    isIOS,
    isAndroid,
    install,
  };
}import { useEffect, useState } from 'react';

export function useOnlineStatus(): boolean {
  const [isOnline, setIsOnline] = useState(
    typeof navigator !== 'undefined' ? navigator.onLine : true,
  );

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  return isOnline;
}import React from 'react';

interface BrandMarkProps {
  className?: string;
}

export const BrandMark: React.FC<BrandMarkProps> = ({ className = 'w-7 h-7' }) => {
  return (
    <svg
      viewBox="0 0 36 36"
      fill="none"
      xmlns="http://www.w3.org/2000/svg"
      className={className}
      aria-hidden="true"
    >
      <defs>
        <linearGradient id="donish-grad-primary" x1="4" y1="4" x2="32" y2="32" gradientUnits="userSpaceOnUse">
          <stop offset="0%" stopColor="#60A5FA" />
          <stop offset="55%" stopColor="#6366F1" />
          <stop offset="100%" stopColor="#A855F7" />
        </linearGradient>
        <linearGradient id="donish-grad-inner" x1="10" y1="8" x2="26" y2="28" gradientUnits="userSpaceOnUse">
          <stop offset="0%" stopColor="#93C5FD" />
          <stop offset="100%" stopColor="#C084FC" />
        </linearGradient>
      </defs>
      <rect
        x="2"
        y="2"
        width="32"
        height="32"
        rx="9"
        fill="#101730"
        stroke="url(#donish-grad-primary)"
        strokeWidth="1.5"
      />
      <path
        d="M18 7.5L26.5 18L18 28.5L9.5 18L18 7.5Z"
        stroke="url(#donish-grad-primary)"
        strokeWidth="1.75"
        strokeLinejoin="round"
      />
      <path
        d="M18 12.5L22.5 18L18 23.5L13.5 18L18 12.5Z"
        fill="url(#donish-grad-inner)"
        fillOpacity="0.88"
      />
    </svg>
  );
};import React from 'react';
import { WifiOff } from 'lucide-react';
import { useOnlineStatus } from '../hooks/useOnlineStatus';

export const OfflineBanner: React.FC = () => {
  const isOnline = useOnlineStatus();

  if (isOnline) return null;

  return (
    <div
      role="status"
      className="px-4 py-2 bg-amber-950/75 border-b border-amber-500/30 text-amber-100 text-xs font-medium flex items-center justify-center gap-2 shrink-0"
    >
      <WifiOff className="w-3.5 h-3.5 text-amber-400 shrink-0" />
      <span>Ҳолати офлайн — Таърихи суҳбатҳо дастрас аст; барои посухи нави AI интернет лозим аст.</span>
    </div>
  );
};import React from 'react';
import { WifiOff } from 'lucide-react';
import { useOnlineStatus } from '../hooks/useOnlineStatus';

export const OfflineBanner: React.FC = () => {
  const isOnline = useOnlineStatus();

  if (isOnline) return null;

  return (
    <div
      role="status"
      className="px-4 py-2 bg-amber-950/75 border-b border-amber-500/30 text-amber-100 text-xs font-medium flex items-center justify-center gap-2 shrink-0"
    >
      <WifiOff className="w-3.5 h-3.5 text-amber-400 shrink-0" />
      <span>Ҳолати офлайн — Таърихи суҳбатҳо дастрас аст; барои посухи нави AI интернет лозим аст.</span>
    </div>
  );
};import React, { useState } from 'react';
import { Download, Smartphone, X } from 'lucide-react';
import { usePWAInstall } from '../hooks/usePWAInstall';

interface PWAInstallButtonProps {
  variant?: 'header' | 'sidebar';
}

export const PWAInstallButton: React.FC<PWAInstallButtonProps> = ({ variant = 'header' }) => {
  const { isInstallable, isInstalled, isIOS, isAndroid, install } = usePWAInstall();
  const [showGuide, setShowGuide] = useState(false);

  if (isInstalled) {
    return null;
  }

  // Native Chromium / Android / Desktop install prompt available
  if (isInstallable) {
    return (
      <button
        type="button"
        onClick={() => void install()}
        className={
          variant === 'sidebar'
            ? 'w-full flex items-center justify-center gap-2 px-3 py-2 rounded-lg text-xs font-semibold text-blue-100 bg-indigo-500/20 hover:bg-indigo-500/30 border border-indigo-400/25 transition-colors whitespace-nowrap cursor-pointer min-h-[40px]'
            : 'inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold text-white bg-gradient-to-r from-blue-600 to-violet-600 hover:from-blue-500 hover:to-violet-500 transition-colors whitespace-nowrap shrink-0 cursor-pointer min-h-[36px]'
        }
      >
        <Download className="w-3.5 h-3.5 shrink-0" />
        <span>Насб кардан</span>
      </button>
    );
  }

  // Guided install fallback for iOS Safari or Android browser before prompt fires
  if (isIOS || isAndroid || variant === 'sidebar') {
    const label = isIOS ? 'Насб дар iPhone' : isAndroid ? 'Насб дар Android' : 'Насб ҳамчун барнома';
    return (
      <>
        <button
          type="button"
          onClick={() => setShowGuide(true)}
          className={
            variant === 'sidebar'
              ? 'w-full flex items-center justify-center gap-2 px-3 py-2 rounded-lg text-xs font-medium text-blue-200 bg-[#121936] hover:bg-[#172044] border border-indigo-400/20 transition-colors whitespace-nowrap cursor-pointer min-h-[40px]'
              : 'inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-medium text-blue-200 bg-indigo-500/15 hover:bg-indigo-500/25 border border-indigo-400/20 transition-colors whitespace-nowrap shrink-0 cursor-pointer min-h-[36px]'
          }
        >
          <Smartphone className="w-3.5 h-3.5 shrink-0" />
          <span className={variant === 'header' ? 'hidden sm:inline' : ''}>{label}</span>
        </button>

        {showGuide && (
          <div
            className="fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-xs p-4"
            onClick={() => setShowGuide(false)}
          >
            <div
              className="w-full max-w-sm rounded-2xl bg-[#0F152A] border border-indigo-400/25 p-5 shadow-2xl"
              onClick={(e) => e.stopPropagation()}
            >
              <div className="flex items-center justify-between gap-3">
                <h3 className="text-base font-semibold text-white">
                  {isIOS ? 'Насб дар iPhone / iPad' : 'Насб кардани Дониш AI'}
                </h3>
                <button
                  type="button"
                  onClick={() => setShowGuide(false)}
                  className="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-indigo-500/15 cursor-pointer"
                  aria-label="Пӯшидан"
                >
                  <X className="w-4 h-4" />
                </button>
              </div>

              {isIOS ? (
                <ol className="mt-3 space-y-2 text-sm text-slate-300 leading-relaxed list-decimal pl-5">
                  <li>
                    Дар поёни Safari тугмаи <strong className="text-white">Share (Мубодила)</strong>-ро пахш кунед.
                  </li>
                  <li>
                    Поён фаромада, <strong className="text-white">Add to Home Screen</strong>-ро интихоб намоед.
                  </li>
                </ol>
              ) : (
                <ol className="mt-3 space-y-2 text-sm text-slate-300 leading-relaxed list-decimal pl-5">
                  <li>
                    Барномаро мустақиман дар браузери <strong className="text-white">Chrome</strong> дар Android ё компютер кушоед.
                  </li>
                  <li>
                    Менюи браузер (<strong className="text-white">⋮</strong>)-ро пахш карда, <strong className="text-white">Install app / Ба экрани асосӣ илова кунед</strong>-ро интихоб намоед.
                  </li>
                </ol>
              )}

              <button
                type="button"
                onClick={() => setShowGuide(false)}
                className="mt-5 w-full py-2.5 rounded-xl text-sm font-semibold text-white bg-gradient-to-r from-blue-600 to-violet-600 hover:from-blue-500 hover:to-violet-500 transition-colors cursor-pointer"
              >
                Фаҳмо
              </button>
            </div>
          </div>
        )}
      </>
    );
  }

  return null;
};import React, { useMemo, useState } from 'react';
import ReactMarkdown from 'react-markdown';
import remarkGfm from 'remark-gfm';
import hljs from 'highlight.js';
import { Check, Copy, Terminal } from 'lucide-react';

interface CodeBlockProps {
  language?: string;
  code: string;
}

function highlightToReactNodes(code: string, language?: string): React.ReactNode[] {
  try {
    const validLang = language && hljs.getLanguage(language) ? language : undefined;
    const highlightedHtml = validLang
      ? hljs.highlight(code, { language: validLang, ignoreIllegals: true }).value
      : hljs.highlightAuto(code).value;

    const doc = new DOMParser().parseFromString(highlightedHtml, 'text/html');
    let keyIndex = 0;

    const walk = (node: ChildNode): React.ReactNode => {
      if (node.nodeType === Node.TEXT_NODE) {
        return node.textContent;
      }
      if (node.nodeType === Node.ELEMENT_NODE) {
        const el = node as HTMLElement;
        const className = el.getAttribute('class') || undefined;
        const children = Array.from(el.childNodes).map(walk);
        return React.createElement('span', { key: `tok-${keyIndex++}`, className }, children);
      }
      return null;
    };

    return Array.from(doc.body.childNodes).map(walk);
  } catch {
    return [code];
  }
}

const CodeBlock: React.FC<CodeBlockProps> = ({ language, code }) => {
  const [copied, setCopied] = useState(false);

  const highlightedNodes = useMemo(() => highlightToReactNodes(code, language), [code, language]);

  const handleCopy = async () => {
    try {
      await navigator.clipboard.writeText(code);
      setCopied(true);
      setTimeout(() => setCopied(false), 1800);
    } catch {
      // Clipboard API unavailable
    }
  };

  return (
    <div className="my-4 rounded-xl overflow-hidden border border-indigo-400/15 bg-[#070B16]">
      <div className="flex items-center justify-between px-4 py-2.5 bg-[#0D1326] border-b border-indigo-400/12">
        <div className="flex items-center gap-2 text-xs font-medium text-slate-300">
          <Terminal className="w-3.5 h-3.5 text-blue-400" />
          <span className="font-mono">{language ? language.toLowerCase() : 'code'}</span>
        </div>
        <button
          type="button"
          onClick={handleCopy}
          className="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-xs font-medium text-slate-300 hover:text-white hover:bg-indigo-500/15 transition-colors whitespace-nowrap shrink-0 cursor-pointer"
          aria-label="Нусхабардории код"
        >
          {copied ? (
            <>
              <Check className="w-3.5 h-3.5 text-emerald-400" />
              <span className="text-emerald-300">Нусха шуд</span>
            </>
          ) : (
            <>
              <Copy className="w-3.5 h-3.5 text-slate-400" />
              <span>Нусха</span>
            </>
          )}
        </button>
      </div>
      <div className="overflow-x-auto p-4 text-[13.5px] leading-6">
        <pre className="m-0 font-mono">
          <code className="hljs">{highlightedNodes}</code>
        </pre>
      </div>
    </div>
  );
};

interface MarkdownRendererProps {
  content: string;
}

export const MarkdownRenderer: React.FC<MarkdownRendererProps> = ({ content }) => {
  return (
    <div className="text-[15.5px] leading-[1.7] tracking-[0.005em] text-slate-100 break-words">
      <ReactMarkdown
        remarkPlugins={[remarkGfm]}
        components={{
          h1: ({ children }) => (
            <h1 className="text-xl font-semibold text-white mt-5 mb-2.5 first:mt-0">{children}</h1>
          ),
          h2: ({ children }) => (
            <h2 className="text-lg font-semibold text-white mt-5 mb-2 first:mt-0">{children}</h2>
          ),
          h3: ({ children }) => (
            <h3 className="text-base font-semibold text-blue-200 mt-4 mb-1.5 first:mt-0">{children}</h3>
          ),
          p: ({ children }) => <p className="mb-3 last:mb-0 text-slate-100/95">{children}</p>,
          ul: ({ children }) => (
            <ul className="list-disc pl-6 mb-3 space-y-1.5 text-slate-100/95">{children}</ul>
          ),
          ol: ({ children }) => (
            <ol className="list-decimal pl-6 mb-3 space-y-1.5 text-slate-100/95">{children}</ol>
          ),
          li: ({ children }) => <li className="leading-relaxed">{children}</li>,
          blockquote: ({ children }) => (
            <blockquote className="my-3 px-4 py-3 rounded-xl border border-violet-400/20 bg-violet-950/20 text-slate-200">
              {children}
            </blockquote>
          ),
          hr: () => <hr className="my-5 border-indigo-400/15" />,
          a: ({ href, children }) => {
            const safeHref =
              href && (href.startsWith('http://') || href.startsWith('https://') || href.startsWith('mailto:'))
                ? href
                : undefined;
            return (
              <a
                href={safeHref}
                target="_blank"
                rel="noopener noreferrer"
                className="text-blue-400 hover:text-violet-300 underline underline-offset-4 transition-colors"
              >
                {children}
              </a>
            );
          },
          table: ({ children }) => (
            <div className="my-4 overflow-x-auto rounded-xl border border-indigo-400/15 bg-[#0B1021]">
              <table className="w-full text-sm text-left border-collapse tabular-nums">{children}</table>
            </div>
          ),
          thead: ({ children }) => (
            <thead className="bg-[#111833] border-b border-indigo-400/15 text-slate-200">{children}</thead>
          ),
          th: ({ children }) => <th className="px-4 py-2.5 font-semibold whitespace-nowrap">{children}</th>,
          td: ({ children }) => (
            <td className="px-4 py-2.5 border-t border-indigo-400/10 text-slate-300">{children}</td>
          ),
          code: ({ className, children, ...props }) => {
            const match = /language-([\w-]+)/.exec(className || '');
            const textContent = String(children).replace(/\n$/, '');
            const isBlock = Boolean(match) || textContent.includes('\n');

            if (isBlock) {
              return <CodeBlock language={match?.[1]} code={textContent} />;
            }

            return (
              <code
                className="px-1.5 py-0.5 rounded-md bg-indigo-500/15 border border-indigo-400/20 text-blue-200 font-mono text-[13.5px]"
                {...props}
              >
                {children}
              </code>
            );
          },
        }}
      >
        {content}
      </ReactMarkdown>
    </div>
  );
};import React, { useMemo, useState } from 'react';
import {
  BookOpen,
  Code2,
  Languages,
  MessageSquare,
  Pencil,
  Plus,
  Search,
  Trash2,
  X,
  Check,
} from 'lucide-react';
import type { AssistantMode, Conversation } from '../types/chat';
import { BrandMark } from './BrandMark';
import { PWAInstallButton } from './PWAInstallButton';

interface SidebarProps {
  conversations: Conversation[];
  activeId: string | null;
  isOpenMobile: boolean;
  onCloseMobile: () => void;
  onSelect: (id: string) => void;
  onNewChat: () => void;
  onRename: (id: string, title: string) => void;
  onDelete: (id: string) => void;
  onClearAll: () => void;
}

function getModeIcon(mode: AssistantMode) {
  switch (mode) {
    case 'translate':
      return <Languages className="w-3.5 h-3.5 text-violet-400 shrink-0" />;
    case 'learn':
      return <BookOpen className="w-3.5 h-3.5 text-blue-400 shrink-0" />;
    case 'code':
      return <Code2 className="w-3.5 h-3.5 text-indigo-300 shrink-0" />;
    case 'chat':
    default:
      return <MessageSquare className="w-3.5 h-3.5 text-blue-300 shrink-0" />;
  }
}

function groupConversationsByDate(items: Conversation[]): Array<{ label: string; items: Conversation[] }> {
  const now = new Date();
  const startOfToday = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime();
  const startOfYesterday = startOfToday - 86_400_000;
  const startOfWeek = startOfToday - 7 * 86_400_000;

  const today: Conversation[] = [];
  const yesterday: Conversation[] = [];
  const week: Conversation[] = [];
  const older: Conversation[] = [];

  for (const conv of items) {
    if (conv.updatedAt >= startOfToday) {
      today.push(conv);
    } else if (conv.updatedAt >= startOfYesterday) {
      yesterday.push(conv);
    } else if (conv.updatedAt >= startOfWeek) {
      week.push(conv);
    } else {
      older.push(conv);
    }
  }

  return [
    { label: 'Имрӯз', items: today },
    { label: 'Дирӯз', items: yesterday },
    { label: 'Ҳафтаи охир', items: week },
    { label: 'Пештар', items: older },
  ].filter((g) => g.items.length > 0);
}

export const Sidebar: React.FC<SidebarProps> = ({
  conversations,
  activeId,
  isOpenMobile,
  onCloseMobile,
  onSelect,
  onNewChat,
  onRename,
  onDelete,
  onClearAll,
}) => {
  const [searchQuery, setSearchQuery] = useState('');
  const [editingId, setEditingId] = useState<string | null>(null);
  const [editTitle, setEditTitle] = useState('');
  const [confirmClear, setConfirmClear] = useState(false);

  const filtered = useMemo(() => {
    const q = searchQuery.trim().toLowerCase();
    const sorted = [...conversations].sort((a, b) => b.updatedAt - a.updatedAt);
    if (!q) return sorted;
    return sorted.filter(
      (c) =>
        c.title.toLowerCase().includes(q) ||
        c.messages.some((m) => m.text.toLowerCase().includes(q)),
    );
  }, [conversations, searchQuery]);

  const groups = useMemo(() => groupConversationsByDate(filtered), [filtered]);

  const startRename = (conv: Conversation, e: React.MouseEvent) => {
    e.stopPropagation();
    setEditingId(conv.id);
    setEditTitle(conv.title);
  };

  const commitRename = (id: string) => {
    const trimmed = editTitle.trim();
    if (trimmed) {
      onRename(id, trimmed);
    }
    setEditingId(null);
  };

  const sidebarContent = (
    <aside className="flex flex-col h-full w-[280px] bg-[#0B1022] border-r border-indigo-400/12 select-none">
      {/* Sidebar Header */}
      <div className="flex items-center justify-between px-4 h-16 border-b border-indigo-400/12 shrink-0">
        <div className="flex items-center gap-2.5 min-w-0">
          <BrandMark className="w-7 h-7 shrink-0" />
          <span className="text-[17px] font-bold tracking-tight text-white whitespace-nowrap">
            Дониш AI
          </span>
        </div>
        <button
          type="button"
          onClick={onCloseMobile}
          className="lg:hidden p-2 rounded-lg text-slate-400 hover:text-white hover:bg-indigo-500/15 transition-colors cursor-pointer"
          aria-label="Пӯшидани меню"
        >
          <X className="w-4 h-4" />
        </button>
      </div>

      {/* Primary New Chat + Search */}
      <div className="p-3.5 space-y-2.5 shrink-0">
        <button
          type="button"
          onClick={() => {
            onNewChat();
            onCloseMobile();
          }}
          className="w-full flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-gradient-to-r from-blue-600 to-violet-600 hover:from-blue-500 hover:to-violet-500 shadow-sm shadow-indigo-950/60 transition-all whitespace-nowrap cursor-pointer"
        >
          <Plus className="w-4 h-4 shrink-0" />
          <span>Суҳбати нав</span>
        </button>

        <div className="relative">
          <Search className="w-3.5 h-3.5 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" />
          <input
            type="text"
            value={searchQuery}
            onChange={(e) => setSearchQuery(e.target.value)}
            placeholder="Ҷустуҷӯ дар таърих..."
            className="w-full pl-8 pr-3 py-2 text-xs rounded-lg bg-[#111833] border border-indigo-400/15 text-slate-200 placeholder:text-slate-500 focus:outline-none focus:border-blue-500/60 transition-colors"
          />
        </div>
      </div>

      {/* Conversation List */}
      <div className="flex-1 overflow-y-auto px-2.5 pb-3 space-y-4">
        {groups.length === 0 ? (
          <div className="px-3 py-8 text-center">
            <p className="text-xs text-slate-400 leading-relaxed">
              {searchQuery.trim()
                ? 'Ягон суҳбати мувофиқ ёфт нашуд.'
                : 'Таърихи суҳбатҳо ҳанӯз холӣ аст. Суҳбати аввалини худро оғоз кунед.'}
            </p>
          </div>
        ) : (
          groups.map((group) => (
            <div key={group.label}>
              <div className="px-2.5 pb-1.5 text-[11px] font-medium text-slate-400/90">
                {group.label}
              </div>
              <div className="space-y-0.5">
                {group.items.map((conv) => {
                  const isActive = conv.id === activeId;
                  const isEditing = editingId === conv.id;

                  return (
                    <div
                      key={conv.id}
                      onClick={() => {
                        if (!isEditing) {
                          onSelect(conv.id);
                          onCloseMobile();
                        }
                      }}
                      className={`group flex items-center gap-2.5 px-2.5 py-2 rounded-lg text-sm transition-colors cursor-pointer ${
                        isActive
                          ? 'bg-indigo-500/18 text-white border border-indigo-400/25'
                          : 'text-slate-300 hover:bg-[#121936] hover:text-white border border-transparent'
                      }`}
                    >
                      {getModeIcon(conv.mode)}

                      {isEditing ? (
                        <div
                          className="flex items-center gap-1 flex-1 min-w-0"
                          onClick={(e) => e.stopPropagation()}
                        >
                          <input
                            type="text"
                            value={editTitle}
                            onChange={(e) => setEditTitle(e.target.value)}
                            onKeyDown={(e) => {
                              if (e.key === 'Enter') commitRename(conv.id);
                              if (e.key === 'Escape') setEditingId(null);
                            }}
                            autoFocus
                            className="w-full px-1.5 py-0.5 text-xs bg-[#080C18] border border-blue-500/60 rounded text-white focus:outline-none"
                          />
                          <button
                            type="button"
                            onClick={() => commitRename(conv.id)}
                            className="p-1 text-emerald-400 hover:text-emerald-300 cursor-pointer"
                            aria-label="Сабт"
                          >
                            <Check className="w-3.5 h-3.5" />
                          </button>
                        </div>
                      ) : (
                        <>
                          <span className="flex-1 truncate text-[13px] font-medium">
                            {conv.title}
                          </span>
                          <div className="hidden group-hover:flex items-center gap-0.5 shrink-0">
                            <button
                              type="button"
                              onClick={(e) => startRename(conv, e)}
                              className="p-1 rounded text-slate-400 hover:text-blue-300 hover:bg-indigo-500/20 transition-colors cursor-pointer"
                              aria-label="Иваз кардани ном"
                            >
                              <Pencil className="w-3 h-3" />
                            </button>
                            <button
                              type="button"
                              onClick={(e) => {
                                e.stopPropagation();
                                onDelete(conv.id);
                              }}
                              className="p-1 rounded text-slate-400 hover:text-rose-400 hover:bg-rose-500/15 transition-colors cursor-pointer"
                              aria-label="Нест кардан"
                            >
                              <Trash2 className="w-3 h-3" />
                            </button>
                          </div>
                        </>
                      )}
                    </div>
                  );
                })}
              </div>
            </div>
          ))
        )}
      </div>

      {/* Footer Install & Clear History */}
      <div className="p-3 border-t border-indigo-400/12 shrink-0 space-y-2">
        <PWAInstallButton variant="sidebar" />
        {conversations.length > 0 && (
          confirmClear ? (
            <div className="flex items-center justify-between gap-2 px-2 py-1.5 rounded-lg bg-rose-950/35 border border-rose-500/25">
              <span className="text-xs text-rose-200">Ҳамаро тоза кунем?</span>
              <div className="flex items-center gap-1.5 shrink-0">
                <button
                  type="button"
                  onClick={() => {
                    onClearAll();
                    setConfirmClear(false);
                  }}
                  className="px-2 py-1 text-xs font-medium rounded bg-rose-600 hover:bg-rose-500 text-white cursor-pointer"
                >
                  Бале
                </button>
                <button
                  type="button"
                  onClick={() => setConfirmClear(false)}
                  className="px-2 py-1 text-xs font-medium rounded text-slate-300 hover:text-white cursor-pointer"
                >
                  Не
                </button>
              </div>
            </div>
          ) : (
            <button
              type="button"
              onClick={() => setConfirmClear(true)}
              className="w-full flex items-center justify-center gap-2 px-3 py-2 rounded-lg text-xs font-medium text-slate-400 hover:text-rose-300 hover:bg-rose-500/10 transition-colors cursor-pointer"
            >
              <Trash2 className="w-3.5 h-3.5" />
              <span>Тоза кардани таърих</span>
            </button>
          )
        )}
      </div>
    </aside>
  );

  return (
    <>
      {/* Desktop persistent sidebar */}
      <div className="hidden lg:block h-full shrink-0">{sidebarContent}</div>

      {/* Mobile slide-over drawer */}
      {isOpenMobile && (
        <div className="fixed inset-0 z-50 lg:hidden flex">
          <div
            className="fixed inset-0 bg-black/65 backdrop-blur-xs"
            onClick={onCloseMobile}
            aria-hidden="true"
          />
          <div className="relative z-10 h-full">{sidebarContent}</div>
        </div>
      )}
    </>
  );
};import React, { useEffect, useRef, useState } from 'react';
import {
  AlertCircle,
  ArrowUpRight,
  BookOpen,
  Check,
  Code2,
  Copy,
  Languages,
  MessageSquare,
  RotateCcw,
} from 'lucide-react';
import type { AssistantMode, ChatMessage } from '../types/chat';
import { MODE_METADATA } from '../constants/modes';
import { MarkdownRenderer } from './MarkdownRenderer';
import { BrandMark } from './BrandMark';

interface MessageListProps {
  mode: AssistantMode;
  messages: ChatMessage[];
  isStreaming: boolean;
  onSelectStarter: (prompt: string) => void;
  onRegenerate: () => void;
}

function formatTime(ts: number): string {
  try {
    return new Date(ts).toLocaleTimeString('tg-TJ', {
      hour: '2-digit',
      minute: '2-digit',
    });
  } catch {
    return '';
  }
}

function getModeHeroIcon(mode: AssistantMode) {
  switch (mode) {
    case 'translate':
      return <Languages className="w-5 h-5 text-violet-300" />;
    case 'learn':
      return <BookOpen className="w-5 h-5 text-blue-300" />;
    case 'code':
      return <Code2 className="w-5 h-5 text-indigo-300" />;
    case 'chat':
    default:
      return <MessageSquare className="w-5 h-5 text-blue-300" />;
  }
}

export const MessageList: React.FC<MessageListProps> = ({
  mode,
  messages,
  isStreaming,
  onSelectStarter,
  onRegenerate,
}) => {
  const bottomRef = useRef<HTMLDivElement>(null);
  const [copiedMsgId, setCopiedMsgId] = useState<string | null>(null);

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: isStreaming ? 'auto' : 'smooth' });
  }, [messages, isStreaming]);

  const handleCopyMessage = async (id: string, text: string) => {
    try {
      await navigator.clipboard.writeText(text);
      setCopiedMsgId(id);
      setTimeout(() => setCopiedMsgId(null), 1800);
    } catch {
      // Clipboard API unavailable
    }
  };

  if (messages.length === 0) {
    const meta = MODE_METADATA[mode];
    return (
      <div className="flex-1 overflow-y-auto px-4 sm:px-8 py-8 flex items-center justify-center">
        <div className="w-full max-w-3xl mx-auto">
          <div className="flex flex-col items-center text-center mb-8">
            <div className="w-12 h-12 rounded-2xl bg-[#111833] border border-indigo-400/20 flex items-center justify-center mb-4">
              {getModeHeroIcon(mode)}
            </div>
            <h1 className="text-2xl sm:text-3xl font-bold text-white tracking-tight text-balance max-w-xl">
              {meta.headline}
            </h1>
            <p className="mt-2.5 text-sm sm:text-[15px] text-slate-300/90 max-w-lg leading-relaxed">
              {meta.description}
            </p>
          </div>

          <div className="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            {meta.starters.map((starter) => (
              <button
                key={starter.title}
                type="button"
                onClick={() => onSelectStarter(starter.prompt)}
                className="group text-left p-4 rounded-xl bg-[#0F152A] hover:bg-[#141D38] border border-indigo-400/14 hover:border-violet-400/35 transition-all cursor-pointer"
              >
                <div className="flex items-start justify-between gap-2">
                  <span className="text-sm font-semibold text-white group-hover:text-blue-200 transition-colors">
                    {starter.title}
                  </span>
                  <ArrowUpRight className="w-4 h-4 text-slate-500 group-hover:text-violet-300 shrink-0 transition-transform group-hover:translate-x-0.5 group-hover:-translate-y-0.5" />
                </div>
                <p className="mt-1.5 text-xs text-slate-400 line-clamp-2 leading-relaxed">
                  {starter.prompt}
                </p>
              </button>
            ))}
          </div>
        </div>
      </div>
    );
  }

  return (
    <div className="flex-1 overflow-y-auto px-4 sm:px-8 py-6">
      <div className="max-w-3xl mx-auto space-y-6">
        {messages.map((msg, idx) => {
          const isUser = msg.role === 'user';
          const isLastModel = !isUser && idx === messages.length - 1;

          if (isUser) {
            return (
              <div key={msg.id} className="flex justify-end">
                <div className="max-w-[85%] sm:max-w-[75%] space-y-2">
                  {msg.attachments && msg.attachments.length > 0 && (
                    <div className="flex flex-wrap justify-end gap-2">
                      {msg.attachments.map((att) => (
                        <img
                          key={att.id}
                          src={att.previewUrl}
                          alt={att.name}
                          referrerPolicy="no-referrer"
                          className="max-h-48 rounded-xl border border-indigo-400/25 object-cover"
                        />
                      ))}
                    </div>
                  )}
                  <div className="px-4 py-3 rounded-2xl rounded-tr-sm bg-gradient-to-br from-blue-600/28 to-violet-600/28 border border-indigo-400/25 text-slate-50 text-[15px] leading-relaxed whitespace-pre-wrap break-words">
                    {msg.text}
                  </div>
                  <div className="flex justify-end text-[11px] text-slate-500 tabular-nums px-1">
                    {formatTime(msg.timestamp)}
                  </div>
                </div>
              </div>
            );
          }

          return (
            <div key={msg.id} className="flex items-start gap-3.5">
              <div className="mt-0.5 shrink-0">
                <BrandMark className="w-7 h-7" />
              </div>
              <div className="flex-1 min-w-0">
                <div className="flex items-center gap-2 text-xs text-slate-400 mb-1.5">
                  <span className="font-semibold text-slate-200">Дониш AI</span>
                  <span aria-hidden="true">·</span>
                  <span className="tabular-nums">{formatTime(msg.timestamp)}</span>
                </div>

                {msg.isError ? (
                  <div className="p-4 rounded-xl bg-rose-950/30 border border-rose-500/30 text-rose-200 text-sm flex items-start gap-3">
                    <AlertCircle className="w-4 h-4 text-rose-400 shrink-0 mt-0.5" />
                    <div className="space-y-2 flex-1">
                      <p>{msg.text}</p>
                      <button
                        type="button"
                        onClick={onRegenerate}
                        className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 text-xs font-medium text-rose-100 transition-colors cursor-pointer"
                      >
                        <RotateCcw className="w-3.5 h-3.5" />
                        <span>Аз нав кӯшиш кардан</span>
                      </button>
                    </div>
                  </div>
                ) : msg.text ? (
                  <MarkdownRenderer content={msg.text} />
                ) : (
                  <div className="py-2 flex items-center gap-2 text-sm text-slate-400">
                    <span className="inline-block w-2 h-4 bg-violet-400/80 rounded-xs animate-pulse" />
                    <span>Ҷавоб омода шуда истодааст...</span>
                  </div>
                )}

                {!msg.isError && msg.text && !(isStreaming && isLastModel) && (
                  <div className="mt-2.5 flex items-center gap-2">
                    <button
                      type="button"
                      onClick={() => handleCopyMessage(msg.id, msg.text)}
                      className="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-medium text-slate-400 hover:text-slate-100 hover:bg-[#141C36] transition-colors cursor-pointer"
                    >
                      {copiedMsgId === msg.id ? (
                        <>
                          <Check className="w-3.5 h-3.5 text-emerald-400" />
                          <span className="text-emerald-300">Нусха шуд</span>
                        </>
                      ) : (
                        <>
                          <Copy className="w-3.5 h-3.5" />
                          <span>Нусхабардорӣ</span>
                        </>
                      )}
                    </button>

                    {isLastModel && (
                      <button
                        type="button"
                        onClick={onRegenerate}
                        className="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-medium text-slate-400 hover:text-slate-100 hover:bg-[#141C36] transition-colors cursor-pointer"
                      >
                        <RotateCcw className="w-3.5 h-3.5" />
                        <span>Аз нав сохтан</span>
                      </button>
                    )}
                  </div>
                )}
              </div>
            </div>
          );
        })}
        <div ref={bottomRef} />
      </div>
    </div>
  );
};import React, { useRef, useState } from 'react';
import { ArrowLeftRight, ArrowUp, ImagePlus, Square, X } from 'lucide-react';
import type { AssistantMode, Attachment, TranslationConfig, TranslationStyle } from '../types/chat';
import { MODE_METADATA, TARGET_LANGUAGES, TRANSLATION_LANGUAGES } from '../constants/modes';

interface ComposerProps {
  mode: AssistantMode;
  isStreaming: boolean;
  translationConfig: TranslationConfig;
  onChangeTranslationConfig: (cfg: TranslationConfig) => void;
  onSend: (text: string, attachments: Attachment[]) => void;
  onStop: () => void;
}

export const Composer: React.FC<ComposerProps> = ({
  mode,
  isStreaming,
  translationConfig,
  onChangeTranslationConfig,
  onSend,
  onStop,
}) => {
  const [text, setText] = useState('');
  const [attachments, setAttachments] = useState<Attachment[]>([]);
  const [uploadError, setUploadError] = useState<string | null>(null);
  const textareaRef = useRef<HTMLTextAreaElement>(null);
  const fileInputRef = useRef<HTMLInputElement>(null);

  const meta = MODE_METADATA[mode];

  const adjustHeight = () => {
    const el = textareaRef.current;
    if (!el) return;
    el.style.height = 'auto';
    el.style.height = `${Math.min(el.scrollHeight, 200)}px`;
  };

  const handleSubmit = () => {
    const trimmed = text.trim();
    if ((!trimmed && attachments.length === 0) || isStreaming) return;
    onSend(trimmed, attachments);
    setText('');
    setAttachments([]);
    setUploadError(null);
    if (textareaRef.current) {
      textareaRef.current.style.height = 'auto';
    }
  };

  const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleSubmit();
    }
  };

  const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const files = e.target.files;
    if (!files || files.length === 0) return;
    setUploadError(null);

    const file = files[0];
    if (!file.type.startsWith('image/')) {
      setUploadError('Танҳо файлҳои тасвирӣ (PNG, JPG, WebP) дастгирӣ мешаванд.');
      e.target.value = '';
      return;
    }

    if (file.size > 5 * 1024 * 1024) {
      setUploadError('Андозаи тасвир набояд аз 5 МБ зиёд бошад.');
      e.target.value = '';
      return;
    }

    const reader = new FileReader();
    reader.onload = () => {
      const result = typeof reader.result === 'string' ? reader.result : '';
      const base64 = result.split(',')[1] || '';
      if (base64) {
        setAttachments((prev) => [
          ...prev.slice(0, 2),
          {
            id: `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
            name: file.name,
            mimeType: file.type,
            data: base64,
            previewUrl: result,
          },
        ]);
      }
    };
    reader.readAsDataURL(file);
    e.target.value = '';
  };

  const swapLanguages = () => {
    const nextSource = translationConfig.targetLang;
    const nextTarget =
      translationConfig.sourceLang === 'Худкор' ? 'Тоҷикӣ' : translationConfig.sourceLang;
    if (nextSource !== nextTarget) {
      onChangeTranslationConfig({
        ...translationConfig,
        sourceLang: nextSource,
        targetLang: nextTarget,
      });
    }
  };

  const canSend = (text.trim().length > 0 || attachments.length > 0) && !isStreaming;

  return (
    <div className="px-3 sm:px-8 pb-[max(1rem,env(safe-area-inset-bottom))] pt-2 shrink-0">
      <div className="max-w-3xl mx-auto">
        {/* Contextual Translation Toolbar */}
        {mode === 'translate' && (
          <div className="mb-2.5 flex flex-wrap items-center justify-between gap-2 px-3.5 py-2 rounded-xl bg-[#0F152A] border border-indigo-400/15">
            <div className="flex items-center gap-2 flex-wrap">
              <select
                value={translationConfig.sourceLang}
                onChange={(e) =>
                  onChangeTranslationConfig({ ...translationConfig, sourceLang: e.target.value })
                }
                aria-label="Забони манбаъ"
                className="px-2.5 py-1 rounded-lg bg-[#161E3B] border border-indigo-400/20 text-xs font-medium text-slate-200 focus:outline-none focus:border-blue-500/60 cursor-pointer"
              >
                {TRANSLATION_LANGUAGES.map((lang) => (
                  <option key={lang} value={lang}>
                    {lang}
                  </option>
                ))}
              </select>

              <button
                type="button"
                onClick={swapLanguages}
                className="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-indigo-500/20 transition-colors cursor-pointer"
                aria-label="Иваз кардани самти тарҷума"
              >
                <ArrowLeftRight className="w-3.5 h-3.5" />
              </button>

              <select
                value={translationConfig.targetLang}
                onChange={(e) =>
                  onChangeTranslationConfig({ ...translationConfig, targetLang: e.target.value })
                }
                aria-label="Забони ҳадаф"
                className="px-2.5 py-1 rounded-lg bg-[#161E3B] border border-indigo-400/20 text-xs font-medium text-blue-200 focus:outline-none focus:border-blue-500/60 cursor-pointer"
              >
                {TARGET_LANGUAGES.map((lang) => (
                  <option key={lang} value={lang}>
                    {lang}
                  </option>
                ))}
              </select>
            </div>

            <div className="flex items-center gap-1 p-0.5 rounded-lg bg-[#090D1C] border border-indigo-400/12">
              {(
                [
                  { id: 'natural', label: 'Равон' },
                  { id: 'literary', label: 'Адабӣ' },
                  { id: 'detailed', label: 'Бо тавзеҳ' },
                ] as Array<{ id: TranslationStyle; label: string }>
              ).map((item) => (
                <button
                  key={item.id}
                  type="button"
                  onClick={() =>
                    onChangeTranslationConfig({ ...translationConfig, style: item.id })
                  }
                  className={`px-2.5 py-1 rounded-md text-xs font-medium transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
                    translationConfig.style === item.id
                      ? 'bg-indigo-500/28 text-white'
                      : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  {item.label}
                </button>
              ))}
            </div>
          </div>
        )}

        {/* Main Input Box */}
        <div className="rounded-2xl bg-[#0F152A] border border-indigo-400/20 focus-within:border-blue-500/55 transition-colors shadow-lg shadow-black/25">
          {attachments.length > 0 && (
            <div className="px-4 pt-3 flex flex-wrap gap-2">
              {attachments.map((att) => (
                <div
                  key={att.id}
                  className="relative group rounded-lg overflow-hidden border border-indigo-400/25 bg-[#090D1C]"
                >
                  <img
                    src={att.previewUrl}
                    alt={att.name}
                    referrerPolicy="no-referrer"
                    className="h-16 w-16 object-cover"
                  />
                  <button
                    type="button"
                    onClick={() =>
                      setAttachments((prev) => prev.filter((item) => item.id !== att.id))
                    }
                    className="absolute top-1 right-1 p-0.5 rounded-full bg-black/75 text-white hover:bg-rose-600 transition-colors cursor-pointer"
                    aria-label="Ҳазфи тасвир"
                  >
                    <X className="w-3 h-3" />
                  </button>
                </div>
              ))}
            </div>
          )}

          {uploadError && (
            <div className="px-4 pt-2.5 text-xs text-rose-300">{uploadError}</div>
          )}

          <div className="px-4 pt-3 pb-2">
            <textarea
              ref={textareaRef}
              rows={1}
              value={text}
              onChange={(e) => {
                setText(e.target.value);
                adjustHeight();
              }}
              onKeyDown={handleKeyDown}
              placeholder={meta.placeholder}
              className="w-full resize-none bg-transparent text-[15px] text-white placeholder:text-slate-500 focus:outline-none leading-relaxed max-h-[200px]"
            />
          </div>

          <div className="flex items-center justify-between px-3 pb-2.5 pt-1">
            <div className="flex items-center gap-2">
              <input
                ref={fileInputRef}
                type="file"
                accept="image/png,image/jpeg,image/webp,image/gif"
                onChange={handleFileChange}
                className="hidden"
              />
              <button
                type="button"
                onClick={() => fileInputRef.current?.click()}
                className="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-medium text-slate-400 hover:text-blue-200 hover:bg-indigo-500/15 transition-colors cursor-pointer"
                aria-label="Замимаи тасвир"
              >
                <ImagePlus className="w-4 h-4" />
                <span className="hidden sm:inline">Тасвир</span>
              </button>
              <span className="hidden sm:inline text-[11px] text-slate-500">
                Enter — фиристодан · Shift+Enter — сатри нав
              </span>
            </div>

            {isStreaming ? (
              <button
                type="button"
                onClick={onStop}
                className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold text-white bg-rose-600/90 hover:bg-rose-500 transition-colors whitespace-nowrap shrink-0 cursor-pointer"
              >
                <Square className="w-3.5 h-3.5 fill-current" />
                <span>Қатъ</span>
              </button>
            ) : (
              <button
                type="button"
                onClick={handleSubmit}
                disabled={!canSend}
                className={`inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold transition-all whitespace-nowrap shrink-0 ${
                  canSend
                    ? 'bg-gradient-to-r from-blue-600 to-violet-600 hover:from-blue-500 hover:to-violet-500 text-white cursor-pointer'
                    : 'bg-[#17203F] text-slate-500 cursor-not-allowed'
                }`}
              >
                <span>Фиристодан</span>
                <ArrowUp className="w-3.5 h-3.5" />
              </button>
            )}
          </div>
        </div>
      </div>
    </div>
  );
};import React, { useCallback, useEffect, useMemo, useRef, useState } from 'react';
import { BookOpen, Code2, Languages, Menu, MessageSquare, Plus } from 'lucide-react';
import type { AssistantMode, Attachment, ChatMessage, Conversation, TranslationConfig } from './types/chat';
import { DEFAULT_TRANSLATION_CONFIG, MODE_METADATA, MODE_ORDER } from './constants/modes';
import { Sidebar } from './components/Sidebar';
import { MessageList } from './components/MessageList';
import { Composer } from './components/Composer';
import { PWAInstallButton } from './components/PWAInstallButton';
import { OfflineBanner } from './components/OfflineBanner';

const STORAGE_KEY = 'donish_ai_conversations_v1';

function generateId(): string {
  if (typeof crypto !== 'undefined' && typeof crypto.randomUUID === 'function') {
    return crypto.randomUUID();
  }
  return `${Date.now()}-${Math.random().toString(36).slice(2, 9)}`;
}

function loadConversations(): Conversation[] {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return [];
    const parsed = JSON.parse(raw);
    return Array.isArray(parsed) ? parsed : [];
  } catch {
    return [];
  }
}

function saveConversations(items: Conversation[]): void {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
  } catch {
    // Strip heavy base64 attachments if localStorage quota is exceeded
    try {
      const compact = items.map((c) => ({
        ...c,
        messages: c.messages.map((m) => ({
          ...m,
          attachments: undefined,
        })),
      }));
      localStorage.setItem(STORAGE_KEY, JSON.stringify(compact));
    } catch {
      // Ignore storage failure
    }
  }
}

function getModeTabIcon(mode: AssistantMode) {
  switch (mode) {
    case 'translate':
      return <Languages className="w-3.5 h-3.5 shrink-0" />;
    case 'learn':
      return <BookOpen className="w-3.5 h-3.5 shrink-0" />;
    case 'code':
      return <Code2 className="w-3.5 h-3.5 shrink-0" />;
    case 'chat':
    default:
      return <MessageSquare className="w-3.5 h-3.5 shrink-0" />;
  }
}

export default function App() {
  const [conversations, setConversations] = useState<Conversation[]>(() => loadConversations());
  const [activeId, setActiveId] = useState<string | null>(() => {
    const loaded = loadConversations();
    if (loaded.length === 0) return null;
    const latest = [...loaded].sort((a, b) => b.updatedAt - a.updatedAt)[0];
    return latest?.id || null;
  });
  const [draftMode, setDraftMode] = useState<AssistantMode>('chat');
  const [translationConfig, setTranslationConfig] = useState<TranslationConfig>(DEFAULT_TRANSLATION_CONFIG);
  const [isStreaming, setIsStreaming] = useState(false);
  const [isSidebarOpen, setIsSidebarOpen] = useState(false);

  const abortControllerRef = useRef<AbortController | null>(null);

  useEffect(() => {
    saveConversations(conversations);
  }, [conversations]);

  const activeConversation = useMemo(
    () => conversations.find((c) => c.id === activeId) || null,
    [conversations, activeId],
  );

  const currentMode: AssistantMode = activeConversation ? activeConversation.mode : draftMode;
  const currentTranslationConfig = activeConversation?.translationConfig || translationConfig;

  const handleModeChange = (nextMode: AssistantMode) => {
    if (isStreaming) return;
    if (activeConversation) {
      setConversations((prev) =>
        prev.map((c) =>
          c.id === activeConversation.id
            ? { ...c, mode: nextMode, updatedAt: Date.now() }
            : c,
        ),
      );
    } else {
      setDraftMode(nextMode);
    }
  };

  const handleTranslationConfigChange = (cfg: TranslationConfig) => {
    setTranslationConfig(cfg);
    if (activeConversation) {
      setConversations((prev) =>
        prev.map((c) =>
          c.id === activeConversation.id ? { ...c, translationConfig: cfg } : c,
        ),
      );
    }
  };

  const handleNewChat = () => {
    if (isStreaming) {
      abortControllerRef.current?.abort();
      setIsStreaming(false);
    }
    setActiveId(null);
  };

  const handleDeleteConversation = (id: string) => {
    if (id === activeId && isStreaming) {
      abortControllerRef.current?.abort();
      setIsStreaming(false);
    }
    setConversations((prev) => prev.filter((c) => c.id !== id));
    if (activeId === id) {
      setActiveId(null);
    }
  };

  const handleRenameConversation = (id: string, title: string) => {
    setConversations((prev) =>
      prev.map((c) => (c.id === id ? { ...c, title } : c)),
    );
  };

  const handleClearAll = () => {
    if (isStreaming) {
      abortControllerRef.current?.abort();
      setIsStreaming(false);
    }
    setConversations([]);
    setActiveId(null);
  };

  const handleStopStreaming = () => {
    abortControllerRef.current?.abort();
    abortControllerRef.current = null;
    setIsStreaming(false);
  };

  const fetchAutoTitle = useCallback(async (convId: string, firstPrompt: string, mode: AssistantMode) => {
    try {
      const res = await fetch('/api/chat/title', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ prompt: firstPrompt, mode }),
      });
      if (!res.ok) return;
      const data = (await res.json()) as { title?: string };
      if (data?.title) {
        setConversations((prev) =>
          prev.map((c) => (c.id === convId ? { ...c, title: data.title! } : c)),
        );
      }
    } catch {
      // Keep fallback truncated title
    }
  }, []);

  const streamAssistantReply = useCallback(
    async (
      convId: string,
      historyMessages: ChatMessage[],
      mode: AssistantMode,
      transCfg: TranslationConfig,
      assistantMsgId: string,
      isFirstTurn: boolean,
      firstUserText: string,
    ) => {
      const controller = new AbortController();
      abortControllerRef.current = controller;
      setIsStreaming(true);

      try {
        const payload = {
          mode,
          translationConfig: transCfg,
          messages: historyMessages
            .filter((m) => !m.isError)
            .map((m) => ({
              role: m.role,
              text: m.text,
              attachments: m.attachments?.map((a) => ({
                name: a.name,
                mimeType: a.mimeType,
                data: a.data,
              })),
            })),
        };

        const response = await fetch('/api/chat/stream', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload),
          signal: controller.signal,
        });

        if (!response.ok) {
          let errMessage = 'Дархост ба сервер бо хатогӣ анҷом ёфт.';
          try {
            const errJson = (await response.json()) as { error?: string };
            if (errJson?.error) errMessage = errJson.error;
          } catch {
            // Use default message
          }
          setConversations((prev) =>
            prev.map((c) =>
              c.id === convId
                ? {
                    ...c,
                    messages: c.messages.map((m) =>
                      m.id === assistantMsgId ? { ...m, text: errMessage, isError: true } : m,
                    ),
                  }
                : c,
            ),
          );
          return;
        }

        const reader = response.body?.getReader();
        if (!reader) {
          throw new Error('Маҷрои маълумот дастрас нест.');
        }

        const decoder = new TextDecoder('utf-8');
        let buffer = '';
        let accumulated = '';

        while (true) {
          const { done, value } = await reader.read();
          if (value) {
            buffer += decoder.decode(value, { stream: !done });
          } else if (done) {
            buffer += decoder.decode();
          }

          const lines = buffer.split('\n');
          buffer = done ? '' : lines.pop() || '';

          for (const line of lines) {
            const trimmed = line.trim();
            if (!trimmed.startsWith('data:')) continue;
            const jsonStr = trimmed.slice(5).trim();
            if (!jsonStr) continue;

            try {
              const parsed = JSON.parse(jsonStr) as { text?: string; error?: string; done?: boolean };
              if (parsed.error) {
                setConversations((prev) =>
                  prev.map((c) =>
                    c.id === convId
                      ? {
                          ...c,
                          messages: c.messages.map((m) =>
                            m.id === assistantMsgId
                              ? { ...m, text: parsed.error!, isError: true }
                              : m,
                          ),
                        }
                      : c,
                  ),
                );
                return;
              }
              if (parsed.text) {
                accumulated += parsed.text;
                const snapshot = accumulated;
                setConversations((prev) =>
                  prev.map((c) =>
                    c.id === convId
                      ? {
                          ...c,
                          updatedAt: Date.now(),
                          messages: c.messages.map((m) =>
                            m.id === assistantMsgId ? { ...m, text: snapshot } : m,
                          ),
                        }
                      : c,
                  ),
                );
              }
            } catch {
              // Ignore incomplete JSON line
            }
          }

          if (done) break;
        }

        if (!accumulated.trim()) {
          setConversations((prev) =>
            prev.map((c) =>
              c.id === convId
                ? {
                    ...c,
                    messages: c.messages.map((m) =>
                      m.id === assistantMsgId && !m.isError
                        ? {
                            ...m,
                            text: 'Ҷавоб аз сервер гирифта нашуд. Лутфан боз як бор кӯшиш кунед.',
                            isError: true,
                          }
                        : m,
                    ),
                  }
                : c,
            ),
          );
          return;
        }

        if (isFirstTurn && firstUserText.trim()) {
          void fetchAutoTitle(convId, firstUserText, mode);
        }
      } catch (err) {
        const isAbort = err instanceof DOMException && err.name === 'AbortError';
        if (!isAbort) {
          setConversations((prev) =>
            prev.map((c) =>
              c.id === convId
                ? {
                    ...c,
                    messages: c.messages.map((m) =>
                      m.id === assistantMsgId
                        ? {
                            ...m,
                            text:
                              m.text ||
                              'Пайваст бо сервер қатъ шуд. Лутфан бори дигар кӯшиш кунед.',
                            isError: !m.text,
                          }
                        : m,
                    ),
                  }
                : c,
            ),
          );
        }
      } finally {
        abortControllerRef.current = null;
        setIsStreaming(false);
      }
    },
    [fetchAutoTitle],
  );

  const handleSendMessage = (text: string, attachments: Attachment[] = []) => {
    if (isStreaming) return;
    const now = Date.now();
    const userMsg: ChatMessage = {
      id: generateId(),
      role: 'user',
      text: text || (attachments.length > 0 ? 'Ин тасвирро таҳлил кун.' : ''),
      timestamp: now,
      attachments: attachments.length > 0 ? attachments : undefined,
    };
    const assistantMsg: ChatMessage = {
      id: generateId(),
      role: 'model',
      text: '',
      timestamp: now + 1,
    };

    if (activeConversation) {
      const nextHistory = [...activeConversation.messages, userMsg];
      const isFirstTurn = activeConversation.messages.length === 0;
      setConversations((prev) =>
        prev.map((c) =>
          c.id === activeConversation.id
            ? {
                ...c,
                updatedAt: now,
                messages: [...nextHistory, assistantMsg],
              }
            : c,
        ),
      );
      void streamAssistantReply(
        activeConversation.id,
        nextHistory,
        activeConversation.mode,
        activeConversation.translationConfig || translationConfig,
        assistantMsg.id,
        isFirstTurn,
        userMsg.text,
      );
    } else {
      const newId = generateId();
      const fallbackTitle =
        userMsg.text.length > 38 ? `${userMsg.text.slice(0, 38)}...` : userMsg.text;
      const newConv: Conversation = {
        id: newId,
        title: fallbackTitle || 'Суҳбати нав',
        mode: draftMode,
        messages: [userMsg, assistantMsg],
        createdAt: now,
        updatedAt: now,
        translationConfig,
      };
      setConversations((prev) => [newConv, ...prev]);
      setActiveId(newId);
      void streamAssistantReply(
        newId,
        [userMsg],
        draftMode,
        translationConfig,
        assistantMsg.id,
        true,
        userMsg.text,
      );
    }
  };

  const handleRegenerate = () => {
    if (!activeConversation || isStreaming) return;
    const msgs = activeConversation.messages;
    if (msgs.length === 0) return;

    const lastMsg = msgs[msgs.length - 1];
    const trimmedHistory = lastMsg.role === 'model' ? msgs.slice(0, -1) : msgs;
    if (trimmedHistory.length === 0) return;

    const newAssistantMsg: ChatMessage = {
      id: generateId(),
      role: 'model',
      text: '',
      timestamp: Date.now(),
    };

    setConversations((prev) =>
      prev.map((c) =>
        c.id === activeConversation.id
          ? {
              ...c,
              updatedAt: Date.now(),
              messages: [...trimmedHistory, newAssistantMsg],
            }
          : c,
      ),
    );

    void streamAssistantReply(
      activeConversation.id,
      trimmedHistory,
      activeConversation.mode,
      activeConversation.translationConfig || translationConfig,
      newAssistantMsg.id,
      false,
      '',
    );
  };

  return (
    <div className="flex h-[100dvh] w-full overflow-hidden bg-[#080C18] text-[#EDF2FF]">
      {/* Subtle atmospheric radial glow in deep blue/violet */}
      <div
        className="pointer-events-none fixed inset-0 overflow-hidden"
        aria-hidden="true"
      >
        <div className="absolute -top-40 right-1/4 w-[520px] h-[520px] rounded-full bg-blue-600/8 blur-[120px]" />
        <div className="absolute bottom-0 left-1/3 w-[480px] h-[480px] rounded-full bg-violet-600/8 blur-[120px]" />
      </div>

      <Sidebar
        conversations={conversations}
        activeId={activeId}
        isOpenMobile={isSidebarOpen}
        onCloseMobile={() => setIsSidebarOpen(false)}
        onSelect={(id) => {
          if (!isStreaming) setActiveId(id);
        }}
        onNewChat={handleNewChat}
        onRename={handleRenameConversation}
        onDelete={handleDeleteConversation}
        onClearAll={handleClearAll}
      />

      {/* Main Workspace */}
      <div className="relative z-10 flex flex-col flex-1 min-w-0 h-full">
        {/* Top Bar */}
        <header className="h-16 pt-[env(safe-area-inset-top)] px-3 sm:px-6 border-b border-indigo-400/12 bg-[#080C18]/85 backdrop-blur-md flex items-center justify-between gap-2 sm:gap-4 shrink-0">
          {/* Left Zone: Mobile menu + Context Title */}
          <div className="flex items-center gap-2.5 min-w-0">
            <button
              type="button"
              onClick={() => setIsSidebarOpen(true)}
              className="lg:hidden p-2 rounded-lg text-slate-300 hover:text-white hover:bg-indigo-500/15 transition-colors cursor-pointer min-w-[40px] min-h-[40px] flex items-center justify-center"
              aria-label="Кушодани таърихи суҳбат"
            >
              <Menu className="w-5 h-5" />
            </button>
            <span className="hidden md:inline text-sm font-semibold text-slate-100 truncate max-w-[220px]">
              {activeConversation ? activeConversation.title : 'Суҳбати нав'}
            </span>
          </div>

          {/* Center Zone: Segmented Mode Tabs */}
          <div
            className="flex items-center gap-1 p-1 rounded-xl bg-[#0F152A] border border-indigo-400/15 overflow-x-auto max-w-full"
            role="tablist"
            aria-label="Реҷаҳои ёвар"
          >
            {MODE_ORDER.map((modeId) => {
              const meta = MODE_METADATA[modeId];
              const isSelected = currentMode === modeId;
              return (
                <button
                  key={modeId}
                  type="button"
                  role="tab"
                  aria-selected={isSelected}
                  disabled={isStreaming}
                  onClick={() => handleModeChange(modeId)}
                  className={`inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs font-medium transition-all whitespace-nowrap shrink-0 cursor-pointer min-h-[34px] ${
                    isSelected
                      ? 'bg-gradient-to-r from-blue-600/85 to-violet-600/85 text-white shadow-xs'
                      : 'text-slate-400 hover:text-slate-100 hover:bg-indigo-500/10'
                  } ${isStreaming ? 'opacity-65 cursor-not-allowed' : ''}`}
                >
                  {getModeTabIcon(modeId)}
                  <span className="hidden sm:inline">{meta.label}</span>
                  <span className="sm:hidden">{meta.shortLabel}</span>
                </button>
              );
            })}
          </div>

          {/* Right Zone: Install & New Chat actions */}
          <div className="flex items-center gap-2 shrink-0">
            <PWAInstallButton variant="header" />
            <button
              type="button"
              onClick={handleNewChat}
              className="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs font-medium text-blue-200 bg-indigo-500/15 hover:bg-indigo-500/25 border border-indigo-400/20 transition-colors whitespace-nowrap shrink-0 cursor-pointer min-h-[36px]"
              aria-label="Суҳбати нав"
            >
              <Plus className="w-3.5 h-3.5" />
              <span className="hidden md:inline">Суҳбати нав</span>
            </button>
          </div>
        </header>

        <OfflineBanner />

        {/* Message Stream */}
        <MessageList
          mode={currentMode}
          messages={activeConversation?.messages || []}
          isStreaming={isStreaming}
          onSelectStarter={(prompt) => handleSendMessage(prompt)}
          onRegenerate={handleRegenerate}
        />

        {/* Composer */}
        <Composer
          mode={currentMode}
          isStreaming={isStreaming}
          translationConfig={currentTranslationConfig}
          onChangeTranslationConfig={handleTranslationConfigChange}
          onSend={handleSendMessage}
          onStop={handleStopStreaming}
        />
      </div>
    </div>
  );
}{"name":"Дониш AI — Ёвари Ҳушманд","short_name":"Дониш AI","description":"Ёвари ҳушманди тоҷикӣ бо Gemini API барои муошират, тарҷума, омӯзиш ва навиштани код.","start_url":"/","display":"standalone","background_color":"#080C18","theme_color":"#080C18","lang":"tg","scope":"/","id":"/","orientation":"portrait-primary","icons":[{"src":"/pwa-192x192.png","sizes":"192x192","type":"image/png","purpose":"any"},{"src":"/pwa-512x512.png","sizes":"512x512","type":"image/png","purpose":"any"},{"src":"/pwa-maskable-512x512.png","sizes":"512x512","type":"image/png","purpose":"maskable"}]}if(!self.define){let e,s={};const n=(n,a)=>(n=new URL(n+".js",a).href,s[n]||new Promise(s=>{if("document"in self){const e=document.createElement("script");e.src=n,e.onload=s,document.head.appendChild(e)}else e=n,importScripts(n),s()}).then(()=>{let e=s[n];if(!e)throw new Error(`Module ${n} didn’t register its module`);return e}));self.define=(a,i)=>{const o=e||("document"in self?document.currentScript.src:"")||location.href;if(s[o])return;let c={};const r=e=>n(e,o),t={module:{uri:o},exports:c,require:r};s[o]=Promise.all(a.map(e=>t[e]||r(e))).then(e=>(i(...e),c))}}define(["./workbox-835c8c05"],function(e){"use strict";self.skipWaiting(),e.clientsClaim(),e.precacheAndRoute([{url:"pwa-maskable-512x512.png",revision:"ac15594c5aefe8c121aa3242ca0f0518"},{url:"pwa-512x512.png",revision:"043ca2f16e753389f44a71a24121b81b"},{url:"pwa-192x192.png",revision:"0a6f8f349d7a7b933e8589e3166bc12c"},{url:"index.html",revision:"f2590e1f39c3b77e6926005c82d83609"},{url:"icon.svg",revision:"31c1ad8868fa8a853744bde2561b1f04"},{url:"apple-touch-icon.png",revision:"7210d9d3466a2a907a60830a2e2bd5b1"},{url:"assets/workbox-window.prod.es5-CzJxx9q2.js",revision:null},{url:"assets/index-q5eQ4Fiq.js",revision:null},{url:"assets/index-DgHLI30v.css",revision:null},{url:"apple-touch-icon.png",revision:"7210d9d3466a2a907a60830a2e2bd5b1"},{url:"icon.svg",revision:"31c1ad8868fa8a853744bde2561b1f04"},{url:"pwa-192x192.png",revision:"0a6f8f349d7a7b933e8589e3166bc12c"},{url:"pwa-512x512.png",revision:"043ca2f16e753389f44a71a24121b81b"},{url:"pwa-maskable-512x512.png",revision:"ac15594c5aefe8c121aa3242ca0f0518"},{url:"manifest.json",revision:"dc0ad3139aa5fa6ea771e4c3cf5fcbce"}],{}),e.cleanupOutdatedCaches(),e.registerRoute(new e.NavigationRoute(e.createHandlerBoundToURL("index.html"),{denylist:[/^\/api\//]})),e.registerRoute(/^https:\/\/fonts\.googleapis\.com\/.*/i,new e.CacheFirst({cacheName:"google-fonts-cache",plugins:[new e.ExpirationPlugin({maxEntries:10,maxAgeSeconds:31536e3}),new e.CacheableResponsePlugin({statuses:[0,200]})]}),"GET"),e.registerRoute(/^https:\/\/fonts\.gstatic\.com\/.*/i,new e.CacheFirst({cacheName:"gstatic-fonts-cache",plugins:[new e.ExpirationPlugin({maxEntries:10,maxAgeSeconds:31536e3}),new e.CacheableResponsePlugin({statuses:[0,200]})]}),"GET")});if(!self.define){let e,s={};const n=(n,a)=>(n=new URL(n+".js",a).href,s[n]||new Promise(s=>{if("document"in self){const e=document.createElement("script");e.src=n,e.onload=s,document.head.appendChild(e)}else e=n,importScripts(n),s()}).then(()=>{let e=s[n];if(!e)throw new Error(`Module ${n} didn’t register its module`);return e}));self.define=(a,i)=>{const o=e||("document"in self?document.currentScript.src:"")||location.href;if(s[o])return;let c={};const r=e=>n(e,o),t={module:{uri:o},exports:c,require:r};s[o]=Promise.all(a.map(e=>t[e]||r(e))).then(e=>(i(...e),c))}}define(["./workbox-835c8c05"],function(e){"use strict";self.skipWaiting(),e.clientsClaim(),e.precacheAndRoute([{url:"pwa-maskable-512x512.png",revision:"ac15594c5aefe8c121aa3242ca0f0518"},{url:"pwa-512x512.png",revision:"043ca2f16e753389f44a71a24121b81b"},{url:"pwa-192x192.png",revision:"0a6f8f349d7a7b933e8589e3166bc12c"},{url:"index.html",revision:"f2590e1f39c3b77e6926005c82d83609"},{url:"icon.svg",revision:"31c1ad8868fa8a853744bde2561b1f04"},{url:"apple-touch-icon.png",revision:"7210d9d3466a2a907a60830a2e2bd5b1"},{url:"assets/workbox-window.prod.es5-CzJxx9q2.js",revision:null},{url:"assets/index-q5eQ4Fiq.js",revision:null},{url:"assets/index-DgHLI30v.css",revision:null},{url:"apple-touch-icon.png",revision:"7210d9d3466a2a907a60830a2e2bd5b1"},{url:"icon.svg",revision:"31c1ad8868fa8a853744bde2561b1f04"},{url:"pwa-192x192.png",revision:"0a6f8f349d7a7b933e8589e3166bc12c"},{url:"pwa-512x512.png",revision:"043ca2f16e753389f44a71a24121b81b"},{url:"pwa-maskable-512x512.png",revision:"ac15594c5aefe8c121aa3242ca0f0518"},{url:"manifest.json",revision:"dc0ad3139aa5fa6ea771e4c3cf5fcbce"}],{}),e.cleanupOutdatedCaches(),e.registerRoute(new e.NavigationRoute(e.createHandlerBoundToURL("index.html"),{denylist:[/^\/api\//]})),e.registerRoute(/^https:\/\/fonts\.googleapis\.com\/.*/i,new e.CacheFirst({cacheName:"google-fonts-cache",plugins:[new e.ExpirationPlugin({maxEntries:10,maxAgeSeconds:31536e3}),new e.CacheableResponsePlugin({statuses:[0,200]})]}),"GET"),e.registerRoute(/^https:\/\/fonts\.gstatic\.com\/.*/i,new e.CacheFirst({cacheName:"gstatic-fonts-cache",plugins:[new e.ExpirationPlugin({maxEntries:10,maxAgeSeconds:31536e3}),new e.CacheableResponsePlugin({statuses:[0,200]})]}),"GET")});

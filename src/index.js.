
const TG_API = "https://api.telegram.org";

const TEXTS = {
  start:
    "Привет! 📱 iPhone Monitor KG запущен.\n" +
    "Скоро здесь появятся объявления о продаже iPhone в Бишкеке.\n\n" +
    "Список команд: /help",
  help:
    "Доступные команды:\n" +
    "/start — запуск бота\n" +
    "/help — эта справка\n" +
    "/ping — проверка, что бот жив",
  ping: "pong 🏓",
  unknown: "Неизвестная команда. Список команд: /help",
};

function parseCommand(text) {
  if (typeof text !== "string" || !text.startsWith("/")) return null;

  const [head, ...rest] = text.trim().split(/\s+/);
  const command = head.slice(1).split("@")[0].toLowerCase();

  return command ? { command, args: rest.join(" ") } : null;
}

async function sendMessage(env, chatId, text) {
  const res = await fetch(`${TG_API}/bot${env.BOT_TOKEN}/sendMessage`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ chat_id: chatId, text }),
  });

  if (!res.ok) {
    console.error("Telegram sendMessage failed:", res.status, await res.text());
  }

  return res.ok;
}

async function handleUpdate(update, env) {
  const message = update?.message;
  if (!message?.chat?.id) return;

  const cmd = parseCommand(message.text);
  if (!cmd) return;

  const reply = TEXTS[cmd.command] ?? TEXTS.unknown;
  await sendMessage(env, message.chat.id, reply);
}

export default {
  async fetch(request, env, ctx) {
    if (request.method === "GET") {
      return new Response("iPhone Monitor KG работает!");
    }

    if (request.method !== "POST") {
      return new Response("Method not allowed", { status: 405 });
    }

    if (!env.BOT_TOKEN) {
      console.error("BOT_TOKEN is not set");
      return new Response("Server misconfigured", { status: 500 });
    }

    if (env.WEBHOOK_SECRET) {
      const got = request.headers.get("X-Telegram-Bot-Api-Secret-Token");
      if (got !== env.WEBHOOK_SECRET) {
        return new Response("Forbidden", { status: 403 });
      }
    }

    let update;
    try {
      update = await request.json();
    } catch {
      return new Response("Bad request", { status: 400 });
    }

    const work = handleUpdate(update, env).catch((err) =>
      console.error("handleUpdate error:", err)
    );

    if (ctx?.waitUntil) ctx.waitUntil(work);
    else await work;

    return new Response("OK");
  },
};

"""Web-Dashboard, läuft im selben Prozess wie der Bot.
.env: DASHBOARD_PASSWORT=mindestens_10_zeichen   (Betreiber, sieht alle Server)
      PORT wird von FadeHost bereitgestellt (alternativ DASHBOARD_PORT=8080)
Passwortloser Betrieb nur mit Discord OAuth2:
      DASHBOARD_URL=https://deine-domain      DISCORD_CLIENT_SECRET=...
"""
import asyncio
import hmac
import os
import secrets
import time
from html import escape
from urllib.parse import urlencode

import discord
from aiohttp import ClientSession, web


SESSIONS = {}   # Token -> (Ablaufzeit, CSRF-Token, User-ID; None = Betreiber)
FEHLER = {}     # IP -> Zeiten falscher Logins

CSS = """
:root{color-scheme:dark;--bg:#0b0c11;--side:#101119;--card:#15161f;--line:#252736;--acc:#6d5efc;--acc2:#22d3b6;--txt:#f1f2f8;--mut:#8f94ab}
*{box-sizing:border-box}body{margin:0;font:14.5px/1.5 Inter,system-ui,sans-serif;background:var(--bg);color:var(--txt);min-height:100vh}
main{max-width:1000px;margin:auto;padding:20px}h1{font-size:30px;margin:0}h2{font-size:16px;margin:0 0 14px}p{color:var(--mut)}a{color:var(--acc2)}
.brand{display:flex;align-items:center;gap:10px;font-weight:800;font-size:18px;color:var(--txt);text-decoration:none;padding:6px 4px}
.brand i{width:34px;height:34px;border-radius:11px;background:linear-gradient(135deg,var(--acc),var(--acc2));display:grid;place-items:center;font-style:normal}
section,.card,.stats div,.tile{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:20px;margin:0 0 16px}
nav{position:sticky;top:0;z-index:5;display:flex;gap:6px;overflow-x:auto;background:var(--side);padding:10px;border-bottom:1px solid var(--line)}
nav a{white-space:nowrap;color:var(--mut);text-decoration:none;padding:9px 13px;border-radius:10px;font-weight:500}
nav a:hover{color:var(--txt);background:var(--card)}nav a.on{color:#fff;background:linear-gradient(90deg,#6d5efc44,#22d3b622);box-shadow:inset 3px 0 0 var(--acc)}
nav small{display:none}
@media(min-width:900px){main.app{max-width:none;margin:0 0 0 250px;padding:28px 36px}main.app>*{max-width:1060px}
nav{position:fixed;left:0;top:0;bottom:0;width:250px;flex-direction:column;overflow-y:auto;border:0;border-right:1px solid var(--line);padding:18px 14px}
nav small{display:block;color:#5d6178;text-transform:uppercase;letter-spacing:.08em;font-size:11px;margin:16px 0 4px 10px}}
header{display:flex;align-items:center;gap:16px;padding:22px;margin-bottom:18px;border-radius:18px;border:1px solid var(--line);background:radial-gradient(500px 200px at 0 0,#6d5efc55,transparent),radial-gradient(500px 200px at 100% 100%,#22d3b633,transparent),var(--card)}
header img,.tile img,.tile b.ic{width:60px;height:60px;border-radius:18px;margin:0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:12px}
label{display:block;color:var(--mut);font-size:12.5px;font-weight:600;margin-bottom:12px}
select,input,textarea{width:100%;margin-top:6px;padding:11px 12px;border-radius:10px;border:1px solid var(--line);background:#0e0f16;color:var(--txt);font:inherit}
select:focus,input:focus,textarea:focus{outline:2px solid var(--acc);border-color:transparent}input[type=color]{height:44px;padding:4px}
button{padding:11px 20px;border:0;border-radius:10px;background:var(--acc);color:#fff;font:600 14px system-ui;cursor:pointer}button:hover{filter:brightness(1.18)}
.check{display:flex;gap:12px;align-items:center;justify-content:space-between;color:var(--txt);font-size:14px;background:#0e0f16;border:1px solid var(--line);border-radius:12px;padding:13px}
.check input{appearance:none;flex:none;width:42px;height:23px;margin:0;padding:0;border:0;border-radius:20px;background:#33364a;position:relative;cursor:pointer}
.check input:after{content:'';position:absolute;top:2px;left:2px;width:19px;height:19px;border-radius:50%;background:#fff;transition:.2s}
.check input:checked{background:var(--acc2)}.check input:checked:after{left:21px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin-bottom:16px}.stats div{margin:0;color:var(--mut)}.stats b{display:block;font-size:30px;color:var(--txt)}
.scroll{overflow-x:auto}table{width:100%;border-collapse:collapse}th{color:var(--mut);font-size:12px;text-transform:uppercase}td,th{text-align:left;padding:11px;border-bottom:1px solid var(--line)}
.rang{display:flex;align-items:center;gap:8px;background:#0e0f16;border:1px solid var(--line);border-left:4px solid var(--acc);border-radius:12px;padding:10px 12px;margin-bottom:8px}
.rang span{flex:1;font-weight:600}.rang em{font-style:normal;font-size:11px;background:#f5b30022;color:#ffc93c;border-radius:20px;padding:2px 9px}
.rang button{background:var(--line);padding:6px 11px}button.rot{background:#c43d52}form.zeile{display:contents}
.ok{position:sticky;bottom:14px;z-index:6;background:#178a63;color:#fff;border-radius:12px;padding:13px 16px;box-shadow:0 10px 30px #000a}
img{max-width:100%;border-radius:12px;margin-bottom:10px}details summary{cursor:pointer;font-weight:600;font-size:15px}details[open] summary{margin-bottom:14px}
.bar{height:10px;background:#0e0f16;border-radius:10px;overflow:hidden;margin:10px 0}.bar i{display:block;height:100%;background:linear-gradient(90deg,var(--acc),var(--acc2))}
.hero{text-align:center;padding:40px 0 10px}.hero h1{font-size:clamp(30px,6vw,48px);line-height:1.15;background:linear-gradient(90deg,#fff,#a79dff,var(--acc2));-webkit-background-clip:text;color:transparent}
.login{max-width:380px;margin:24px auto}.login button{width:100%}.tile{display:flex;align-items:center;gap:14px;color:var(--txt);text-decoration:none;margin:0}.tile:hover{border-color:var(--acc)}
.tile b.ic{display:grid;place-items:center;background:var(--line);font-size:24px}footer{color:#5d6178;text-align:center;font-size:12px;padding:30px}
"""

BRAND = "<a class='brand' href='/'><i>🤖</i>Eigener Bot</a>"

JS = """<script>
const tabs=[...document.querySelectorAll('.tab')];
function zeige(){let id=location.hash.slice(1);if(!tabs.some(t=>t.id===id))id='start';
tabs.forEach(t=>t.hidden=t.id!==id);
document.querySelectorAll('nav a').forEach(a=>a.classList.toggle('on',a.hash==='#'+id));scrollTo(0,0)}
if(tabs.length){addEventListener('hashchange',zeige);zeige()}
let offen=false;document.addEventListener('input',e=>{if(e.target.id==='suche'){const q=e.target.value.toLowerCase();
document.querySelectorAll('#texte details').forEach(d=>d.hidden=!d.querySelector('summary').textContent.toLowerCase().includes(q))}
else if(e.target.form&&e.target.form.method==='post')offen=true});
document.addEventListener('submit',()=>offen=false);
addEventListener('beforeunload',e=>{if(offen)e.preventDefault()});
const ok=document.querySelector('p.ok.weg');if(ok)setTimeout(()=>ok.remove(),5000)
</script>"""


def page(body):
    return web.Response(content_type="text/html", text=(
        "<!doctype html><html lang='de'><meta charset='utf-8'>"
        "<meta name='viewport' content='width=device-width,initial-scale=1'>"
        f"<title>Eigener Bot</title><style>{CSS}</style><main class='{'app' if '<nav>' in body else ''}'>"
        f"{body}<footer>Eigener Bot · Dashboard</footer></main>{JS}</html>"),
        headers={"X-Frame-Options": "DENY", "Cache-Control": "no-store"})


PRIVAT = {"ingamelog", "botlog", "serverlog", "bewerbung", "roblox", "teamupdate", "support_ping", "abmeldung"}


async def auto_setup(g, api):
    """Erstellt nur, was noch fehlt."""
    d, neu = api.data(g.id), 0
    for key, label in api.ROLES.items():
        if not api.role(g, key):
            r = await g.create_role(name=label, reason="Auto-Setup")
            d["roles"][key] = r.id
            api.save()
            neu += 1
    fehlt = [k for k in api.CHANNELS if not api.channel(g, k)]
    if not fehlt:
        return neu
    kategorie = discord.utils.get(g.categories, name="🤖 Bot") or await g.create_category("🤖 Bot")
    team = [r for r in (api.role(g, "team"), api.role(g, "leitung")) if r]
    for key in fehlt:
        name = api.CHANNELS[key].split(" (")[0]
        extra = {}
        if key in PRIVAT:
            extra["overwrites"] = {g.default_role: discord.PermissionOverwrite(view_channel=False),
                                   g.me: discord.PermissionOverwrite(view_channel=True),
                                   **{r: discord.PermissionOverwrite(view_channel=True) for r in team}}
        if key == "notruf":
            extra["overwrites"] = {g.default_role: discord.PermissionOverwrite(view_channel=False),
                                   g.me: discord.PermissionOverwrite(view_channel=True),
                                   **{r: discord.PermissionOverwrite(view_channel=True) for r in
                                      team + [x for x in (api.role(g, "polizei"), api.role(g, "rettung")) if x]}}
        if key == "ticket_kategorie":
            ch = await g.create_category("🎫 Tickets")
        elif key == "support_warteraum":
            ch = await g.create_voice_channel("Support-Warteraum", category=kategorie)
        else:
            if key == "honeypot":
                name, extra["topic"] = "nicht-schreiben", "⚠️ Wer hier schreibt, wird entfernt."
            ch = await g.create_text_channel(name, category=kategorie, **extra)
        d["channels"][key] = ch.id
        api.save()
        neu += 1
    return neu


def session(request):
    s = SESSIONS.get(request.cookies.get("sid", ""))
    return s if s and s[0] > time.time() else None


def option(value, text, selected):
    return f"<option value='{value}'{' selected' if selected else ''}>{escape(text)}</option>"


AKTIONEN = {"teamjoin": "🎉 Teamjoin", "uprank": "⬆️ Uprank", "downrank": "⬇️ Downrank",
            "teamkick": "🚪 Teamkick", "teamwarn": "⚠️ Teamwarn", "warn": "⚠️ Warn",
            "kick": "👢 Kick", "ban": "🔨 Ban"}


class WebAktion:
    """Stellt eine Discord-Interaktion nach, damit das Web dieselben Befehle wie Discord nutzt."""

    def __init__(self, guild, user_id):
        self.guild, self.guild_id, self.channel = guild, guild.id, None
        self.meldungen = []
        self.user = guild.get_member(user_id) if user_id else None
        if self.user is None:   # Betreiber-Login mit Passwort
            self.user = type("Betreiber", (), {"id": guild.owner_id, "mention": "Dashboard",
                                               "top_role": guild.me.top_role, "__str__": lambda s: "Dashboard"})()
        self.response = self.followup = self

    def is_done(self):
        return False

    async def defer(self, **kwargs):
        pass

    async def send_message(self, text=None, **kwargs):
        self.meldungen.append(text or "Erledigt.")

    send = send_message


def mitglied(g, text):
    """'Name (123)' oder '123' -> Mitglied."""
    ziffern = str(text).rstrip(") ").rsplit("(", 1)[-1]
    return g.get_member(int(ziffern)) if ziffern.isdigit() else None


async def start(bot, api):
    """api = das Modul bot.py (Daten, Kanäle, Panels)."""
    password = os.getenv("DASHBOARD_PASSWORT", "")
    port = int(os.getenv("PORT") or os.getenv("DASHBOARD_PORT") or os.getenv("SERVER_PORT") or 8080)
    mit_tunnel = os.getenv("DASHBOARD_TUNNEL", "").strip().lower() in ("1", "ja", "true")

    url = os.getenv("DASHBOARD_URL", "").rstrip("/")
    secret = os.getenv("DISCORD_CLIENT_SECRET", "")
    discord_login = url.startswith("https://") and bool(secret)

    # Ein Dashboard-Passwort ist optional. Ohne Passwort muss Discord OAuth
    # vollständig eingerichtet sein, damit das Dashboard nicht öffentlich offen ist.
    if not password and not discord_login:
        print("Dashboard AUS: Bitte DASHBOARD_URL (https) und DISCORD_CLIENT_SECRET für Discord-Login einrichten.")
        return
    if password and len(password) < 10:
        print("Dashboard AUS: DASHBOARD_PASSWORT muss mindestens 10 Zeichen haben.")
        return

    def neue_session(ziel, user_id):
        now = time.time()
        for alt in [k for k, v in SESSIONS.items() if v[0] < now]:
            del SESSIONS[alt]
        sid = secrets.token_urlsafe(32)
        SESSIONS[sid] = (now + 8 * 3600, secrets.token_urlsafe(16), user_id)
        res = web.HTTPSeeOther(ziel)
        res.set_cookie("sid", sid, httponly=True, samesite="Lax", max_age=8 * 3600,
                       secure=url.startswith("https://"))
        return res

    def darf(s, g):
        """Betreiber sieht alles, alle anderen nur Server, auf denen sie Admin sind."""
        if s[2] is None:
            return True
        m = g.get_member(s[2])
        return m is not None and m.guild_permissions.administrator

    async def oauth_start(request):
        if not discord_login:
            raise web.HTTPNotFound()
        state = secrets.token_urlsafe(24)
        res = web.HTTPSeeOther("https://discord.com/oauth2/authorize?" + urlencode({
            "client_id": bot.application_id, "response_type": "code", "scope": "identify",
            "redirect_uri": url + "/callback", "state": state}))
        res.set_cookie("state", state, httponly=True, samesite="Lax", max_age=600, secure=True)
        raise res

    async def oauth_callback(request):
        state, code = request.query.get("state", ""), request.query.get("code", "")
        if not discord_login or not code or not state or not hmac.compare_digest(
                state.encode(), request.cookies.get("state", "").encode()):
            raise web.HTTPSeeOther("/login")
        async with ClientSession() as http:
            async with http.post("https://discord.com/api/v10/oauth2/token", data={
                    "client_id": str(bot.application_id), "client_secret": secret,
                    "grant_type": "authorization_code", "code": code,
                    "redirect_uri": url + "/callback"}) as r:
                token = (await r.json()).get("access_token") if r.status == 200 else None
            if not token:
                raise web.HTTPSeeOther("/login")
            async with http.get("https://discord.com/api/v10/users/@me",
                                headers={"Authorization": f"Bearer {token}"}) as r:
                user = await r.json() if r.status == 200 else {}
        if "id" not in user:
            raise web.HTTPSeeOther("/login")
        raise neue_session("/servers", int(user["id"]))

    async def login(request):
        # Passwortloser Betrieb: ausschließlich über den geschützten Discord-OAuth-Login.
        if not password and discord_login:
            raise web.HTTPSeeOther("/discord")
        if request.method == "POST":
            # Hinter dem Tunnel kommt jeder von 127.0.0.1, Cloudflare nennt die echte Adresse
            ip = request.headers.get("CF-Connecting-IP") if mit_tunnel else None
            ip, now = ip or request.remote, time.time()
            FEHLER[ip] = [t for t in FEHLER.get(ip, []) if now - t < 600]
            if len(FEHLER[ip]) >= 5:
                return page("<section>Zu viele Versuche. Warte 10 Minuten.</section>")
            eingabe = str((await request.post()).get("pw", ""))
            if hmac.compare_digest(eingabe.encode(), password.encode()):
                raise neue_session("/servers", None)
            FEHLER[ip].append(now)
        kacheln = "".join(f"<div class='tile'><b class='ic'>{i}</b><div><b>{t}</b><br>{u}</div></div>" for i, t, u in (
            ("🛡️", "Schutz", "Anti-Nuke, Anti-Raid, Anti-Bot"), ("📶", "Team", "Laufbahnen und Ränge"),
            ("🎭", "Roleplay", "Fraktionen, Ausweise, RP-Start")))
        return page(f"{BRAND}<div class='hero'><h1>Dein RP-Server.<br>Alles an einem Ort.</h1>"
                    "<p>Team, Roleplay und Sicherheit bequem im Browser verwalten.</p></div>"
                    "<section class='login'><h2>🔒 Anmelden</h2>"
                    + ("<p><a href='/discord'><button type='button'>Mit Discord anmelden</button></a></p>" if discord_login else "")
                    + (("<form method='post'>"
                        "<label>Dashboard-Passwort<input type='password' name='pw' required></label>"
                        f"<button>Zum Dashboard →</button></form>") if password else "")
                    + "</section><div class='grid'>" + kacheln + "</div>")

    async def landing(request):
        return page(
            f"{BRAND}<div class='hero'><h1>Dein Discord-Bot.<br>Dein Dashboard.</h1>"
            "<p>Wähle deinen Discord-Server, passe Bot-Profil, Nachrichten und Support-Musik an "
            "und verwalte deine Bot-Funktionen an einem Ort.</p>"
            "<p><a href='/login'><button>Dashboard öffnen →</button></a></p></div>"
            "<div class='grid'>"
            "<div class='tile'><b class='ic'>🧩</b><div><b>Module verwalten</b><br>Bot-Funktionen im Server-Dashboard organisieren.</div></div>"
            "<div class='tile'><b class='ic'>🎨</b><div><b>Bot anpassen</b><br>Name, Profilbild und Texte einstellen.</div></div>"
            "<div class='tile'><b class='ic'>🎵</b><div><b>Support-Musik</b><br>Eigene Musikdatei für den Support hinterlegen.</div></div>"
            "</div><footer><a href='/impressum'>Impressum</a></footer>")

    async def impressum(request):
        return page(
            f"{BRAND}<section><h1>Impressum</h1>"
            "<p><b>Lukas Urbanc</b><br>Discord: Luki1.0.1<br>"
            "E-Mail: <a href='mailto:urbanclukas818@gmail.com'>urbanclukas818@gmail.com</a></p>"
            "<p>Eine ladungsfähige Anschrift muss vom Betreiber rechtlich geprüft und hier ergänzt werden.</p>"
            "<a href='/'>Zur Startseite</a></section>")

    async def home(request):
        s = session(request)
        if not s:
            raise web.HTTPSeeOther("/login")
        einladen = ("https://discord.com/oauth2/authorize?" + urlencode({
            "client_id": bot.application_id or 0, "scope": "bot applications.commands",
            "permissions": 8}))
        links = "".join(
            f"<a class='tile' href='/server/{g.id}'>"
            + (f"<img src='{escape(str(g.icon.url))}' alt=''>" if g.icon else f"<b class='ic'>{escape(g.name[:1])}</b>")
            + f"<div><b>{escape(g.name)}</b><br>{g.member_count} Mitglieder · Verwalten →</div></a>"
            for g in bot.guilds if darf(s, g))
        return page(f"{BRAND}<div class='hero'><h1>Wähle deinen Server</h1></div>"
                    f"<div class='grid'>{links or 'Keine Server, auf denen du Admin bist.'}"
                    f"<a class='tile' href='{escape(einladen)}'><b class='ic'>➕</b><div><b>Bot hinzufügen</b></div></a></div>")

    async def server(request):
        s = session(request)
        if not s:
            raise web.HTTPSeeOther("/login")
        g = bot.get_guild(int(request.match_info["gid"]))
        if not g or not darf(s, g):
            raise web.HTTPNotFound()
        d, csrf = api.data(g.id), s[1]
        meldung = ""

        if request.method == "POST":
            f = await request.post()
            if not hmac.compare_digest(str(f.get("csrf", "")).encode(), csrf.encode()):
                raise web.HTTPForbidden()
            aktion = f.get("aktion")
            if aktion in ("channels", "roles"):
                for key in (api.CHANNELS if aktion == "channels" else api.ROLES):
                    if key not in f:      # steht in einem anderen Formular
                        continue
                    value = str(f.get(key, ""))
                    if value.isdigit():
                        d[aktion][key] = int(value)
                    else:
                        d[aktion].pop(key, None)
                meldung = "Gespeichert."
            elif aktion == "warn_weg":
                uid, _, nr = str(f.get("eintrag", "")).partition(":")
                liste = d["warns"].get(uid, [])
                if nr.isdigit() and int(nr) < len(liste):
                    liste.pop(int(nr))
                    meldung = "Verwarnung gelöscht."
            elif aktion == "frak":
                name, kat = str(f.get("name", "")).strip()[:80], str(f.get("kategorie", ""))
                if name and name.lower() not in d["fraktionen"] and kat in d["kategorien"]:
                    d["fraktionen"][name.lower()] = {"name": name, "leiter": str(f.get("leiter", ""))[:80],
                                                     "warns": [], "kategorie": kat,
                                                     "dc": api.dc_link(str(f.get("dc", "")))}
                    meldung = "Fraktion eingetragen."
                if d["fraktionen"].pop(str(f.get("weg", "")), None):
                    meldung = "Fraktion entfernt."
            elif aktion == "kategorien":
                namen = [z.strip()[:80] for z in str(f.get("namen", "")).splitlines() if z.strip()]
                d["kategorien"] = list(dict.fromkeys(n for n in namen if n != api.SONSTIGE))[:24]
                meldung = "Kategorien gespeichert."
            elif aktion in ("rpstart", "rpstopp"):
                ich = f"Dashboard ({g.name})"
                host = type("Host", (), {"mention": ich, "__str__": lambda s: ich})()
                ok = await api.sende_rp(g, aktion, host, str(f.get("info", ""))[:500])
                meldung = "RP-Nachricht gesendet." if ok else "RP-Kanal fehlt."
            elif aktion == "immo":
                name, preis = str(f.get("name", "")).strip()[:80], str(f.get("preis", ""))
                if name and preis.isdigit():
                    d["immobilien"][name.lower()] = {"name": name, "preis": int(preis),
                                                     "ort": str(f.get("ort", ""))[:80], "besitzer": None}
                    meldung = "Immobilie angelegt."
                if d["immobilien"].pop(str(f.get("weg", "")), None):
                    meldung = "Immobilie entfernt."
            elif aktion == "wirtschaft":
                w = api.WIRTSCHAFT(g.id)
                for k in ("startgeld", "tageslohn"):
                    wert = str(f.get(k, ""))
                    if wert.isdigit():
                        w[k] = min(int(wert), 1_000_000)
                meldung = "Wirtschaft gespeichert."
            elif aktion == "shop":
                w = api.WIRTSCHAFT(g.id)
                name, preis = str(f.get("name", "")).strip()[:60], str(f.get("preis", ""))
                if name and preis.isdigit() and len(w["shop"]) < 100:
                    w["shop"][name.lower()] = {"name": name, "preis": int(preis)}
                    meldung = "Artikel gespeichert."
                if w["shop"].pop(str(f.get("weg", "")), None):
                    meldung = "Artikel entfernt."
            elif aktion == "livelist":
                ch = g.get_channel(int(f.get("kanal", 0)))
                try:
                    if not isinstance(ch, discord.TextChannel):
                        raise ValueError
                    await api.sende_teamliste(ch)
                    meldung = "Live-Teamliste gesendet."
                except (ValueError, discord.HTTPException):
                    meldung = "Senden fehlgeschlagen."
            elif aktion == "fragen":
                api.set_fragen(g.id, str(f.get("fragen", ""))[:4000])
                meldung = "Bewerbungsfragen gespeichert."
            elif aktion == "profil":
                feld = f.get("bild")
                meldung = await api.set_profil(g, str(f.get("name", "")).strip(),
                                               feld.file.read(5_000_001) if isinstance(feld, web.FileField) else None,
                                               "standard" in f)
            elif aktion == "mitglied":
                art, grund = str(f.get("art", "")), str(f.get("grund", "")).strip()[:500] or "Kein Grund angegeben"
                ziel = mitglied(g, f.get("wer", ""))
                if art not in AKTIONEN or not ziel or (art in ("teamjoin", "uprank", "downrank") and ziel.bot):
                    meldung = "Mitglied oder Aktion nicht gefunden."
                else:
                    web_i, bahn = WebAktion(g, s[2]), str(f.get("bahn", ""))
                    befehl = bot.tree.get_command(art).callback
                    try:
                        if art == "teamjoin":
                            await befehl(web_i, ziel, bahn)
                        elif art in ("uprank", "downrank"):
                            await befehl(web_i, ziel, grund, bahn)
                        else:
                            await befehl(web_i, ziel, grund)
                        meldung = " ".join(web_i.meldungen) or "Erledigt."
                    except discord.HTTPException:
                        meldung = "Discord hat abgelehnt. Prüfe die Bot-Rechte und die Rollen-Reihenfolge."
            elif aktion == "frak_aendern":
                x = d["fraktionen"].get(str(f.get("name", "")))
                if x:
                    if str(f.get("warn", "")).strip():
                        x["warns"].append(str(f["warn"]).strip()[:300])
                    if api.dc_link(str(f.get("dc", ""))):
                        x["dc"] = api.dc_link(str(f["dc"]))
                    if str(f.get("kategorie", "")) in d["kategorien"]:
                        x["kategorie"] = str(f["kategorie"])
                    meldung = "Fraktion geändert."
            elif aktion == "besitzer":
                x = d["immobilien"].get(str(f.get("name", "")))
                if x:
                    neu = mitglied(g, f.get("wer", ""))
                    x["besitzer"] = neu.id if neu else None
                    meldung = "Besitzer gespeichert."
            elif aktion == "geld":
                ziel, betrag = mitglied(g, f.get("wer", "")), str(f.get("betrag", ""))
                if ziel and betrag.lstrip("-").isdigit():
                    w = api.WIRTSCHAFT(g.id)
                    k = w["konten"].setdefault(str(ziel.id), {"bar": w["startgeld"], "bank": 0, "daily": 0, "job": 0})
                    k["bank"] = max(0, k["bank"] + max(-10**9, min(10**9, int(betrag))))
                    meldung = f"Kontostand Bank: {k['bank']:,}$"
                else:
                    meldung = "Mitglied oder Betrag fehlt."
            elif aktion == "geb_weg":
                if d.get("geburtstage", {}).pop(str(f.get("wer", "")), None):
                    meldung = "Geburtstag entfernt."
            elif aktion == "auto":
                try:
                    meldung = f"Fertig! {await auto_setup(g, api)} Rollen/Kanäle neu erstellt."
                except discord.HTTPException:
                    meldung = "Fehlgeschlagen. Der Bot braucht 'Rollen verwalten' und 'Kanäle verwalten'."
            elif aktion == "texte":
                key = str(f.get("key", ""))
                if key in api.TEXTE:
                    api.set_texte(g.id, key, str(f.get("titel", "")),
                                  str(f.get("text", "")), str(f.get("bild", "")))
                    meldung = "Nachricht gespeichert."
                    feld = f.get("datei")
                    if "standard" in f:
                        api.set_bild(g.id, key, None)
                    elif isinstance(feld, web.FileField):
                        if not api.set_bild(g.id, key, feld.file.read(5_000_001)):
                            meldung = "Text gespeichert, aber Bild ungültig (PNG, JPG, GIF, WEBP bis 5 MB)."
            elif aktion == "musik":
                feld = f.get("datei")
                if "standard" in f:
                    await api.set_musik(g, None)
                    meldung = "Standardmusik ist wieder aktiv."
                elif isinstance(feld, web.FileField) and await api.set_musik(g, feld.file.read(8_000_001)):
                    meldung = "Musik gespeichert."
                else:
                    meldung = "Bitte eine MP3-Datei bis 8 MB wählen."
            elif aktion == "bahn_neu":
                name = str(f.get("name", "")).strip()[:50]
                if name and name not in d["laufbahnen"] and len(d["laufbahnen"]) < 10:
                    d["laufbahnen"][name] = {"raenge": [], "high_ab": 0}
                    meldung = "Laufbahn erstellt."
                else:
                    meldung = "Name fehlt oder ist schon vergeben (maximal 10 Laufbahnen)."
            elif aktion == "bahn":
                name = str(f.get("bahn", ""))
                bahn = d["laufbahnen"].get(name)
                if bahn:
                    ids, tat = bahn["raenge"], str(f.get("tat", ""))
                    art, _, wert = tat.partition(":")
                    rid = int(wert) if wert.isdigit() else 0
                    if art in ("hoch", "runter") and rid in ids:
                        a = ids.index(rid)
                        b = a + (1 if art == "hoch" else -1)
                        if 0 <= b < len(ids):
                            ids[a], ids[b] = ids[b], ids[a]
                    elif art == "weg" and rid in ids:
                        ids.remove(rid)
                    elif art == "viele":
                        neu = [g.get_role(int(x)) for x in f.getall("rollen", []) if x.isdigit()]
                        ids += [r.id for r in sorted(r for r in neu if r) if r.id not in ids
                                and not r.managed and not r.is_default() and r < g.me.top_role]
                    elif art == "dazu":
                        r = g.get_role(int(f["rolle"])) if str(f.get("rolle", "")).isdigit() else None
                        if r and r.id not in ids and not r.managed and not r.is_default() and r < g.me.top_role:
                            ids.append(r.id)
                    elif art == "high":
                        ab = str(f.get("high_ab", ""))
                        bahn["high_ab"] = int(ab) if ab.isdigit() else 0
                    elif art == "loeschen" and "sicher" in f:
                        del d["laufbahnen"][name]
                    meldung = "Laufbahn gespeichert."
            elif aktion == "schutz":
                d["schutz"] = {k: k in f for k in api.SCHUTZ}
                ids = str(f.get("whitelist", "")).replace(",", " ").split() + f.getall("wl", [])
                d["whitelist"] = list(dict.fromkeys(int(x) for x in ids if x.isdigit()))
                meldung = "Schutz gespeichert."
            elif aktion in ("panel", "embed"):
                ch = g.get_channel(int(f.get("kanal", 0)))
                try:
                    if not isinstance(ch, discord.TextChannel):
                        raise ValueError
                    if aktion == "panel":
                        await api.send_panel(ch, f["art"])
                    else:
                        farbe = int(str(f["farbe"]).lstrip("#"), 16)
                        await ch.send(embed=api.emb(str(f["titel"])[:256], str(f["text"]), farbe))
                    meldung = f"In #{ch.name} gesendet."
                except (ValueError, KeyError, discord.HTTPException):
                    meldung = "Senden fehlgeschlagen. Prüfe Kanal und Bot-Rechte."
            api.save()

        def select(name, items, current):
            return (f"<select name='{name}'>" + option("", "– nicht gesetzt –", not current)
                    + "".join(option(o.id, o.name, o.id == current) for o in items) + "</select>")

        def switch(name, value, label, on):
            return (f"<label class='check'><span>{escape(label)}</span><input type='checkbox' "
                    f"name='{name}' value='{value}'{' checked' if on else ''}></label>")

        def form(tab, aktion, inner, button="💾 Speichern"):
            return (f"<form method='post' action='#{tab}' enctype='multipart/form-data'>"
                    f"<input type='hidden' name='csrf' value='{csrf}'>"
                    f"<input type='hidden' name='aktion' value='{aktion}'>{inner}"
                    f"<button>{button}</button></form>")

        def card(title, inner):
            return f"<section><h2>{title}</h2>{inner}</section>"

        def tab(key, inner):
            return f"<div class='tab' id='{key}'>{inner}</div>"

        def textkarte(key):
            t = api.texte(g.id, key)
            bild = t["bild"] or (f"/bild/{g.id}/{key}" if api.bild_datei(g.id, key) else "")
            inner = (f"<input type='hidden' name='key' value='{key}'>"
                     + (f"<img src='{escape(bild)}' alt='' loading='lazy'>" if bild else "")
                     + f"<label>Titel<input name='titel' maxlength='200' value='{escape(t['titel'])}' required></label>"
                     f"<label>Text<textarea name='text' rows='4' maxlength='2000' required>{escape(t['text'])}</textarea></label>"
                     "<label>Neues Bild hochladen<input type='file' name='datei' accept='image/*'></label>"
                     f"<label>oder Bild-Link (https)<input name='bild' value='{escape(t['bild'])}'></label>"
                     + switch("standard", "1", "Bild auf Standard zurücksetzen", False))
            return (f"<details class='card'><summary>{escape(api.TEXTE[key][0])}</summary>"
                    f"{form('texte', 'texte', inner)}</details>")

        rollen = [r for r in reversed(g.roles) if not r.is_default() and not r.managed]
        kanaele = "".join(
            f"<label>{escape(label)}" + select(
                key, g.voice_channels if key == "support_warteraum" else
                g.categories if key == "ticket_kategorie" else g.text_channels,
                d["channels"].get(key)) + "</label>"
            for key, label in api.CHANNELS.items())
        rollenwahl = "".join(
            f"<label>{escape(label)}" + select(key, rollen, d["roles"].get(key)) + "</label>"
            for key, label in api.ROLES.items() if key not in ("verify", "team", "leitung"))
        teamrollen = "".join(
            f"<label>{hinweis}" + select(key, rollen, d["roles"].get(key)) + "</label>"
            for key, hinweis in (("verify", "✅ Verifiziert (nach dem Verifizieren)"),
                                 ("team", "👥 Basis-Team (bekommt jeder Teamler)"),
                                 ("leitung", "⭐ High-Team (Leitungs-Rechte)")))
        def bahn_karte(name, bahn):
            ladder = api.bahn_raenge(g, name)
            ab = next((n for n, r in enumerate(ladder) if r.id == bahn.get("high_ab")), None)
            def knopf(tat, text, klasse=""):
                return f"<button class='{klasse}' name='tat' value='{tat}'>{text}</button>"
            zeilen = "".join(
                f"<div class='rang'><span>{n + 1}. {escape(r.name)}</span>"
                + ("<em>⭐ High-Team</em>" if ab is not None and n >= ab else "")
                + knopf(f"hoch:{r.id}", "▲") + knopf(f"runter:{r.id}", "▼") + knopf(f"weg:{r.id}", "✕") + "</div>"
                for n, r in reversed(list(enumerate(ladder)))) or "<p>Noch keine Ränge.</p>"
            frei = [r for r in rollen if r < g.me.top_role and r not in ladder]
            inner = (f"<input type='hidden' name='bahn' value='{escape(name)}'>{zeilen}"
                     "<label>Rang hinzufügen (kommt ganz oben dazu)" + select("rolle", frei, None) + "</label>"
                     + knopf("dazu:0", "➕ Hinzufügen")
                     + "<details style='margin-top:16px'><summary>Viele Ränge auf einmal hinzufügen</summary><div class='grid'>"
                     + "".join(switch("rollen", r.id, r.name, False) for r in frei)
                     + "</div>" + knopf("viele:0", "➕ Ausgewählte hinzufügen") + "</details>"
                     + "<label style='margin-top:16px'>High-Team ab Rang" + select("high_ab", ladder, bahn.get("high_ab"))
                     + "</label>" + knopf("high:0", "💾 Speichern")
                     + "<details style='margin-top:16px'><summary>Laufbahn löschen</summary>"
                     + switch("sicher", "1", "Ja, wirklich löschen", False) + knopf("loeschen:0", "🗑️ Löschen", "rot")
                     + "</details>")
            return card(f"📶 {escape(name)}",
                        f"<form method='post' action='#team'><input type='hidden' name='csrf' value='{csrf}'>"
                        f"<input type='hidden' name='aktion' value='bahn'>{inner}</form>")

        laufbahnen = ("".join(bahn_karte(n, b) for n, b in d["laufbahnen"].items())
                      + card("➕ Neue Laufbahn", form("team", "bahn_neu",
                             "<label>Name, z. B. Support oder Moderation<input name='name' maxlength='50' required></label>",
                             "Erstellen")))
        personen = [m for m in g.members if m.id != g.me.id and (m.bot or m.guild_permissions.administrator)]
        bekannt = {m.id for m in personen}
        schutz = ("<div class='grid'>" + "".join(switch(k, "on", v, d["schutz"].get(k))
                                                  for k, v in api.SCHUTZ.items())
                  + "</div><h2>Whitelist: Admins und Bots</h2><div class='grid'>"
                  + "".join(switch("wl", m.id, m.display_name, m.id in d["whitelist"]) for m in personen)
                  + "</div><label>Weitere User-IDs<input name='whitelist' value='"
                  + " ".join(str(x) for x in d["whitelist"] if x not in bekannt) + "'></label>")
        ziel = ("<label>In welchen Kanal?<select name='kanal'>" + "".join(
            option(c.id, c.name, False) for c in g.text_channels) + "</select></label>")
        panels = ziel + "<label>Welches Panel?<select name='art'>" + "".join(
            option(k, api.TEXTE[k][0], False) for k in api.PANELS) + "</select></label>"
        embed = (ziel + "<label>Titel<input name='titel' maxlength='256' required></label>"
                 "<label>Text<textarea name='text' maxlength='4000' rows='5' required></textarea></label>"
                 "<label>Farbe<input type='color' name='farbe' value='#7c6cff'></label>")
        musik = ("<p>Aktiv: <b>" + ("eigene Datei" if api.musik_pfad(g.id) != api.MUSIK else "Standardmusik")
                 + "</b></p><label>MP3 bis 8 MB<input type='file' name='datei' accept='.mp3,audio/mpeg'></label>"
                 + switch("standard", "1", "Standardmusik verwenden", False))

        fertig = sum(bool(api.channel(g, k)) for k in api.CHANNELS) + sum(bool(api.role(g, k)) for k in api.ROLES)
        alle = len(api.CHANNELS) + len(api.ROLES)
        start_tab = (
            card("🚀 Einrichtung", f"<p>{fertig} von {alle} Kanälen und Rollen sind gesetzt.</p>"
                 f"<div class='bar'><i style='width:{100 * fertig // alle}%'></i></div>"
                 + form("start", "auto", "<p>Ein Klick erstellt alle fehlenden Kanäle und Rollen.</p>",
                        "✨ Alles automatisch einrichten"))
            + card("So geht's weiter", "<p>1. <a href='#team'>Team-Laufbahnen anlegen</a><br>"
                   "2. <a href='#senden'>Panels in Kanäle senden</a><br>"
                   "3. <a href='#schutz'>Schutz einschalten</a></p>"))
        def wer(uid):
            m = g.get_member(int(uid))
            return escape(m.display_name if m else str(uid))

        def tabelle(kopf, zeilen):
            if not zeilen:
                return "<p>Noch keine Einträge.</p>"
            return ("<div class='scroll'><table><tr>" + "".join(f"<th>{k}</th>" for k in kopf) + "</tr>"
                    + "".join("<tr>" + "".join(f"<td>{z}</td>" for z in zeile) + "</tr>" for zeile in zeilen)
                    + "</table></div>")

        ladder = api.raenge(g)
        team = {m.id: (m, r) for r in ladder for m in r.members}   # höchster Rang gewinnt
        abwesend = {a["user"]: a for a in d["abmeldungen"]}
        teamzeilen = [(escape(m.display_name), escape(r.name), api.dauer(d["schicht_zeit"].get(str(u), 0)),
                       "🟢 im Dienst" if str(u) in d["schicht_aktiv"] else
                       "📅 bis " + escape(abwesend[u]["bis"]) if u in abwesend else "–",
                       len(d["teamwarns"].get(str(u), [])))
                      for u, (m, r) in team.items()]
        warns = "".join(option(f"{u}:{n}", f"{g.get_member(int(u)) or u}: {w['grund']}"[:100], False)
                        for u, ws in d["warns"].items() for n, w in enumerate(ws))
        kacheln = (("Mitglieder", g.member_count), ("Teamler", len(team)),
                   ("Offene Tickets", len(d["tickets"])), ("Im Dienst", len(d["schicht_aktiv"])),
                   ("Verwarnungen", sum(map(len, d["warns"].values()))))
        start_tab = ("<div class='stats'>" + "".join(f"<div>{n}<b>{w}</b></div>" for n, w in kacheln)
                     + "</div>" + start_tab)
        team_tab = card("👥 Team-Übersicht", tabelle(("Name", "Rang", "Dienstzeit", "Status", "Warns"), teamzeilen))
        mod = card("⚠️ Verwarnungen", form("verwaltung", "warn_weg",
                   f"<label>Eintrag<select name='eintrag'>{warns}</select></label>", "🗑️ Löschen")
                   if warns else "<p>Keine Verwarnungen.</p>")

        ig = sorted((p for p in d.get("ingame", {}).values()), key=lambda p: -p["eintraege"][-1]["zeit"])[:30]
        mod += card("🎮 Ingame-Einträge", tabelle(("Spieler", "Letzte Aktion", "Grund", "Einträge", "Status"), [
            (escape(p["name"]), p["eintraege"][-1]["art"], escape(p["eintraege"][-1]["grund"][:80]),
             len(p["eintraege"]), "🔨 gebannt" if p["gebannt"] else "–") for p in ig]))

        def verwalten(aktion, eintraege, felder):
            neu = form("verwaltung", aktion, felder, "➕ Hinzufügen")
            if eintraege:
                neu += form("verwaltung", aktion, "<label>Entfernen<select name='weg'>" + "".join(
                    option(escape(k), x["name"], False) for k, x in eintraege.items())
                    + "</select></label>", "🗑️ Entfernen")
            return neu

        gruppen = "".join(
            f"<details class='card'><summary>📁 {escape(k)} ({len(api.fraktionen_in(g.id, k))})</summary>"
            + tabelle(("Name", "Leitung", "Warns", "Discord"), [(escape(x["name"]), escape(x["leiter"]), len(x["warns"]),
                                                     f"<a href='{escape(x['dc'])}' target='_blank' rel='noopener'>Beitreten</a>" if x.get("dc") else "–")
                                                     for x in api.fraktionen_in(g.id, k)]) + "</details>"
            for k in api.kategorien(g.id))
        katwahl = "<label>Kategorie<select name='kategorie'>" + "".join(
            option(escape(k), k, False) for k in d["kategorien"]) + "</select></label>"
        fraktionen = card("🏴 Fraktionen", gruppen
            + verwalten("frak", d["fraktionen"], "<label>Name<input name='name'></label>"
                        "<label>Leitung<input name='leiter'></label>"
                        "<label>Discord-Einladung<input name='dc' placeholder='https://discord.gg/…'></label>" + katwahl)
            + "<details><summary>Kategorien bearbeiten</summary>"
            + form("verwaltung", "kategorien", "<label>Eine Kategorie pro Zeile<textarea name='namen' rows='6'>"
                   + escape("\n".join(d["kategorien"])) + "</textarea></label>") + "</details>")
        immos = card("🏠 Immobilien", tabelle(("Name", "Ort", "Preis", "Besitzer"), [
            (escape(x["name"]), escape(x["ort"]), x["preis"], wer(x["besitzer"]) if x["besitzer"] else "frei")
            for x in d["immobilien"].values()])
            + verwalten("immo", d["immobilien"], "<label>Name<input name='name'></label><label>Ort<input name='ort'></label>"
                        "<label>Preis<input name='preis' type='number' min='0'></label>"))
        w = api.WIRTSCHAFT(g.id)
        reich = sorted(w["konten"].items(), key=lambda x: -(x[1]["bar"] + x[1]["bank"]))[:25]
        wirtschaft = (
            card("💰 Grundeinstellungen", form("wirtschaft", "wirtschaft",
                 f"<label>Startgeld<input type='number' min='0' name='startgeld' value='{w['startgeld']}'></label>"
                 f"<label>Tageslohn<input type='number' min='0' name='tageslohn' value='{w['tageslohn']}'></label>"))
            + card("🛒 Shop", tabelle(("Artikel", "Preis"), [(escape(x["name"]), f"{x['preis']:,}$")
                                                          for x in w["shop"].values()])
                   + verwalten("shop", w["shop"], "<label>Artikel<input name='name' maxlength='60'></label>"
                               "<label>Preis<input type='number' min='0' name='preis'></label>")
                   .replace("action='#verwaltung'", "action='#wirtschaft'"))
            + card("🏆 Reichste Spieler", tabelle(("Spieler", "Bargeld", "Bank"), [
                (wer(u), f"{k['bar']:,}$", f"{k['bank']:,}$") for u, k in reich])))
        team_tab += card("📌 Live-Teamliste", form("team", "livelist",
                         "<p>Aktualisiert sich bei jeder Rangänderung selbst.</p><label>Kanal<select name='kanal'>"
                         + "".join(option(c.id, c.name, False) for c in g.text_channels)
                         + "</select></label>", "📨 Senden"))
        bewerbung_tab = card("📋 Eigene Bewerbungsfragen", form("bewerbung", "fragen",
            "<p>Die Fragen kommen nacheinander per DM. Eine Frage pro Zeile, maximal 20.</p>"
            "<label>Fragen<textarea name='fragen' rows='14' maxlength='4000'>"
            + escape("\n".join(api.fragen(g.id))) + "</textarea></label>"))
        profil_tab = card("🤖 Bot-Profil für diesen Server", form("profil", "profil",
            "<label>Name<input name='name' maxlength='32' placeholder='Eigener Bot'></label>"
            "<label>Bild (PNG, JPG, GIF bis 5 MB)<input type='file' name='bild' accept='image/*'></label>"
            + switch("standard", "1", "Auf Standard zurücksetzen", False)))
        personen_liste = ("<datalist id='personen'>" + "".join(
            f"<option value='{escape(m.display_name)} ({m.id})'></option>" for m in g.members[:2000]) + "</datalist>")
        wer_feld = "<label>Mitglied (Name eintippen)<input name='wer' list='personen' autocomplete='off' required></label>"

        def wahl(name, werte):
            return f"<select name='{name}'>" + "".join(option(escape(k), v, False) for k, v in werte) + "</select>"

        aktionen_tab = personen_liste + card("⚡ Team & Moderation", form("aktionen", "mitglied",
            wer_feld + "<label>Aktion" + wahl("art", AKTIONEN.items()) + "</label>"
            "<label>Laufbahn (nur Team)" + wahl("bahn", [("", "Automatisch")] + [(n, n) for n in d["laufbahnen"]])
            + "</label><label>Grund<input name='grund' maxlength='500'></label>", "▶️ Ausführen"))
        aktionen_tab += card("💰 Geld geben oder abziehen", form("aktionen", "geld",
            wer_feld + "<label>Betrag (mit - wird abgezogen)<input name='betrag' type='number' required></label>"))
        if d["fraktionen"]:
            aktionen_tab += card("🏴 Fraktion ändern", form("aktionen", "frak_aendern",
                "<label>Fraktion" + wahl("name", [(k, x["name"]) for k, x in d["fraktionen"].items()]) + "</label>"
                "<label>Neue Verwarnung<input name='warn'></label><label>Discord-Link<input name='dc'></label>"
                "<label>Kategorie" + wahl("kategorie", [("", "Unverändert")] + [(k, k) for k in d["kategorien"]])
                + "</label>"))
        if d["immobilien"]:
            aktionen_tab += card("🏠 Immobilie vergeben", form("aktionen", "besitzer",
                "<label>Immobilie" + wahl("name", [(k, x["name"]) for k, x in d["immobilien"].items()]) + "</label>"
                "<label>Besitzer (leer = frei)<input name='wer' list='personen' autocomplete='off'></label>"))
        if d.get("geburtstage"):
            aktionen_tab += card("🎂 Geburtstag entfernen", form("aktionen", "geb_weg",
                "<label>Eintrag" + wahl("wer", [(u, f"{g.get_member(int(u)) or u}: {t:02d}.{m:02d}.")
                                                for u, (t, m) in d["geburtstage"].items()]) + "</label>", "🗑️ Entfernen"))
        GRUPPEN = {"start": "Übersicht", "team": "Team", "rp": "Roleplay", "texte": "Inhalte", "kanaele": "Einstellungen"}
        menu = (("start", "🏠 Start"), ("aktionen", "⚡ Aktionen"), ("team", "📶 Team & Laufbahnen"), ("verwaltung", "🗂️ Verwaltung"),
                ("bewerbung", "📋 Bewerbung"), ("profil", "🤖 Bot-Profil"),
                ("rp", "🎭 RP Start & Stopp"), ("wirtschaft", "💰 Wirtschaft"), ("texte", "🖼️ Nachrichten"), ("senden", "📨 Senden"),
                ("musik", "🎵 Musik"), ("kanaele", "📺 Kanäle & Rollen"), ("schutz", "🛡️ Schutz"))

        return page(
            "<header>" + (f"<img src='{escape(str(g.icon.url))}' alt=''>" if g.icon else "")
            + f"<div><h1>{escape(g.name)}</h1><a href='/'>← Server wechseln</a></div></header>"
            + (f"<p class='ok weg'>{escape(meldung)}</p>" if meldung else "")
            + "<nav>" + BRAND + "".join((f"<small>{GRUPPEN[a]}</small>" if a in GRUPPEN else "") + f"<a href='#{a}'>{n}</a>"
                                       for a, n in menu) + "</nav>"
            + tab("start", start_tab)
            + tab("verwaltung", mod + fraktionen + immos)
            + tab("rp", "".join(
                card(titel, form("rp", key, "<label>Zusatzinfo (optional)<input name='info'></label>", "📨 Jetzt senden")
                     + "<p>Nachricht und Bild ändern:</p>" + textkarte(key))
                for key, titel in (("rpstart", "🟢 RP Start"), ("rpstopp", "🔴 RP Stopp"))))
            + tab("wirtschaft", wirtschaft)
            + tab("bewerbung", bewerbung_tab) + tab("profil", profil_tab)
            + tab("aktionen", aktionen_tab)
            + tab("kanaele", card("📺 Kanäle", form("kanaele", "channels", f"<div class='grid'>{kanaele}</div>"))
                  + card("🎭 Rollen", form("kanaele", "roles", f"<div class='grid'>{rollenwahl}</div>")))
            + tab("team", card("✅ Verifizierung & Team-Rollen", form("team", "roles", f"<div class='grid'>{teamrollen}</div>"))
                  + laufbahnen + team_tab)
            + tab("texte", "<p>Antippen zum Ändern. Platzhalter: {user} {name} {server} {nummer}. Team-Nachrichten auch {rang} {laufbahn} {grund} {von} {anzahl}</p><input id='suche' placeholder='🔍 Nachricht suchen'>"
                  + "".join(textkarte(k) for k in api.TEXTE if k not in ("rpstart", "rpstopp")))
            + tab("senden", card("📨 Panel senden", form("senden", "panel", panels, "📨 Senden"))
                  + card("📝 Eigenes Embed", form("senden", "embed", embed, "📨 Senden")))
            + tab("musik", card("🎵 Support-Musik", form("musik", "musik", musik)))
            + tab("schutz", card("🛡️ Schutzsysteme", form("schutz", "schutz", schutz))))

    async def bild(request):
        s = session(request)
        g = bot.get_guild(int(request.match_info["gid"]))
        if not s or not g or not darf(s, g):
            raise web.HTTPForbidden()
        key = request.match_info["key"]
        pfad = api.bild_datei(int(request.match_info["gid"]), key) if key in api.TEXTE else None
        if not pfad:
            raise web.HTTPNotFound()
        return web.FileResponse(pfad)

    app = web.Application(client_max_size=9 * 1024 * 1024)
    app.router.add_route("*", "/login", login)
    app.router.add_get("/", landing)
    app.router.add_get("/impressum", impressum)
    app.router.add_get("/servers", home)
    app.router.add_get("/discord", oauth_start)
    app.router.add_get("/callback", oauth_callback)
    app.router.add_get(r"/bild/{gid:\d+}/{key}", bild)
    app.router.add_route("*", r"/server/{gid:\d+}", server)
    runner = web.AppRunner(app)
    await runner.setup()
    try:
        await web.TCPSite(runner, "127.0.0.1" if mit_tunnel else "0.0.0.0", port).start()
        print(f"Dashboard läuft auf Port {port}")
        if mit_tunnel:
            # Tunnel-Modul nur dann laden, wenn der Tunnel wirklich aktiviert ist.
            # Ein normales Hosting mit öffentlichem PORT benötigt tunnel.py nicht.
            try:
                import tunnel
            except ImportError as ex:
                print(f"Dashboard läuft, aber Tunnel-Modul fehlt: {ex}")
            else:
                bot.tunnel_task = asyncio.create_task(tunnel.laufen(port))
    except OSError as ex:
        print(f"Dashboard konnte nicht starten: {ex}")

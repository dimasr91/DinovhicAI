# DinovchicAI
AI
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.button import Button
from kivy.uix.scrollview import ScrollView
from kivy.uix.gridlayout import GridLayout
from kivy.uix.screenmanager import ScreenManager, Screen, NoTransition
from kivy.uix.widget import Widget
from kivy.uix.spinner import Spinner
from kivy.uix.slider import Slider
from kivy.uix.switch import Switch
from kivy.clock import Clock, mainthread
from kivy.metrics import dp
from kivy.utils import get_color_from_hex as C
try:
    from kivy.utils import escape_markup
except ImportError:
    def escape_markup(s):
        return s.replace("[", "&bl;").replace("]", "&br;")
from kivy.core.window import Window
from kivy.core.text import LabelBase
import threading, json, urllib.request, urllib.parse, random, time
import re, ast, operator, datetime, os

# =====================================================
#  НАСТРОЙКИ
# =====================================================
_HERE = os.path.dirname(os.path.abspath(__file__))
SETTINGS_PATH = os.path.join(_HERE, "settings.json")

DEFAULT_SETTINGS = {
    "theme": "palms",
    "ui_ver": 3,
    "lang": "ru",
    "voice_name": None,
    "pitch": 0.7,
    "rate": 0.92,
    "voice_enabled": True,
    "voice_style": "jarvis",
}
SETTINGS = dict(DEFAULT_SETTINGS)

def load_settings():
    try:
        with open(SETTINGS_PATH, "r", encoding="utf-8") as f:
            data = json.load(f)
        for k in DEFAULT_SETTINGS:
            if k in data:
                SETTINGS[k] = data[k]
        if data.get("ui_ver", 0) < 3:      # новая тема «Пальмы» включается один раз
            SETTINGS["theme"] = "palms"
            SETTINGS["ui_ver"] = 3
    except Exception:
        pass

def save_settings():
    try:
        with open(SETTINGS_PATH, "w", encoding="utf-8") as f:
            json.dump(SETTINGS, f, ensure_ascii=False, indent=2)
    except Exception:
        pass

THEMES = {
    "palms":  {"bg": "#4a2f9e", "head": "#2a1668cc", "panel": "#6f55e0", "text": "#ffffff",
               "chat_bg": "#ffffff", "bot": "#ffffff", "user": "#ffe27a",
               "accent": "ff8ae2", "muted": "d6c8ff", "image": True, "shade": 0.34},
    "purple": {"bg": "#8e44ad", "panel": "#6c3483", "text": "#ffffff",
               "chat_bg": "#ffffff", "bot": "#3a1a5c", "user": "#1a5c00"},
    "dark":   {"bg": "#1e1e1e", "panel": "#2d2d2d", "text": "#ffffff",
               "chat_bg": "#121212", "bot": "#e0e0e0", "user": "#8bc34a"},
    "blue":   {"bg": "#2980b9", "panel": "#1f618d", "text": "#ffffff",
               "chat_bg": "#ffffff", "bot": "#154360", "user": "#1a5c00"},
    "green":  {"bg": "#27ae60", "panel": "#1e8449", "text": "#ffffff",
               "chat_bg": "#ffffff", "bot": "#145a32", "user": "#7d3c00"},
    "pink":   {"bg": "#c0392b", "panel": "#922b21", "text": "#ffffff",
               "chat_bg": "#ffffff", "bot": "#6e2c00", "user": "#1a5c00"},
    "orange":  {"bg": "#d35400", "panel": "#a04000", "text": "#ffffff",
               "chat_bg": "#ffffff", "bot": "#6e2c00", "user": "#1a5c00"},
}
THEME_NAMES = {
    "palms": "Пальмы (закат)", "purple": "Фиолетовая", "dark": "Тёмная", "blue": "Синяя",
    "green": "Зелёная", "pink": "Красная", "orange": "Оранжевая",
}

STYLES = {
    "jarvis": {"name": "Джарвис", "pitch": 0.7, "rate": 0.92, "gender": "male"},
    "claude": {"name": "Claude", "pitch": 1.0, "rate": 1.0, "gender": None},
    "dino":   {"name": "Диновчик", "pitch": 1.3, "rate": 1.1, "gender": None},
    "custom": {"name": "Свой", "pitch": None, "rate": None, "gender": None},
}
STYLE_CYCLE = ["jarvis", "claude", "dino"]

LANGS = {
    "ru": "Русский", "en": "English", "uk": "Українська", "de": "Deutsch",
    "fr": "Français", "es": "Español", "tr": "Türkçe", "ar": "العربية",
}
LANG_PROMPT = {
    "ru": "русском", "en": "английском", "uk": "украинском", "de": "немецком",
    "fr": "французском", "es": "испанском", "tr": "турецком", "ar": "арабском",
}

def current_theme():
    return THEMES.get(SETTINGS.get("theme", "purple"), THEMES["purple"])

load_settings()
Window.clearcolor = C(current_theme()["bg"])

# Небольшая локализация интерфейса (остальные языки -> английский)
STR = {
    "ru": {"talk": "Разговор", "stop": "Стоп", "voice": "Голос", "send": "Отправить",
           "hint": "Спроси что-нибудь...", "settings": "Настройки", "back": "Назад",
           "theme": "Тема", "style": "Стиль голоса", "lang": "Язык", "voice_pick": "Голос озвучки",
           "pitch": "Высота голоса", "rate": "Скорость речи", "voice_on": "Озвучка ответов",
           "test": "Проверить голос", "test_text": "Привет! Я Диновчик, так звучит мой голос.",
           "listen": "Слушаю...", "greet": "Привет! Я Диновчик AI. Нажми «Разговор», и мы поболтаем голосом. 🦕",
           "default_voice": "По умолчанию", "no_voices": "Нет голосов",
           "stt_err": "Не удалось распознать голос 😕", "think": "Думаю...",
           "perm_err": "Нет доступа к микрофону. Разреши его в настройках телефона 🎤",
           "perm": "Разрешения и голос", "mic_ok": "Микрофон: разрешён", "mic_no": "Микрофон: не разрешён",
           "ask_mic": "Разрешить микрофон", "app_settings": "Все разрешения приложения",
           "tts_settings": "Настройки синтеза речи", "install_voices": "Установить голоса",
           "test_mic": "Проверить: скажи что-нибудь", "heard": "Я услышал"},
    "en": {"talk": "Talk", "stop": "Stop", "voice": "Voice", "send": "Send",
           "hint": "Ask something...", "settings": "Settings", "back": "Back",
           "theme": "Theme", "style": "Voice style", "lang": "Language", "voice_pick": "Speech voice",
           "pitch": "Voice pitch", "rate": "Speech rate", "voice_on": "Speak replies",
           "test": "Test voice", "test_text": "Hi! I'm Dinovchik, this is how my voice sounds.",
           "listen": "Listening...", "greet": "Hi! I'm Dinovchik AI. Tap \"Talk\" and let's chat by voice. 🦕",
           "default_voice": "Default", "no_voices": "No voices",
           "stt_err": "Could not recognize speech 😕", "think": "Thinking...",
           "perm_err": "No microphone access. Please allow it in phone settings 🎤",
           "perm": "Permissions & voice", "mic_ok": "Microphone: allowed", "mic_no": "Microphone: not allowed",
           "ask_mic": "Allow microphone", "app_settings": "All app permissions",
           "tts_settings": "Speech synthesis settings", "install_voices": "Install voices",
           "test_mic": "Test: say something", "heard": "I heard"},
}
def T(key):
    lang = SETTINGS.get("lang", "ru")
    d = STR.get(lang) or STR["en"]
    return d.get(key) or STR["ru"].get(key, key)

# =====================================================
#  ЭМОДЗИ
# =====================================================
_EMOJI_PATH = os.path.join(_HERE, "NotoEmoji.ttf")
HAS_EMOJI_FONT = os.path.exists(_EMOJI_PATH) and os.path.getsize(_EMOJI_PATH) > 10000
if HAS_EMOJI_FONT:
    try:
        LabelBase.register(name="emoji", fn_regular=_EMOJI_PATH)
    except Exception:
        HAS_EMOJI_FONT = False

_EMOJI_RE = re.compile("[\U0001F000-\U0001FAFF⌀-⏿☀-➿⬀-⯿️‍]+")

def emoji_markup(text):
    if HAS_EMOJI_FONT:
        return _EMOJI_RE.sub(lambda m: "[font=emoji]%s[/font]" % m.group(0), text)
    return _EMOJI_RE.sub("", text)

def icon_text(text, fallback=""):
    out = emoji_markup(text).strip()
    return out if out else fallback

# =====================================================
#  ANDROID / TTS / STT
# =====================================================
ANDROID = False
try:
    from android import activity
    from android.permissions import request_permissions, Permission
    from jnius import autoclass, PythonJavaClass, java_method
    ANDROID = True
except Exception:
    ANDROID = False

JARVIS_PITCH = 0.78
JARVIS_RATE = 0.95

_tts = None
_tts_ready = False
_tts_failed = False
_tts_lang_ok = True
_tts_listener = None
_voices = []
_voice_idx = -1
_speak_pending = False

if ANDROID:
    class _TTSInitListener(PythonJavaClass):
        __javainterfaces__ = ['android/speech/tts/TextToSpeech$OnInitListener']
        __javacontext__ = 'app'

        def __init__(self, callback):
            super().__init__()
            self._callback = callback

        @java_method('(I)V')
        def onInit(self, status):
            try:
                self._callback(status)
            except Exception:
                pass

def _locale_for_lang(lang):
    if lang == "en" and SETTINGS.get("voice_style") == "jarvis":
        return ("en", "GB")
    return {"ru": ("ru", "RU"), "en": ("en", "US"), "uk": ("uk", "UA"),
            "de": ("de", "DE"), "fr": ("fr", "FR"), "es": ("es", "ES"),
            "tr": ("tr", "TR"), "ar": ("ar", "SA")}.get(lang, ("ru", "RU"))

def _load_voices_for_lang(lang):
    global _voices, _voice_idx
    _voices = []
    _voice_idx = -1
    try:
        voices = _tts.getVoices()
        if voices is None:
            return
        found = []
        it = voices.iterator()
        while it.hasNext():
            v = it.next()
            try:
                if str(v.getLocale().getLanguage()) == lang:
                    found.append(v)
            except Exception:
                pass
        found.sort(key=lambda v: str(v.getName()))
        _voices = found
    except Exception:
        _voices = []

def _apply_saved_voice():
    global _voice_idx
    name = SETTINGS.get("voice_name")
    if not name or not _voices:
        return
    for i, v in enumerate(_voices):
        try:
            if str(v.getName()) == name:
                _voice_idx = i
                _tts.setVoice(v)
                return
        except Exception:
            pass

def _on_tts_init(status):
    global _tts_ready, _tts_failed, _tts_lang_ok
    try:
        for _ in range(20):
            if _tts is not None:
                break
            time.sleep(0.05)
        TextToSpeech = autoclass('android.speech.tts.TextToSpeech')
        Locale = autoclass('java.util.Locale')
        if _tts is None or status != TextToSpeech.SUCCESS:
            _tts_failed = True
            return
        lang, country = _locale_for_lang(SETTINGS.get("lang", "ru"))
        res = _tts.setLanguage(Locale(lang, country))
        _tts_lang_ok = res not in (TextToSpeech.LANG_MISSING_DATA,
                                   TextToSpeech.LANG_NOT_SUPPORTED)
        _tts.setPitch(float(SETTINGS.get("pitch", JARVIS_PITCH)))
        _tts.setSpeechRate(float(SETTINGS.get("rate", JARVIS_RATE)))
        _load_voices_for_lang(lang)
        _apply_saved_voice()
        _tts_ready = True
    except Exception:
        _tts_failed = True

def init_tts():
    global _tts, _tts_listener, _tts_failed
    if not ANDROID or _tts is not None:
        return
    try:
        PythonActivity = autoclass('org.kivy.android.PythonActivity')
        TextToSpeech = autoclass('android.speech.tts.TextToSpeech')
        _tts_listener = _TTSInitListener(_on_tts_init)
        _tts = TextToSpeech(PythonActivity.mActivity, _tts_listener)
    except Exception:
        _tts = None
        _tts_failed = True

def voice_labels():
    out = []
    for i, v in enumerate(_voices):
        try:
            out.append("%d. %s" % (i + 1, str(v.getName())))
        except Exception:
            out.append("%d." % (i + 1))
    return out

def set_voice_by_index(i):
    global _voice_idx
    if not (0 <= i < len(_voices)) or _tts is None:
        return None
    try:
        v = _voices[i]
        _voice_idx = i
        _tts.setVoice(v)
        _tts.setPitch(float(SETTINGS.get("pitch", JARVIS_PITCH)))
        _tts.setSpeechRate(float(SETTINGS.get("rate", JARVIS_RATE)))
        SETTINGS["voice_name"] = str(v.getName())
        save_settings()
        return str(v.getName())
    except Exception:
        return None

def refresh_tts_lang():
    global _tts_lang_ok
    if not ANDROID or _tts is None or not _tts_ready:
        return
    try:
        TextToSpeech = autoclass('android.speech.tts.TextToSpeech')
        Locale = autoclass('java.util.Locale')
        lang, country = _locale_for_lang(SETTINGS.get("lang", "ru"))
        res = _tts.setLanguage(Locale(lang, country))
        _tts_lang_ok = res not in (TextToSpeech.LANG_MISSING_DATA,
                                   TextToSpeech.LANG_NOT_SUPPORTED)
        SETTINGS["voice_name"] = None
        _load_voices_for_lang(lang)
    except Exception:
        pass

def refresh_tts_pitch_rate():
    if ANDROID and _tts is not None and _tts_ready:
        try:
            _tts.setPitch(float(SETTINGS.get("pitch", JARVIS_PITCH)))
            _tts.setSpeechRate(float(SETTINGS.get("rate", JARVIS_RATE)))
        except Exception:
            pass

def apply_voice_style(key):
    st = STYLES.get(key)
    if not st:
        return
    SETTINGS["voice_style"] = key
    if key != "custom":
        SETTINGS["pitch"] = st["pitch"]
        SETTINGS["rate"] = st["rate"]
    refresh_tts_lang()  # перезагружает голоса (для Джарвиса на английском — en-GB)
    gender = st.get("gender")
    if gender == "male" and _voices:
        for i, v in enumerate(_voices):
            try:
                n = str(v.getName()).lower()
                if "male" in n and "female" not in n:
                    set_voice_by_index(i)
                    break
            except Exception:
                pass
    refresh_tts_pitch_rate()
    save_settings()

def clean_for_speech(text):
    t = _EMOJI_RE.sub("", text)
    t = re.sub(r"https?://\S+", "", t)
    t = re.sub(r"[\[\]\*_#`~|<>]", " ", t)
    return re.sub(r"\s+", " ", t).strip()[:1500]

def speak(text, force=False):
    global _speak_pending
    if not ANDROID:
        return
    if not force and not SETTINGS.get("voice_enabled", True):
        return
    clean = clean_for_speech(text)
    if not clean:
        return

    def _run():
        global _speak_pending
        try:
            if _tts is None:
                init_tts()
            for _ in range(50):
                if _tts_ready or _tts_failed:
                    break
                time.sleep(0.1)
            if _tts is None or not _tts_ready:
                return
            _tts.speak(clean, 0, None, "dino")
        except Exception:
            pass
        finally:
            _speak_pending = False
    _speak_pending = True
    threading.Thread(target=_run, daemon=True).start()

def stop_speaking():
    if ANDROID and _tts is not None and _tts_ready:
        try:
            _tts.stop()
        except Exception:
            pass

def is_speaking():
    if _speak_pending:
        return True
    if ANDROID and _tts is not None and _tts_ready:
        try:
            return bool(_tts.isSpeaking())
        except Exception:
            return False
    return False

def shutdown_tts():
    global _tts, _tts_ready
    if _tts is not None:
        try:
            _tts.stop()
            _tts.shutdown()
        except Exception:
            pass
    _tts = None
    _tts_ready = False

# ---------- STT ----------
_STT_REQUEST = 1001
_stt_callback = None
_stt_bound = False

def _on_activity_result(requestCode, resultCode, intent):
    global _stt_callback
    if requestCode != _STT_REQUEST:
        return
    cb, _stt_callback = _stt_callback, None
    if cb is None:
        return
    text = None
    try:
        Activity = autoclass('android.app.Activity')
        RecognizerIntent = autoclass('android.speech.RecognizerIntent')
        if resultCode == Activity.RESULT_OK and intent is not None:
            results = intent.getStringArrayListExtra(RecognizerIntent.EXTRA_RESULTS)
            if results is not None and results.size() > 0:
                text = str(results.get(0))
    except Exception:
        text = None
    Clock.schedule_once(lambda dt: cb(text, None), 0)

def init_stt():
    global _stt_bound
    if not ANDROID or _stt_bound:
        return
    try:
        activity.bind(on_activity_result=_on_activity_result)
        _stt_bound = True
    except Exception:
        pass

def _start_listen_dialog(callback):
    global _stt_callback
    if not ANDROID:
        Clock.schedule_once(lambda dt: callback(None, "not_android"), 0)
        return
    try:
        PythonActivity = autoclass('org.kivy.android.PythonActivity')
        Intent = autoclass('android.content.Intent')
        RecognizerIntent = autoclass('android.speech.RecognizerIntent')
        _stt_callback = callback
        intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH)
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
                        RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
        lang, country = _locale_for_lang(SETTINGS.get("lang", "ru"))
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, "%s-%s" % (lang, country))
        intent.putExtra(RecognizerIntent.EXTRA_PROMPT, T("listen"))
        PythonActivity.mActivity.startActivityForResult(intent, _STT_REQUEST)
    except Exception:
        _stt_callback = None
        Clock.schedule_once(lambda dt: callback(None, "unavailable"), 0)

# ---------- Непрерывное распознавание (без окна Google) ----------
_recognizer = None
_rec_listener = None
_rec_cb = None

def _err_name(code):
    if code in (6, 7):
        return "silence"
    if code == 8:
        return "busy"
    if code == 9:
        return "perm"
    return "error"

def _rec_deliver(text, err):
    global _rec_cb
    cb, _rec_cb = _rec_cb, None
    if cb is not None:
        Clock.schedule_once(lambda dt: cb(text, err), 0)

if ANDROID:
    from android.runnable import run_on_ui_thread

    class _RecListener(PythonJavaClass):
        __javainterfaces__ = ['android/speech/RecognitionListener']
        __javacontext__ = 'app'

        @java_method('(Landroid/os/Bundle;)V')
        def onReadyForSpeech(self, params):
            pass

        @java_method('()V')
        def onBeginningOfSpeech(self):
            pass

        @java_method('(F)V')
        def onRmsChanged(self, rms):
            pass

        @java_method('([B)V')
        def onBufferReceived(self, buf):
            pass

        @java_method('()V')
        def onEndOfSpeech(self):
            pass

        @java_method('(I)V')
        def onError(self, error):
            _rec_deliver(None, _err_name(error))

        @java_method('(Landroid/os/Bundle;)V')
        def onResults(self, results):
            text = None
            try:
                SR = autoclass('android.speech.SpeechRecognizer')
                lst = results.getStringArrayList(SR.RESULTS_RECOGNITION)
                if lst is not None and lst.size() > 0:
                    text = str(lst.get(0))
            except Exception:
                text = None
            _rec_deliver(text, None if text else "silence")

        @java_method('(Landroid/os/Bundle;)V')
        def onPartialResults(self, partial):
            pass

        @java_method('(ILandroid/os/Bundle;)V')
        def onEvent(self, event_type, params):
            pass

    @run_on_ui_thread
    def _ui_start_listen():
        global _recognizer, _rec_listener
        try:
            PythonActivity = autoclass('org.kivy.android.PythonActivity')
            SR = autoclass('android.speech.SpeechRecognizer')
            Intent = autoclass('android.content.Intent')
            RI = autoclass('android.speech.RecognizerIntent')
            ctx = PythonActivity.mActivity
            if not SR.isRecognitionAvailable(ctx):
                _rec_deliver(None, "unavailable")
                return
            if _recognizer is None:
                _rec_listener = _RecListener()
                _recognizer = SR.createSpeechRecognizer(ctx)
                _recognizer.setRecognitionListener(_rec_listener)
            intent = Intent(RI.ACTION_RECOGNIZE_SPEECH)
            intent.putExtra(RI.EXTRA_LANGUAGE_MODEL, RI.LANGUAGE_MODEL_FREE_FORM)
            lang, country = _locale_for_lang(SETTINGS.get("lang", "ru"))
            intent.putExtra(RI.EXTRA_LANGUAGE, "%s-%s" % (lang, country))
            intent.putExtra(RI.EXTRA_MAX_RESULTS, 1)
            _recognizer.startListening(intent)
        except Exception:
            _rec_deliver(None, "unavailable")

    @run_on_ui_thread
    def _ui_stop_listen():
        global _recognizer
        try:
            if _recognizer is not None:
                _recognizer.cancel()
                _recognizer.destroy()
        except Exception:
            pass
        _recognizer = None

def start_listen(callback):
    global _rec_cb
    if not ANDROID:
        Clock.schedule_once(lambda dt: callback(None, "not_android"), 0)
        return

    def _wrap(text, err):
        if err == "unavailable":
            _start_listen_dialog(callback)  # запасной вариант: окно Google
            return
        callback(text, err)
    _rec_cb = _wrap
    _ui_start_listen()

def stop_listen():
    global _rec_cb
    _rec_cb = None
    if ANDROID:
        _ui_stop_listen()

# ---------- Разрешения / системные настройки ----------
def has_mic_permission():
    if not ANDROID:
        return True
    try:
        from android.permissions import check_permission
        return bool(check_permission(Permission.RECORD_AUDIO))
    except Exception:
        return False

def ask_mic_permission():
    if not ANDROID:
        return
    try:
        request_permissions([Permission.RECORD_AUDIO])
    except Exception:
        pass

def open_android_settings(kind):
    if not ANDROID:
        return
    try:
        Intent = autoclass('android.content.Intent')
        PA = autoclass('org.kivy.android.PythonActivity')
        if kind == "app":
            Settings = autoclass('android.provider.Settings')
            Uri = autoclass('android.net.Uri')
            intent = Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS)
            intent.setData(Uri.fromParts("package", PA.mActivity.getPackageName(), None))
        elif kind == "tts":
            intent = Intent("com.android.settings.TTS_SETTINGS")
        else:
            intent = Intent("android.speech.tts.engine.INSTALL_TTS_DATA")
        PA.mActivity.startActivity(intent)
    except Exception:
        pass

# =====================================================
#  ПАМЯТЬ / ВЕЖЛИВОСТЬ
# =====================================================
MEMORY = {"name": None}
MAX_HISTORY = 14
MAX_INPUT = 2000
MAX_WIDGETS = 80   # максимум сообщений на экране (оптимизация)

POLITE_REPLIES = {
    "спасибо": ["Пожалуйста! 😊", "Да не за что! 🦕", "Обращайся! 😄"],
    "благодарю": ["Всегда рад помочь! 😊", "Пожалуйста! 🦕"],
    "пожалуйста": ["Не за что! 😊", "Обращайся ещё! 🦕"],
    "спс": ["Пожалуйста! 😊", "Не за что! 🦕"],
}
def is_polite(msg):
    m = msg.lower().strip()
    for key in POLITE_REPLIES:
        if m == key or (key in m and len(m) < 20):
            return random.choice(POLITE_REPLIES[key])
    return None

# =====================================================
#  КАЛЬКУЛЯТОР
# =====================================================
_OPS = {
    ast.Add: operator.add, ast.Sub: operator.sub,
    ast.Mult: operator.mul, ast.Div: operator.truediv,
    ast.Pow: operator.pow, ast.Mod: operator.mod,
    ast.USub: operator.neg, ast.UAdd: operator.pos,
}
def _eval(node):
    if isinstance(node, ast.Expression):
        return _eval(node.body)
    if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
        return node.value
    if isinstance(node, ast.BinOp) and type(node.op) in _OPS:
        left, right = _eval(node.left), _eval(node.right)
        if isinstance(node.op, ast.Pow) and abs(right) > 100:
            raise ValueError("too big")
        return _OPS[type(node.op)](left, right)
    if isinstance(node, ast.UnaryOp) and type(node.op) in _OPS:
        return _OPS[type(node.op)](_eval(node.operand))
    raise ValueError("bad expr")

def try_math(text):
    t = text.lower().strip()
    t = re.sub(r"^(сколько будет|сколько|посчитай|реши|вычисли)\s*", "", t)
    t = t.rstrip("?= ").replace(",", ".")
    t = t.replace("×", "*").replace("÷", "/").replace("^", "**")
    t = t.replace(" умножить на ", "*").replace(" разделить на ", "/")
    t = t.replace(" плюс ", "+").replace(" минус ", "-")
    t = re.sub(r"(?<=\d)\s*[xх]\s*(?=\d)", "*", t)
    t = re.sub(r"(?<=\d)\s*:\s*(?=\d)", "/", t)
    if not re.fullmatch(r"[\d\s\.\+\-\*/\(\)%]+", t):
        return None
    if not re.search(r"\d\s*[\+\-\*/%]\s*[\d\(]", t):
        return None
    try:
        res = _eval(ast.parse(t, mode="eval"))
        if isinstance(res, float):
            res = round(res, 6)
            if res == int(res):
                res = int(res)
        return random.choice([
            "Получается %s 🦕" % res,
            "Это будет %s 😊" % res,
            "Посчитал: %s 🧮" % res,
        ])
    except ZeroDivisionError:
        return "На ноль делить нельзя 😄"
    except Exception:
        return None

# =====================================================
#  ВРЕМЯ
# =====================================================
_DAYS = ["понедельник", "вторник", "среда", "четверг", "пятница", "суббота", "воскресенье"]
_MONTHS = ["января", "февраля", "марта", "апреля", "мая", "июня", "июля",
           "августа", "сентября", "октября", "ноября", "декабря"]

def try_time(text):
    m = text.lower()
    now = datetime.datetime.now()
    if re.search(r"который час|сколько времени|сколько сейчас времени", m):
        return "Сейчас %s ⏰" % now.strftime("%H:%M")
    if re.search(r"какое сегодня число|какая сегодня дата|какой сегодня день|какой сегодня месяц", m):
        return "Сегодня %s, %d %s %d года 📅" % (
            _DAYS[now.weekday()], now.day, _MONTHS[now.month - 1], now.year)
    return None

# =====================================================
#  ИМЯ
# =====================================================
def learn_name(text):
    m = re.search(r"меня зовут\s+([А-Яа-яЁёA-Za-z\-]{2,20})", text, re.IGNORECASE)
    if m:
        name = m.group(1).capitalize()
        if name.lower() not in ("не", "нет", "как", "что", "это"):
            MEMORY["name"] = name
            return name
    return None

# =====================================================
#  ВИКИПЕДИЯ
# =====================================================
def _get_json(url, timeout=8):
    req = urllib.request.Request(url, headers={"User-Agent": "Dinovchik/2.0"})
    with urllib.request.urlopen(req, timeout=timeout) as resp:
        return json.loads(resp.read().decode("utf-8"))

def wiki_search(query):
    try:
        url = "https://ru.wikipedia.org/w/api.php?" + urllib.parse.urlencode({
            "action": "query", "list": "search", "srsearch": query,
            "format": "json", "srlimit": 1,
        })
        hits = _get_json(url)["query"]["search"]
        if not hits:
            return None
        title = hits[0]["title"]
        s = _get_json("https://ru.wikipedia.org/api/rest_v1/page/summary/"
                      + urllib.parse.quote(title.replace(" ", "_")))
        extract = s.get("extract", "")
        if len(extract) > 30:
            return title, extract[:900]
    except Exception:
        pass
    return None

_TOPIC_PREFIX = re.compile(
    r"^(кто такой|кто такая|кто такие|что такое|что значит|расскажи мне про|"
    r"расскажи про|расскажи о|расскажи мне о|где находится|кто был|кто была|"
    r"когда основан|когда основана|что за)\s+", re.IGNORECASE)
_FACT_WORDS = ("кто", "что", "где", "когда", "сколько", "почему", "зачем",
               "как работает", "откуда", "какой", "какая", "какие", "чем")
_SMALLTALK = ("привет", "как дела", "кто ты", "как тебя зовут", "что делаешь",
              "ты кто", "что ты умеешь", "как жизнь", "чем занят")

def wants_wiki(text):
    if SETTINGS.get("lang", "ru") != "ru":
        return None
    t = text.lower().strip()
    if len(t) < 8 or any(w in t for w in _SMALLTALK):
        return None
    m = _TOPIC_PREFIX.match(t)
    if m:
        return t[m.end():].strip(" ?!.")
    if "?" in t and any(t.startswith(w) or (" " + w + " ") in (" " + t + " ") for w in _FACT_WORDS):
        return t.strip(" ?!.")
    return None

# =====================================================
#  ИИ
# =====================================================
def build_system_prompt():
    now = datetime.datetime.now()
    name = MEMORY["name"]
    lang = SETTINGS.get("lang", "ru")
    p = (
        "Ты Диновчик — дружелюбный и очень умный динозаврик-собеседник (Диновчик AI). "
        "Говори как живой, тёплый человек в переписке: просто, "
        "с юмором, без канцелярита и без шаблонных фраз вроде «чем могу помочь». "
        "Отвечай по делу и коротко (обычно 1–4 предложения). "
        "Помни весь разговор и учитывай, о чём говорили раньше. "
        "Иногда задавай уместный встречный вопрос, проявляй интерес и эмоции. "
        "Если не знаешь ответа — честно скажи. "
        "Если тебе дают факты из Википедии и они подходят — опирайся на них. "
        "Сейчас %s, %d %s %d года, время %s. " % (
            _DAYS[now.weekday()], now.day, _MONTHS[now.month - 1],
            now.year, now.strftime("%H:%M"))
    )
    p += "Всегда отвечай на %s языке. " % LANG_PROMPT.get(lang, "русском")
    if MEMORY.get("talk"):
        p += ("Это голосовой разговор: отвечай очень коротко (1–2 фразы), "
              "без списков, эмодзи и markdown, как в живой речи. ")
    if SETTINGS.get("voice_style") == "jarvis":
        p += "Манера речи — спокойная, вежливая, чуть ироничная, как у ИИ-ассистента Джарвис. "
    if name:
        p += "Собеседника зовут %s — иногда обращайся по имени. " % name
    return p

FALLBACKS = [
    "Ой, у меня связь с интернетом барахлит. Повтори чуть позже? 🦕",
    "Хм, не получилось додумать. Спроси ещё раз? 😊",
]

def _post_chat(messages):
    payload = {"model": "openai", "messages": messages, "temperature": 0.8}
    req = urllib.request.Request(
        "https://text.pollinations.ai/openai",
        data=json.dumps(payload).encode("utf-8"),
        headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=30) as resp:
        result = json.loads(resp.read().decode("utf-8"))
        return result["choices"][0]["message"]["content"]

def _get_simple(system, prompt):
    url = ("https://text.pollinations.ai/" + urllib.parse.quote(prompt[:1500])
           + "?system=" + urllib.parse.quote(system[:800]))
    req = urllib.request.Request(url, headers={"User-Agent": "Dinovchik/2.0"})
    with urllib.request.urlopen(req, timeout=30) as resp:
        return resp.read().decode("utf-8")

def clean_reply(r):
    r = r.strip()
    r = re.sub(r"^(Диновчик|Диновчик|Dinovchik|Dinovchik)( AI)?\s*:\s*", "", r)
    return r

def ask_ai(history, user_text, wiki=None):
    system = build_system_prompt()
    content = user_text
    if wiki:
        title, extract = wiki
        content = ("%s\n\n[Справка из Википедии, статья «%s»: %s]" % (user_text, title, extract))
    messages = [{"role": "system", "content": system}]
    messages += history[-MAX_HISTORY:]
    messages.append({"role": "user", "content": content})

    for attempt in range(2):
        try:
            reply = _post_chat(messages)
            if reply and reply.strip():
                return clean_reply(reply)
        except Exception:
            time.sleep(1)
    try:
        reply = _get_simple(system, content)
        if reply and reply.strip():
            return clean_reply(reply)
    except Exception:
        pass
    return random.choice(FALLBACKS)

def process_message(user_text, history):
    user_text = user_text.strip()[:MAX_INPUT]
    ru = SETTINGS.get("lang", "ru") == "ru"
    if ru:
        polite = is_polite(user_text)
        if polite:
            return polite
        new_name = learn_name(user_text)
        if new_name:
            return "Очень приятно, %s! Я Диновчик AI 🦕 Буду помнить твоё имя." % new_name
        math = try_math(user_text)
        if math:
            return math
        tm = try_time(user_text)
        if tm:
            return tm

    wiki = None
    topic = wants_wiki(user_text)
    if topic:
        wiki = wiki_search(topic)

    reply = ask_ai(history, user_text, wiki)
    history.append({"role": "user", "content": user_text})
    history.append({"role": "assistant", "content": reply})
    del history[:-MAX_HISTORY]
    return reply

# =====================================================
#  ФОН ТЕМЫ
# =====================================================
_BG_TEX = None

def _gradient_texture():
    from kivy.graphics.texture import Texture
    stops = [(0.0, (75, 58, 158)), (0.45, (106, 124, 240)),
             (0.75, (244, 166, 232)), (1.0, (255, 240, 200))]
    n = 64
    rows = []
    for k in range(n):
        t = k / float(n - 1)
        for a in range(len(stops) - 1):
            t0, c0 = stops[a]
            t1, c1 = stops[a + 1]
            if t0 <= t <= t1:
                f = (t - t0) / (t1 - t0)
                rows.append(bytes(int(c0[q] + (c1[q] - c0[q]) * f) for q in range(3)))
                break
    rows.reverse()  # в текстуре первая строка — снизу
    tex = Texture.create(size=(1, n), colorfmt="rgb")
    tex.blit_buffer(b"".join(rows), colorfmt="rgb", bufferfmt="ubyte")
    tex.mag_filter = "linear"
    return tex

def get_bg_texture():
    global _BG_TEX
    if _BG_TEX is None:
        tex = None
        try:
            from kivy.core.image import Image as CoreImage
            path = os.path.join(_HERE, "theme_palms.jpg")
            if os.path.exists(path):
                tex = CoreImage(path).texture
        except Exception:
            tex = None
        if tex is None:
            try:
                tex = _gradient_texture()
            except Exception:
                tex = False
        _BG_TEX = tex
    return _BG_TEX or None

class ThemeBg:
    """Фон экрана: сплошной цвет или картинка темы (с затемнением для читаемости)."""
    def __init__(self, widget, key="chat_bg"):
        from kivy.graphics import Color, Rectangle
        self.w = widget
        self.key = key
        with widget.canvas.before:
            self.color = Color(1, 1, 1, 1)
            self.rect = Rectangle(pos=widget.pos, size=widget.size)
            self.shade_color = Color(0, 0, 0, 0)
            self.shade = Rectangle(pos=widget.pos, size=widget.size)
        widget.bind(pos=self._upd, size=self._upd)
        self.refresh()

    def refresh(self):
        th = current_theme()
        tex = get_bg_texture() if th.get("image") else None
        if tex is not None:
            self.rect.texture = tex
            self.color.rgba = (1, 1, 1, 1)
            self.shade_color.rgba = (0.05, 0.0, 0.18, th.get("shade", 0.34))
        else:
            self.rect.texture = None
            self.color.rgba = C(th[self.key])
            self.shade_color.rgba = (0, 0, 0, 0)
        self._upd()

    def _upd(self, *a):
        w = self.w
        for r in (self.rect, self.shade):
            r.pos = w.pos
            r.size = w.size
        tex = self.rect.texture
        if tex is None or w.width <= 0 or w.height <= 0:
            return
        if tex.width < 8:   # градиент: растягиваем целиком
            self.rect.tex_coords = (0, 0, 1, 0, 1, 1, 0, 1)
            return
        tw, tht = tex.size
        sc = max(w.width / float(tw), w.height / float(tht))
        u = w.width / (tw * sc)
        v = w.height / (tht * sc)
        u0, v0 = (1 - u) / 2.0, (1 - v) / 2.0
        self.rect.tex_coords = (u0, v0, u0 + u, v0, u0 + u, v0 + v, u0, v0 + v)

# =====================================================
#  ЗАСТАВКА
# =====================================================
class SplashScreen(Screen):
    def __init__(self, **kw):
        super().__init__(**kw)
        from kivy.graphics import Color, Rectangle, Ellipse
        layout = BoxLayout(orientation="vertical", padding=(dp(20), dp(20)))
        self.bgfx = ThemeBg(self, "bg")
        with layout.canvas.before:
            _c = list(C(current_theme()["bg"]))
            if current_theme().get("image"):
                _c[3] = 0
            Color(*_c)
            self.rect = Rectangle(pos=layout.pos, size=layout.size)
        layout.bind(pos=lambda i, v: setattr(self.rect, 'pos', v),
                    size=lambda i, v: setattr(self.rect, 'size', v))

        oval = BoxLayout(size_hint=(None, None),
                         size=(dp(300), dp(160)),
                         pos_hint={"center_x": 0.5, "center_y": 0.5})
        with oval.canvas.before:
            Color(*C("#ffffff"))
            self.oval = Ellipse(pos=oval.pos, size=oval.size)
        oval.bind(pos=lambda i, v: setattr(self.oval, 'pos', v),
                  size=lambda i, v: setattr(self.oval, 'size', v))

        logo = Label(
            text="[b]ДИНОВЧИК AI[/b]",
            markup=True, font_size=dp(36), color=C("#8e44ad"),
            halign="center", valign="middle", size_hint=(1, 1))
        logo.bind(size=lambda i, v: setattr(i, 'text_size', v))
        oval.add_widget(logo)
        layout.add_widget(oval)

        sub = Label(text="loading...", font_size=dp(18),
                    color=C("#e8d5f5"), halign="center",
                    size_hint_y=None, height=dp(40))
        layout.add_widget(sub)
        self.add_widget(layout)

# =====================================================
#  СООБЩЕНИЕ
# =====================================================
class Msg(Label):
    def __init__(self, text, bot=True, **kw):
        super().__init__(**kw)
        self.size_hint_y = None
        self.markup = True
        self.halign = "left"
        self.valign = "top"
        self.padding = (dp(12), dp(10))
        self.font_size = dp(17)
        self.text_size = (None, None)
        self.bind(width=self._set_text_width, texture_size=self._update_height)
        safe = emoji_markup(escape_markup(text))
        th = current_theme()
        if bot:
            self.color = C(th["bot"])
            self.text = "[b][color=%s]Диновчик:[/color][/b] " % th.get("accent", "8e44ad") + safe
        else:
            self.color = C(th["user"])
            self.text = "[b][color=%s]Ты:[/color][/b] " % th.get("muted", "888888") + safe
        if th.get("image"):
            from kivy.graphics import Color, RoundedRectangle
            with self.canvas.before:
                Color(0.08, 0.03, 0.25, 0.42)
                self._bubble = RoundedRectangle(pos=self.pos, size=self.size,
                                                radius=[dp(14)])
            self.bind(pos=self._upd_bubble, size=self._upd_bubble)

    def _upd_bubble(self, *a):
        self._bubble.pos = self.pos
        self._bubble.size = self.size

    def _set_text_width(self, *a):
        if self.width > dp(40):
            self.text_size = (self.width - dp(24), None)

    def _update_height(self, *a):
        h = self.texture_size[1] + dp(20)
        if h > dp(30):
            self.height = h

# =====================================================
#  ЧАТ
# =====================================================
class ChatScreen(Screen):
    def __init__(self, **kw):
        super().__init__(**kw)
        self.history = []
        self.log = []            # [(text, bot)] для перерисовки при смене темы
        self.talk_mode = False
        self._busy = False
        self._greeted = False
        self._quiet = 0
        self.err_count = 0

        from kivy.graphics import Color, Rectangle
        self.bgfx = ThemeBg(self, "chat_bg")

        root = BoxLayout(orientation="vertical")

        # ---- шапка ----
        head = BoxLayout(size_hint_y=None, height=dp(75),
                         padding=(dp(12), dp(10)), spacing=dp(8))
        with head.canvas.before:
            self.head_color = Color(*C(current_theme()["bg"]))
            self.r = Rectangle(pos=head.pos, size=head.size)
        head.bind(pos=lambda i, v: setattr(self.r, 'pos', v),
                  size=lambda i, v: setattr(self.r, 'size', v))

        self.settings_btn = Button(
            markup=True, size_hint_x=None, width=dp(52),
            text=icon_text("⚙", "Н"), font_size=dp(22), bold=True,
            background_color=C(current_theme()["panel"]), background_normal="")
        self.settings_btn.bind(on_press=self.open_settings)
        head.add_widget(self.settings_btn)

        self.title = Label(
            text="[b]Диновчик AI[/b]",
            markup=True, color=C(current_theme()["text"]),
            halign="center", valign="middle", font_size=dp(26))
        self.title.bind(size=lambda i, v: setattr(i, 'text_size', v))
        head.add_widget(self.title)
        head.add_widget(Widget(size_hint_x=None, width=dp(52)))
        root.add_widget(head)

        # ---- история ----
        sc = ScrollView(size_hint=(1, 1), do_scroll_x=False)
        self.box = GridLayout(cols=1, size_hint_y=None,
                              spacing=dp(5), padding=(dp(8), dp(8)))
        sc.add_widget(self.box)
        root.add_widget(sc)
        self.sc = sc

        # сообщения всегда начинаются сверху, без пролистывания
        def _fit(*a):
            self.box.height = max(self.box.minimum_height, self.sc.height)
        self.box.bind(minimum_height=_fit)
        sc.bind(height=_fit)

        # ---- панель ----
        tools = BoxLayout(size_hint_y=None, height=dp(50),
                          padding=(dp(8), dp(4)), spacing=dp(8))
        self.talk_btn = Button(markup=True, font_size=dp(16), bold=True,
                               background_normal="")
        self.talk_btn.bind(on_press=self.toggle_talk)
        tools.add_widget(self.talk_btn)

        self.pick_btn = Button(markup=True, font_size=dp(16), bold=True,
                               background_normal="")
        self.pick_btn.bind(on_press=self.change_voice)
        tools.add_widget(self.pick_btn)

        self.voice_btn = Button(markup=True, size_hint_x=None, width=dp(80),
                                font_size=dp(18), bold=True, background_normal="")
        self.voice_btn.bind(on_press=self.toggle_voice)
        tools.add_widget(self.voice_btn)
        root.add_widget(tools)

        # ---- ввод ----
        inp = BoxLayout(size_hint_y=None, height=dp(65),
                        padding=(dp(8), dp(8)), spacing=dp(8))
        self.e = TextInput(multiline=False, font_size=dp(18), write_tab=False,
                           unfocus_on_touch=False,       # клавиатура не прячется
                           text_validate_unfocus=False,  # и после «Enter» тоже
                           background_color=(1, 1, 1, 0.93))
        self.e.bind(on_text_validate=self.send)
        inp.add_widget(self.e)
        self.send_btn = Button(size_hint_x=None, width=dp(110), font_size=dp(16),
                               bold=True, background_normal="")
        self.send_btn.bind(on_press=self.send)
        inp.add_widget(self.send_btn)
        root.add_widget(inp)

        self.add_widget(root)
        self.refresh_ui()

    # ---------- интерфейс ----------
    def refresh_ui(self):
        th = current_theme()
        self.bgfx.refresh()
        self.head_color.rgba = C(th.get("head", th["bg"]))
        self.title.color = C(th["text"])
        for b in (self.settings_btn, self.talk_btn, self.pick_btn, self.send_btn):
            b.background_color = C(th["panel"])
        self.voice_btn.background_color = C(th["panel"])
        self.talk_btn.text = icon_text("🎤 ", "") + (T("stop") if self.talk_mode else T("talk"))
        self.pick_btn.text = icon_text("🎭 ", "") + STYLES.get(SETTINGS.get("voice_style", "jarvis"), STYLES["custom"])["name"]
        on = SETTINGS.get("voice_enabled", True)
        self.voice_btn.text = icon_text("🔊" if on else "🔇", "ON" if on else "OFF")
        self.send_btn.text = T("send")
        self.e.hint_text = T("hint")
        self.title.font_size = dp(26)

    def rebuild_messages(self):
        self.box.clear_widgets()
        for text, bot in self.log[-MAX_WIDGETS:]:
            self.box.add_widget(Msg(text, bot=bot))
        self._scroll_down()

    def on_enter(self, *a):
        self.refresh_ui()
        Window.clearcolor = C(current_theme()["bg"])
        if not self._greeted:
            self._greeted = True
            self.add_msg(T("greet"), True)
        else:
            self.rebuild_messages()

    def add_msg(self, text, bot=True):
        self.log.append((text, bot))
        if len(self.log) > MAX_WIDGETS * 2:
            del self.log[:-MAX_WIDGETS]
        self.box.add_widget(Msg(text, bot=bot))
        if len(self.box.children) > MAX_WIDGETS:
            self.box.remove_widget(self.box.children[-1])
        self._scroll_down()

    def _scroll_down(self):
        Clock.schedule_once(lambda dt: setattr(self.sc, 'scroll_y', 0), 0.1)

    def _end_talk(self, msg=None):
        self.talk_mode = False
        MEMORY["talk"] = False
        stop_listen()
        stop_speaking()
        self.refresh_ui()
        if msg:
            self.add_msg(msg, True)

    # ---------- кнопки ----------
    def open_settings(self, *a):
        self._end_talk()
        self.manager.current = "settings"

    def toggle_voice(self, *a):
        SETTINGS["voice_enabled"] = not SETTINGS.get("voice_enabled", True)
        save_settings()
        if not SETTINGS["voice_enabled"]:
            stop_speaking()
        self.refresh_ui()

    def change_voice(self, *a):
        cur = SETTINGS.get("voice_style", "jarvis")
        if cur in STYLE_CYCLE:
            nxt = STYLE_CYCLE[(STYLE_CYCLE.index(cur) + 1) % len(STYLE_CYCLE)]
        else:
            nxt = STYLE_CYCLE[0]
        apply_voice_style(nxt)
        self.refresh_ui()
        self.add_msg("%s: %s" % (T("voice"), STYLES[nxt]["name"]), True)
        speak(T("test_text"), force=True)

    # ---------- отправка ----------
    def send(self, *a):
        text = self.e.text.strip()
        if not text:
            return
        self.e.text = ""
        self._submit(text)
        Clock.schedule_once(lambda dt: setattr(self.e, 'focus', True), 0.1)

    def _submit(self, text):
        if self._busy:
            return
        self._busy = True
        stop_speaking()
        self.add_msg(text, False)
        self.add_msg(T("think"), True)
        threading.Thread(target=self._worker, args=(text,), daemon=True).start()

    def _worker(self, text):
        try:
            reply = process_message(text, self.history)
        except Exception:
            reply = random.choice(FALLBACKS)
        self._show_reply(reply)

    @mainthread
    def _show_reply(self, reply):
        # заменяем «Думаю...» настоящим ответом
        if self.log and self.box.children:
            self.log.pop()
            self.box.remove_widget(self.box.children[0])
        self.add_msg(reply, True)
        self._busy = False
        speak(reply, force=self.talk_mode)
        if self.talk_mode:
            self._quiet = 0
            Clock.schedule_once(self._wait_speech, 0.6)

    # ---------- режим разговора ----------
    def toggle_talk(self, *a):
        self.talk_mode = not self.talk_mode
        MEMORY["talk"] = self.talk_mode
        self.err_count = 0
        self.refresh_ui()
        if self.talk_mode:
            init_stt()
            init_tts()
            stop_speaking()
            self._listen()
        else:
            self._end_talk()

    def _listen(self, *a):
        if not self.talk_mode:
            return
        start_listen(self._on_heard)

    def _on_heard(self, text, err):
        if not self.talk_mode:
            return
        if text:
            self.err_count = 0
            self._submit(text)
            return
        if err in ("not_android", "unavailable"):
            self._end_talk(T("stt_err"))
            return
        if err == "perm":
            self._end_talk(T("perm_err"))
            return
        if err == "silence":
            Clock.schedule_once(self._listen, 0.3)
            return
        if err == "busy":
            Clock.schedule_once(self._listen, 1.0)
            return
        self.err_count += 1
        if self.err_count >= 4:
            self._end_talk(T("stt_err"))
            return
        Clock.schedule_once(self._listen, 1.2)

    def _wait_speech(self, dt):
        if not self.talk_mode:
            return
        if self._busy or is_speaking():
            self._quiet = 0
            Clock.schedule_once(self._wait_speech, 0.4)
            return
        self._quiet += 1
        if self._quiet < 2:
            Clock.schedule_once(self._wait_speech, 0.4)
        else:
            self._quiet = 0
            Clock.schedule_once(self._listen, 0.2)

# =====================================================
#  НАСТРОЙКИ
# =====================================================
class SettingsScreen(Screen):
    def __init__(self, **kw):
        super().__init__(**kw)
        self.bgfx = ThemeBg(self, "bg")
        self._building = False
        self.root_box = BoxLayout(orientation="vertical")
        self.add_widget(self.root_box)

    def on_pre_enter(self, *a):
        self.build_ui()

    def _label(self, text):
        l = Label(text=text, font_size=dp(17), bold=True, halign="left",
                  valign="middle", size_hint_y=None, height=dp(32),
                  color=C(current_theme()["text"]))
        l.bind(size=lambda i, v: setattr(i, 'text_size', v))
        return l

    def _spinner(self, text, values, on_select, height=dp(46)):
        th = current_theme()
        sp = Spinner(text=text, values=values, size_hint_y=None, height=height,
                     font_size=dp(16), background_normal="",
                     background_color=C(th["panel"]), color=C("#ffffff"))
        sp.bind(text=on_select)
        return sp

    def build_ui(self):
        th = current_theme()
        self._building = True
        self.bgfx.refresh()
        Window.clearcolor = C(th["bg"])
        self.root_box.clear_widgets()

        # шапка с кнопкой «назад» слева
        head = BoxLayout(size_hint_y=None, height=dp(65),
                         padding=(dp(12), dp(8)), spacing=dp(8))
        back = Button(text=icon_text("◀ ", "<") + T("back"), markup=True,
                      size_hint_x=None, width=dp(120), font_size=dp(16), bold=True,
                      background_normal="", background_color=C(th["panel"]))
        back.bind(on_press=self.go_back)
        head.add_widget(back)
        ttl = Label(text="[b]%s[/b]" % T("settings"), markup=True,
                    font_size=dp(24), color=C(th["text"]))
        head.add_widget(ttl)
        head.add_widget(Widget(size_hint_x=None, width=dp(120)))
        self.root_box.add_widget(head)

        sc = ScrollView(do_scroll_x=False)
        col = GridLayout(cols=1, size_hint_y=None, spacing=dp(8),
                         padding=(dp(14), dp(10)))
        col.bind(minimum_height=col.setter('height'))

        # тема
        col.add_widget(self._label(T("theme")))
        col.add_widget(self._spinner(
            THEME_NAMES.get(SETTINGS["theme"], "Фиолетовая"),
            list(THEME_NAMES.values()), self.on_theme))

        # стиль голоса
        col.add_widget(self._label(T("style")))
        col.add_widget(self._spinner(
            STYLES.get(SETTINGS.get("voice_style", "jarvis"), STYLES["custom"])["name"],
            [v["name"] for v in STYLES.values()], self.on_style))

        # язык
        col.add_widget(self._label(T("lang")))
        col.add_widget(self._spinner(
            LANGS.get(SETTINGS["lang"], "Русский"),
            list(LANGS.values()), self.on_lang))

        # голос
        col.add_widget(self._label(T("voice_pick")))
        labels = voice_labels()
        cur = T("default_voice")
        if 0 <= _voice_idx < len(labels):
            cur = labels[_voice_idx]
        self.voice_spinner = self._spinner(
            cur, [T("default_voice")] + labels if labels else [T("no_voices")],
            self.on_voice)
        col.add_widget(self.voice_spinner)

        # высота голоса
        col.add_widget(self._label(T("pitch")))
        self.pitch = Slider(min=0.5, max=1.5, value=float(SETTINGS["pitch"]),
                            size_hint_y=None, height=dp(40))
        self.pitch.bind(on_touch_up=self.on_slider_release)
        col.add_widget(self.pitch)

        # скорость
        col.add_widget(self._label(T("rate")))
        self.rate = Slider(min=0.5, max=1.5, value=float(SETTINGS["rate"]),
                           size_hint_y=None, height=dp(40))
        self.rate.bind(on_touch_up=self.on_slider_release)
        col.add_widget(self.rate)

        # озвучка вкл/выкл
        row = BoxLayout(size_hint_y=None, height=dp(46), spacing=dp(8))
        row.add_widget(self._label(T("voice_on")))
        sw = Switch(active=bool(SETTINGS.get("voice_enabled", True)),
                    size_hint_x=None, width=dp(90))
        sw.bind(active=self.on_voice_switch)
        row.add_widget(sw)
        col.add_widget(row)

        # разрешения
        col.add_widget(self._label(T("perm")))
        self.perm_label = self._label("")
        col.add_widget(self.perm_label)
        self._refresh_perm()
        for txt, fn in (
                (T("ask_mic"), self.ask_perm),
                (T("app_settings"), lambda *a: open_android_settings("app")),
                (T("tts_settings"), lambda *a: open_android_settings("tts")),
                (T("install_voices"), lambda *a: open_android_settings("install")),
                (T("test_mic"), self.test_mic)):
            b = Button(text=txt, size_hint_y=None, height=dp(48), font_size=dp(16),
                       bold=True, background_normal="", background_color=C(th["panel"]))
            b.bind(on_press=fn)
            col.add_widget(b)
        self.mic_status = Label(text="", font_size=dp(16), size_hint_y=None,
                                height=dp(60), halign="left", valign="middle",
                                color=C(th["text"]))
        self.mic_status.bind(size=lambda i, v: setattr(i, 'text_size', v))
        col.add_widget(self.mic_status)

        # проверка голоса
        test = Button(text=icon_text("🔊 ", "") + T("test"), markup=True,
                      size_hint_y=None, height=dp(50), font_size=dp(17), bold=True,
                      background_normal="", background_color=C(th["panel"]))
        test.bind(on_press=lambda *a: speak(T("test_text"), force=True))
        col.add_widget(test)

        sc.add_widget(col)
        self.root_box.add_widget(sc)
        self._building = False

    # ---------- обработчики ----------
    def _refresh_perm(self):
        self.perm_label.text = T("mic_ok") if has_mic_permission() else T("mic_no")

    def ask_perm(self, *a):
        ask_mic_permission()
        Clock.schedule_once(lambda dt: self._refresh_perm(), 1.5)
        Clock.schedule_once(lambda dt: self._refresh_perm(), 5)

    def test_mic(self, *a):
        if not has_mic_permission():
            self.ask_perm()
            return
        init_stt()
        self.mic_status.text = T("listen")
        start_listen(self._mic_done)

    def _mic_done(self, text, err):
        if text:
            msg = "%s: %s" % (T("heard"), text)
            speak(msg, force=True)   # он повторяет услышанное вслух
        else:
            msg = T("stt_err")
        try:
            self.mic_status.text = msg
        except Exception:
            pass

    def on_theme(self, sp, text):
        if self._building:
            return
        for k, v in THEME_NAMES.items():
            if v == text:
                SETTINGS["theme"] = k
        save_settings()
        self.build_ui()

    def on_lang(self, sp, text):
        if self._building:
            return
        for k, v in LANGS.items():
            if v == text:
                SETTINGS["lang"] = k
        save_settings()
        refresh_tts_lang()
        save_settings()
        self.build_ui()

    def on_style(self, sp, text):
        if self._building:
            return
        for k, v in STYLES.items():
            if v["name"] == text:
                apply_voice_style(k)
        self.build_ui()
        speak(T("test_text"), force=True)

    def on_voice(self, sp, text):
        if self._building:
            return
        labels = voice_labels()
        if text in labels:
            if set_voice_by_index(labels.index(text)):
                speak(T("test_text"), force=True)
        elif text == T("default_voice"):
            SETTINGS["voice_name"] = None
            save_settings()

    def on_slider_release(self, slider, touch):
        # сохраняем и применяем только когда палец отпущен (меньше нагрузка)
        p, r = round(self.pitch.value, 2), round(self.rate.value, 2)
        if p == SETTINGS["pitch"] and r == SETTINGS["rate"]:
            return False
        SETTINGS["pitch"], SETTINGS["rate"] = p, r
        SETTINGS["voice_style"] = "custom"
        save_settings()
        refresh_tts_pitch_rate()
        return False

    def on_voice_switch(self, sw, value):
        if self._building:
            return
        SETTINGS["voice_enabled"] = bool(value)
        save_settings()
        if not value:
            stop_speaking()

    def go_back(self, *a):
        SETTINGS["pitch"] = round(self.pitch.value, 2)
        SETTINGS["rate"] = round(self.rate.value, 2)
        save_settings()
        refresh_tts_pitch_rate()
        self.manager.current = "chat"

# =====================================================
#  ПРИЛОЖЕНИЕ
# =====================================================
class DinovchikApp(App):
    title = "Диновчик AI"

    def build(self):
        Window.softinput_mode = "resize"
        if ANDROID:
            try:
                request_permissions([Permission.RECORD_AUDIO, Permission.INTERNET])
            except Exception:
                pass
            init_tts()
            init_stt()
        self.sm = ScreenManager(transition=NoTransition())
        self.sm.add_widget(SplashScreen(name="splash"))
        self.sm.add_widget(ChatScreen(name="chat"))
        self.sm.add_widget(SettingsScreen(name="settings"))
        self.sm.current = "splash"
        Clock.schedule_once(lambda dt: setattr(self.sm, "current", "chat"), 2)
        Window.bind(on_keyboard=self._on_key)
        return self.sm

    def _on_key(self, window, key, *a):
        if key == 27:  # Back на Android
            if self.sm.current == "settings":
                self.sm.get_screen("settings").go_back()
                return True
        return False

    def on_pause(self):
        try:
            self.sm.get_screen("chat")._end_talk()
        except Exception:
            stop_speaking()
        return True

    def on_resume(self):
        pass

    def on_stop(self):
        stop_listen()
        shutdown_tts()

if __name__ == "__main__":
    DinovchikApp().run()

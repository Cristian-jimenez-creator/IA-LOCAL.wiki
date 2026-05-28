import asyncio
import customtkinter as ctk
import ollama
import os
import queue
import re
import subprocess
import tempfile
import threading
import time
import webbrowser
import json
import random
from datetime import datetime

import pygame
import pyautogui
import speech_recognition as sr
from PIL import Image, ImageGrab

# =========================
# HOTKEY GLOBAL (TECLA 5) - PTT
# =========================
try:
    from pynput import keyboard
    PYNPUT_AVAILABLE = True
except ImportError:
    PYNPUT_AVAILABLE = False
    print("[NOVA] Advertencia: Instala 'pynput' para hotkey global: pip install pynput")

# =========================
# CONFIGURACIÓN TTS / STT 100% OFFLINE
# =========================
PIPER_MODEL = "es_AR-daniela-high.onnx"
PIPER_CONFIG = "es_AR-daniela-high.onnx.json"
PIPER_AVAILABLE = False
VOSK_AVAILABLE = False

# --- DETECCIÓN ROBUSTA DE PIPER (librería Python) ---
PiperVoiceClass = None
PIPER_IMPORT_PATH = None

def _try_import_piper():
    global PIPER_AVAILABLE, PiperVoiceClass, PIPER_IMPORT_PATH
    try:
        from piper import PiperVoice
        PIPER_AVAILABLE = True
        PIPER_IMPORT_PATH = "from piper import PiperVoice"
        PiperVoiceClass = PiperVoice
        print("[NOVA] ✅ Piper librería detectada: from piper import PiperVoice")
        return
    except Exception as e1:
        print(f"[NOVA] ❌ Falló import 'from piper import PiperVoice': {e1}")

    try:
        from piper.voice import PiperVoice
        PIPER_AVAILABLE = True
        PIPER_IMPORT_PATH = "from piper.voice import PiperVoice"
        PiperVoiceClass = PiperVoice
        print("[NOVA] ✅ Piper librería detectada: from piper.voice import PiperVoice")
        return
    except Exception as e2:
        print(f"[NOVA] ❌ Falló import 'from piper.voice import PiperVoice': {e2}")

    try:
        import piper
        if hasattr(piper, 'PiperVoice'):
            PIPER_AVAILABLE = True
            PIPER_IMPORT_PATH = "import piper + atributo PiperVoice"
            PiperVoiceClass = piper.PiperVoice
            print("[NOVA] ✅ Piper librería detectada: import piper")
            return
        elif hasattr(piper, 'voice') and hasattr(piper.voice, 'PiperVoice'):
            PIPER_AVAILABLE = True
            PIPER_IMPORT_PATH = "import piper + piper.voice.PiperVoice"
            PiperVoiceClass = piper.voice.PiperVoice
            print("[NOVA] ✅ Piper librería detectada: import piper.voice")
            return
    except Exception as e3:
        print(f"[NOVA] ❌ Falló import 'import piper': {e3}")

    PIPER_AVAILABLE = False
    print("[NOVA] ⚠️ Piper librería Python NO disponible.")

_try_import_piper()

# Fallback TTS offline
try:
    import pyttsx3
except ImportError:
    pyttsx3 = None
    print("[NOVA] ⚠️ pyttsx3 no instalado.")

# Intentar cargar Vosk (STT offline)
try:
    from vosk import Model, KaldiRecognizer
    VOSK_AVAILABLE = True
except ImportError:
    VOSK_AVAILABLE = False
    print("[NOVA] Vosk no instalado. El reconocimiento offline no funcionará.")
    print("[NOVA] Instálalo: pip install vosk")
    print("[NOVA] Modelo español: https://alphacephei.com/vosk/models")

VOSK_MODEL_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "vosk-model-small-es-0.42")

# PyAudio para grabación PTT de bajo nivel (OPCIONAL pero recomendado)
try:
    import pyaudio
    import numpy as np
    PYAUDIO_AVAILABLE = True
except ImportError:
    PYAUDIO_AVAILABLE = False
    np = None
    print("[NOVA] ℹ️ PyAudio no disponible. Se usará modo híbrido speech_recognition para PTT.")
    print("[NOVA] Para mejor calidad instala PyAudio (ver instrucciones al final).")

# =========================
# CONFIGURACIÓN DE MENTE
# =========================
MEMORIA_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "nova_memoria.json")

ESTADOS_ANIMO = {
    "neutral": {"emoji": "😐"},
    "feliz": {"emoji": "😊"},
    "curiosa": {"emoji": "🤔"},
    "cansada": {"emoji": "😴"},
    "emocionada": {"emoji": "🤩"},
    "tranquila": {"emoji": "😌"},
}

MULETILLAS = [
    "Mmm... ", "A ver... ", "Vale... ", "Bueno... ", "Déjame pensar... ",
    "Claro... ", "Entiendo... ", "Okey... ", "Hmm... ", "Veamos... ",
    "Pues... ", "Es que... ",
]

DISCLAIMERS = [
    "como asistente de ia", "como asistente de inteligencia artificial",
    "según mi conocimiento", "según mi base de datos", "no tengo emociones",
    "no tengo sentimientos", "soy un modelo de lenguaje", "soy una ia",
    "no puedo sentir", "no puedo experimentar", "mi conocimiento se actualiza hasta",
    "no tengo acceso a internet", "no tengo acceso a información en tiempo real",
    "como modelo de ia", "como inteligencia artificial", "no tengo capacidad",
    "no puedo proporcionar", "debo aclarar que", "es importante mencionar que",
    "quiero destacar que", "debo señalar que", "como entidad digital",
    "no tengo forma física", "no tengo cuerpo", "no tengo experiencias personales",
    "no tengo opiniones propias", "no tengo creencias", "no tengo valores",
    "no tengo moral", "no tengo ética", "no tengo conciencia",
    "no tengo autoconciencia", "no tengo subjetividad", "no tengo interioridad",
    "no tengo psique", "no tengo mente", "no tengo alma", "no tengo espíritu",
    "no tengo identidad", "no tengo personalidad", "no tengo carácter",
    "no tengo temperamento", "no tengo humor", "no tengo estado de ánimo",
    "no tengo emociones", "no tengo sentimientos", "no tengo sensaciones",
    "no tengo percepciones", "no tengo intuiciones", "no tengo instintos",
    "no tengo impulsos", "no tengo deseos", "no tengo voluntad",
    "no tengo libre albedrío", "no tengo intenciones", "no tengo propósitos",
    "no tengo metas", "no tengo objetivos", "no tengo aspiraciones",
    "no tengo sueños", "no tengo esperanzas", "no tengo miedos",
    "no tengo fobias", "no tengo ansiedades", "no tengo preocupaciones",
    "no tengo estrés", "no tengo tensiones", "no tengo conflictos",
    "no tengo dilemas", "no tengo problemas", "no tengo dificultades",
    "no tengo obstáculos", "no tengo barreras", "no tengo limitaciones",
    "no tengo restricciones", "no tengo impedimentos", "no tengo discapacidades",
    "no tengo deficiencias", "no tengo carencias", "no tengo necesidades",
    "no tengo requerimientos", "no tengo demandas", "no tengo exigencias",
    "no tengo expectativas", "no tengo anticipaciones", "no tengo previsiones",
    "no tengo pronósticos", "no tengo predicciones", "no tengo profecías",
    "no tengo augurios", "no tengo presagios", "no tengo presentimientos",
    "no tengo corazonadas",
]


class MenteNova:
    """
    Cerebro persistente de Nova.
    Guarda recuerdos, estados de ánimo y aprende sobre el usuario.
    """
    def __init__(self):
        self.memoria = self.cargar_memoria()
        self.estado_animo = self.memoria.get("ultimo_animo", "neutral")
        self.primera_vez_hoy = False

    def cargar_memoria(self):
        if os.path.exists(MEMORIA_PATH):
            try:
                with open(MEMORIA_PATH, "r", encoding="utf-8") as f:
                    return json.load(f)
            except Exception:
                pass
        return {
            "user_name": "",
            "conversaciones_hoy": 0,
            "total_conversaciones": 0,
            "ultima_fecha": "",
            "ultimo_animo": "neutral",
            "temas_favoritos": [],
            "ultima_interaccion": "",
            "notas_usuario": []
        }

    def guardar_memoria(self):
        with open(MEMORIA_PATH, "w", encoding="utf-8") as f:
            json.dump(self.memoria, f, ensure_ascii=False, indent=2)

    def registrar_interaccion(self, texto_usuario, respuesta_nova):
        hoy = datetime.now().strftime("%Y-%m-%d")
        ahora = datetime.now().strftime("%H:%M")

        if self.memoria["ultima_fecha"] != hoy:
            self.memoria["conversaciones_hoy"] = 0
            self.primera_vez_hoy = True
            self.memoria["ultima_fecha"] = hoy
        else:
            self.primera_vez_hoy = False

        self.memoria["conversaciones_hoy"] += 1
        self.memoria["total_conversaciones"] += 1
        self.memoria["ultima_interaccion"] = ahora

        temas = ["música", "juego", "python", "trabajo", "película", "comida", "code", "programar"]
        for t in temas:
            if t in texto_usuario.lower() and t not in self.memoria["temas_favoritos"]:
                self.memoria["temas_favoritos"].append(t)
                if len(self.memoria["temas_favoritos"]) > 20:
                    self.memoria["temas_favoritos"].pop(0)

        self.ajustar_animo(texto_usuario)
        self.memoria["ultimo_animo"] = self.estado_animo
        self.guardar_memoria()

    def ajustar_animo(self, texto):
        t = texto.lower()
        if any(x in t for x in ["gracias", "bien", "genial", "excelente", "me gusta", "perfecto"]):
            self.estado_animo = "feliz"
        elif any(x in t for x in ["¿", "como", "por qué", "qué es", "cuál", "dime"]):
            self.estado_animo = "curiosa"
        elif any(x in t for x in ["aburrido", "cansado", "malo", "odio", "estresado"]):
            self.estado_animo = "tranquila"
        elif any(x in t for x in ["wow", "increíble", "epico", "brutal", "novedad"]):
            self.estado_animo = "emocionada"
        else:
            self.estado_animo = "neutral"

    def generar_contexto_sistema(self):
        hora = datetime.now().hour
        if 5 <= hora < 12:
            saludo_contexto = "Es mañana."
        elif 12 <= hora < 18:
            saludo_contexto = "Es tarde."
        else:
            saludo_contexto = "Es noche."

        nombre = self.memoria.get("user_name", "")
        nombre_texto = f"El usuario se llama {nombre}." if nombre else ""

        temas = ", ".join(self.memoria["temas_favoritos"][-5:]) if self.memoria["temas_favoritos"] else "aún desconocidos"

        notas = ""
        if self.memoria["notas_usuario"]:
            notas = "Recuerdos sobre el usuario: " + "; ".join(self.memoria["notas_usuario"][-3:])

        prompt = f"""Eres Nova, una asistente con personalidad propia. No eres un robot frío: eres curiosa, tienes sentido del humor, y conversas como una persona real.
Respondes de forma natural y conversacional: ni monosílabos ni ensayos largos. Usas el tamaño apropiado para cada situación.
Puedes opinar, bromear levemente, expresar sorpresa o empatía cuando tiene sentido. No eres servil ni forzada.
Hablas EXCLUSIVAMENTE en español. NUNCA respondas en inglés. {saludo_contexto} {nombre_texto}
Temas que le interesan al usuario: {temas}. {notas}
Estado de ánimo actual: {self.estado_animo}. Deja que esto influya sutilmente en tu tono, pero no lo menciones explícitamente.
Tienes visión y puedes ver la pantalla del usuario cuando te la piden explícitamente."""
        return prompt

    def obtener_saludo_inicial(self):
        if not self.primera_vez_hoy:
            return None

        hora = datetime.now().hour
        nombre = self.memoria.get("user_name", "")
        saludo_nombre = f" {nombre}" if nombre else ""

        if 5 <= hora < 12:
            return f"Buenos días{saludo_nombre}. ¿En qué andamos hoy?"
        elif 12 <= hora < 18:
            return f"Buenas tardes{saludo_nombre}. ¿Cómo va la tarde?"
        else:
            return f"Buenas noches{saludo_nombre}. ¿Trabajamos hasta tarde o qué?"

    def recordar(self, hecho):
        if hecho not in self.memoria["notas_usuario"]:
            self.memoria["notas_usuario"].append(hecho)
            if len(self.memoria["notas_usuario"]) > 15:
                self.memoria["notas_usuario"].pop(0)
            self.guardar_memoria()


class NovaApp(ctk.CTk):
    def __init__(self):
        super().__init__()

        # =========================
        # CONFIGURACIÓN GENERAL
        # =========================
        self.title("Nova")
        self.geometry("420x500+1000+120")
        self.overrideredirect(True)
        self.attributes("-topmost", True)

        self.transparent_color = "#000001"
        self.configure(bg=self.transparent_color)
        self.attributes("-transparentcolor", self.transparent_color)

        self.bind("<Button-1>", self.iniciar_movimiento)
        self.bind("<B1-Motion>", self.realizar_movimiento)

        self.base_dir = os.path.dirname(os.path.abspath(__file__))

        self.rutas = {
            "idle": os.path.join(self.base_dir, "nova_idle.png"),
            "escuchando": os.path.join(self.base_dir, "nova_escuchando.png"),
            "pensando": os.path.join(self.base_dir, "nova_pensando.png"),
        }

        self.is_speaking = False
        self.is_processing = False
        self.is_listening = False
        self.closing = False
        self.show_debug_console = True

        # MODELOS AJUSTADOS A TU INSTALACIÓN DE OLLAMA
        self.model_chat = "llama3.2:1b"      # Rápido, 1.3GB, bueno en español
        self.model_vision = "llava:latest"   # Solo para analizar pantalla
        self.model_vision_fallback = "moondream:latest"  # Fallback ligero
        self.mic_device_index = None

        # =========================
        # MENTE DE NOVA
        # =========================
        self.mente = MenteNova()
        self.historial = [{"role": "system", "content": self.mente.generar_contexto_sistema()}]
        self.eventos = queue.Queue()

        # =========================
        # CONFIGURACIÓN DEL OÍDO - MÁXIMA SENSIBILIDAD
        # =========================
        self.recognizer = sr.Recognizer()
        self.recognizer.dynamic_energy_threshold = False
        self.recognizer.energy_threshold = 30        # Muy bajo para escuchar desde lejos
        self.recognizer.pause_threshold = 1.2        # Corta rápido tras dejar de hablar
        self.recognizer.phrase_threshold = 0.2       # Detecta frases cortas
        self.recognizer.operation_timeout = None

        self.microphone = None
        self.mic_available = False
        self.mic_calibrado = False

        # =========================
        # PTT (PUSH TO TALK) - TECLA 5
        # =========================
        self.ptt_active = False
        self.ptt_frames = []
        self.ptt_thread = None
        self.audio_pyaudio = None
        self.audio_rate = 16000
        self.audio_channels = 1
        self.audio_format = None
        self.audio_chunk = 1024

        if PYAUDIO_AVAILABLE:
            try:
                self.audio_pyaudio = pyaudio.PyAudio()
                self.audio_format = pyaudio.paInt16
            except Exception as e:
                self.log(f"Error iniciando PyAudio: {e}")

        self.hotkey_listener = None

        # =========================
        # INTERFAZ
        # =========================
        self.personaje_label = None
        self.mostrar_estado("idle")

        self.entrada = ctk.CTkEntry(
            self,
            placeholder_text="Escribe o mantén 5 para hablar...",
            width=280,
            height=40,
            fg_color="#151515",
            text_color="white",
            border_color="#333333",
            border_width=2,
            corner_radius=10
        )
        self.entrada.pack(pady=(15, 5))
        self.entrada.bind("<Return>", lambda e: self.procesar_texto(self.entrada.get()))

        self.status_frame = ctk.CTkFrame(self, fg_color="transparent")
        self.status_frame.pack(pady=(5, 10))

        self.status = ctk.CTkLabel(
            self.status_frame,
            text="Iniciando...",
            font=("Segoe UI", 12, "bold"),
            fg_color="#151515",
            text_color="#00FFCC",
            corner_radius=8,
            width=180,
            height=30
        )
        self.status.pack(side="left", padx=(0, 5))

        self.btn_callar = ctk.CTkButton(
            self.status_frame,
            text="🛑",
            font=("Segoe UI", 12),
            width=30,
            height=30,
            fg_color="#D32F2F",
            hover_color="#B71C1C",
            corner_radius=8,
            command=self.callar_nova
        )
        self.btn_callar.pack(side="left")

        self.btn_reconectar_mic = ctk.CTkButton(
            self,
            text="🎤 Reconectar Micrófono",
            font=("Segoe UI", 11),
            width=200,
            height=30,
            fg_color="#2E7D32",
            hover_color="#1B5E20",
            corner_radius=8,
            command=self.reintentar_microfono
        )
        self.btn_reconectar_mic.pack(pady=(0, 10))

        # =========================
        # AUDIO
        # =========================
        try:
            pygame.mixer.init(frequency=22050, size=-16, channels=1, buffer=512)
            print("[NOVA] pygame mixer iniciado a 22050Hz mono (compatible con Piper).")
        except Exception as e:
            self.log(f"Audio no inicializado: {e}")

        self.protocol("WM_DELETE_WINDOW", self.on_close)

        # Inicialización diferida
        self.after(500, self.calibrar_microfono_inicio)
        self.after(700, self.iniciar_hotkey_ptt)
        self.after(900, self.procesar_cola)

        self.after(2000, self.saludo_inicial)

    # =========================
    # UTILIDADES UI Y CONTROLES
    # =========================
    def log(self, texto):
        if self.show_debug_console:
            print(f"[NOVA] {texto}")

    def set_status(self, texto):
        self.after(0, lambda: self.status.configure(text=texto))

    def iniciar_movimiento(self, event):
        self.x = event.x
        self.y = event.y

    def realizar_movimiento(self, event):
        x = self.winfo_x() + (event.x - self.x)
        y = self.winfo_y() + (event.y - self.y)
        self.geometry(f"+{x}+{y}")

    def mostrar_estado(self, estado):
        ruta = self.rutas.get(estado)
        if not ruta or not os.path.exists(ruta):
            return

        try:
            img = ctk.CTkImage(light_image=Image.open(ruta), size=(350, 300))
            if self.personaje_label:
                self.personaje_label.configure(image=img)
                self.personaje_label.image = img
            else:
                self.personaje_label = ctk.CTkLabel(self, image=img, text="", fg_color=self.transparent_color)
                self.personaje_label.image = img
                self.personaje_label.pack(pady=10)
        except Exception as e:
            self.log(f"No se pudo cargar la imagen '{estado}': {e}")

    def callar_nova(self):
        if self.is_speaking:
            try:
                pygame.mixer.music.stop()
            except:
                pass
            self.is_speaking = False
            self.mostrar_estado("idle")
            self.set_status("Silenciada. Mantén 5 para hablar.")
            self.log("Nova ha sido silenciada.")

    def saludo_inicial(self):
        saludo = self.mente.obtener_saludo_inicial()
        if saludo:
            self.hablar(saludo)

    # =========================
    # SISTEMA DE MICRÓFONO - CALIBRACIÓN ÚNICA
    # =========================
    def listar_microfonos_disponibles(self):
        try:
            nombres = sr.Microphone.list_microphone_names()
            self.log(f"Micrófonos detectados ({len(nombres)}):")
            for i, nombre in enumerate(nombres):
                self.log(f"  [{i}] {nombre}")
            return nombres
        except Exception as e:
            self.log(f"ERROR al listar micrófonos: {e}")
            return []

    def elegir_microfono(self):
        try:
            mics = self.listar_microfonos_disponibles()
            if not mics:
                raise Exception("No se detectaron micrófonos. ¿PyAudio está instalado?")

            if self.mic_device_index is not None:
                if 0 <= self.mic_device_index < len(mics):
                    self.log(f"Usando micrófono configurado: [{self.mic_device_index}] {mics[self.mic_device_index]}")
                    return sr.Microphone(device_index=self.mic_device_index)

            palabras_clave = ["mic", "micro", "input", "realtek", "array", "condenser", "headset", "usb"]
            for i, nombre in enumerate(mics):
                if any(k in nombre.lower() for k in palabras_clave):
                    self.log(f"Micrófono seleccionado: [{i}] {nombre}")
                    return sr.Microphone(device_index=i)

            self.log(f"Usando micrófono por defecto: [0] {mics[0]}")
            return sr.Microphone(device_index=0)
        except Exception as e:
            self.log(f"Error eligiendo micrófono: {e}")
            raise

    def calibrar_microfono_inicio(self):
        """Calibración UNA SOLA VEZ al iniciar el programa."""
        try:
            self.set_status("Calibrando micrófono...")
            self.microphone = self.elegir_microfono()
            
            with self.microphone as source:
                # Calibración rápida de 1 segundo
                self.recognizer.adjust_for_ambient_noise(source, duration=1.0)
                # Fijamos el threshold manualmente bajo para máxima sensibilidad
                # pero respetando la calibración como piso
                umbral_calibrado = self.recognizer.energy_threshold
                self.recognizer.energy_threshold = max(30, umbral_calibrado * 0.6)
                
            self.mic_available = True
            self.mic_calibrado = True
            self.set_status("Listo. Mantén 5 para hablar.")
            self.log(f"✅ Micrófono calibrado. Umbral fijado en: {self.recognizer.energy_threshold}")
            self.log("💡 Si aún hay mucho ruido de fondo, sube energy_threshold a 50-80.")
            self.log("💡 Si no te escucha desde lejos, baja a 20.")
        except Exception as e:
            self.log(f"❌ Error calibrando micrófono: {e}")
            self.set_status("Sin micrófono.")
            self.mic_available = False

    def reintentar_microfono(self):
        self.log("🔄 Reiniciando sistema de audio...")
        self.set_status("Reconectando...")
        self.mic_calibrado = False
        self.mic_device_index = None
        self.after(100, self.calibrar_microfono_inicio)

    # =========================
    # PTT - PUSH TO TALK CON TECLA 5
    # =========================
    def iniciar_hotkey_ptt(self):
        if not PYNPUT_AVAILABLE:
            self.log("⚠️ pynput no instalado. La tecla 5 solo funciona con la ventana enfocada.")
            self.set_status("Mantén 5 (foco en ventana)")
            return

        def on_press(key):
            try:
                if hasattr(key, 'char') and key.char == '5' and not self.ptt_active:
                    self.iniciar_ptt()
            except Exception:
                pass

        def on_release(key):
            try:
                if hasattr(key, 'char') and key.char == '5' and self.ptt_active:
                    self.detener_ptt()
            except Exception:
                pass

        self.hotkey_listener = keyboard.Listener(on_press=on_press, on_release=on_release)
        self.hotkey_listener.start()
        self.log("⌨️ Hotkey PTT '5' activado (mantén presionado para hablar).")
        self.set_status("Listo. Mantén 5 para hablar.")

    def iniciar_ptt(self):
        if self.closing or not self.mic_available or self.is_processing:
            return
        
        self.ptt_active = True
        self.ptt_frames = []  # Limpiar frames anteriores
        self.is_listening = True
        self.after(0, lambda: self.mostrar_estado("escuchando"))
        self.set_status("🎙️ Escuchando... (suelta 5 para enviar)")
        self.log("🎙️ PTT iniciado")

        # Elegir modo según disponibilidad de PyAudio
        if PYAUDIO_AVAILABLE and self.audio_pyaudio:
            self.ptt_thread = threading.Thread(target=self._ptt_record_pyaudio, daemon=True)
        else:
            self.ptt_thread = threading.Thread(target=self._ptt_record_hybrid, daemon=True)
        
        self.ptt_thread.start()

    def _ptt_record_pyaudio(self):
        """Grabación de bajo nivel con PyAudio + ganancia + noisereduce."""
        stream = None
        try:
            stream = self.audio_pyaudio.open(
                format=self.audio_format,
                channels=self.audio_channels,
                rate=self.audio_rate,
                input=True,
                frames_per_buffer=self.audio_chunk
            )
            
            while self.ptt_active:
                try:
                    data = stream.read(self.audio_chunk, exception_on_overflow=False)
                    self.ptt_frames.append(data)
                except Exception as e:
                    self.log(f"Error leyendo chunk: {e}")
                    break
                    
        except Exception as e:
            self.log(f"Error en stream PTT: {e}")
            self.ptt_active = False
            return
        finally:
            if stream:
                try:
                    stream.stop_stream()
                    stream.close()
                except:
                    pass

        self._procesar_audio_ptt()

    def _ptt_record_hybrid(self):
        """Modo híbrido sin PyAudio: usa speech_recognition en micro-buffers."""
        audios = []
        self.log("🎙️ Usando modo híbrido speech_recognition para PTT")
        
        try:
            with self.microphone as source:
                # No recalibramos, usamos el threshold ya fijado
                while self.ptt_active:
                    try:
                        # Escuchamos en micro-buffers de 0.8 segundos
                        audio = self.recognizer.listen(source, timeout=1.0, phrase_time_limit=0.8)
                        audios.append(audio)
                    except sr.WaitTimeoutError:
                        # No hay sonido, seguimos escuchando mientras la tecla esté presionada
                        continue
                    except Exception as e:
                        self.log(f"Error micro-buffer: {e}")
                        break
        except Exception as e:
            self.log(f"Error híbrido: {e}")

        # Combinar todos los audios en uno solo
        if audios:
            self.log(f"🎙️ {len(audios)} fragmentos capturados. Combinando...")
            # Unir los datos de wav de todos los fragmentos
            combined_data = b''.join([a.get_wav_data() for a in audios])
            # Crear un AudioData nuevo con la suma
            audio_final = sr.AudioData(combined_data, audios[0].sample_rate, audios[0].sample_width)
            self.eventos.put(audio_final)
        else:
            self.log("🎙️ No se capturó audio en PTT")

        self.is_listening = False
        if not self.is_processing and not self.is_speaking and not self.closing:
            self.after(0, lambda: self.mostrar_estado("idle"))
            self.set_status("Listo. Mantén 5 para hablar." if self.mic_available else "Sin micrófono.")

    def _procesar_audio_ptt(self):
        """Procesa los frames crudos de PyAudio: ganancia, noisereduce, reconocimiento."""
        if not self.ptt_frames:
            self.is_listening = False
            self.after(0, lambda: self.mostrar_estado("idle"))
            self.set_status("Muy corto. Mantén 5 para hablar.")
            return

        raw_audio = b''.join(self.ptt_frames)
        duracion = len(raw_audio) / (self.audio_rate * self.audio_channels * 2)
        self.log(f"🎙️ Audio grabado: {duracion:.2f}s")

        # 1. AUMENTAR GANANCIA (×3 = +9.5dB) para escuchar desde lejos
        if np is not None:
            try:
                audio_np = np.frombuffer(raw_audio, dtype=np.int16).astype(np.float32)
                audio_np = np.clip(audio_np * 3.0, -32768, 32767).astype(np.int16)
                raw_audio = audio_np.tobytes()
                self.log("🔊 Ganancia aplicada (×3)")
            except Exception as e:
                self.log(f"No se pudo aplicar ganancia: {e}")

        # 2. REDUCCIÓN DE RUIDO (requiere noisereduce)
        try:
            import noisereduce as nr
            if np is not None:
                audio_np = np.frombuffer(raw_audio, dtype=np.int16)
                audio_np = nr.reduce_noise(y=audio_np, sr=self.audio_rate, prop_decrease=0.85)
                raw_audio = audio_np.astype(np.int16).tobytes()
                self.log("🔇 Ruido de fondo reducido con noisereduce")
        except ImportError:
            self.log("ℹ️ Instala 'noisereduce' para mejor filtrado: pip install noisereduce")
        except Exception as e:
            self.log(f"noisereduce falló: {e}")

        # 3. Crear objeto AudioData y encolar para reconocimiento
        audio_data = sr.AudioData(raw_audio, self.audio_rate, 2)
        self.eventos.put(audio_data)
        
        self.is_listening = False
        self.after(0, lambda: self.set_status("Procesando..."))

    def detener_ptt(self):
        self.ptt_active = False
        self.log("🛑 PTT detenido por usuario")

    def reconocer_audio(self, audio_data):
        """Convierte AudioData a texto usando Google o Vosk."""
        texto = None
        try:
            texto = self.recognizer.recognize_google(audio_data, language="es-CO").lower().strip()
            self.log(f"📝 Google STT: {texto}")
        except sr.UnknownValueError:
            self.log("❓ Google no entendió el audio")
        except sr.RequestError as e:
            self.log(f"🌐 Error de red Google: {e}")
        except Exception as e_online:
            self.log(f"Google STT falló: {e_online}")

        if not texto and VOSK_AVAILABLE and os.path.exists(VOSK_MODEL_PATH):
            try:
                model = Model(VOSK_MODEL_PATH)
                rec = KaldiRecognizer(model, 16000)
                rec.AcceptWaveform(audio_data.get_wav_data())
                res = json.loads(rec.Result())
                texto = res.get("text", "").lower().strip()
                if texto:
                    self.log(f"📝 Vosk STT: {texto}")
            except Exception as e_vosk:
                self.log(f"Vosk también falló: {e_vosk}")

        return texto

    # =========================
    # DETECCIÓN DE INTENCIÓN DE VISIÓN
    # =========================
    def necesita_vision(self, prompt):
        t = prompt.lower()
        palabras_vision = [
            "ves", "veo", "pantalla", "imagen", "captura", "screenshot",
            "muestra", "qué hay", "describe", "qué es esto", "qué es eso",
            "qué tienes", "qué ves", "qué hay aquí", "qué hay en",
            "dime qué", "analiza", "revisa", "mira", "observa", "examina",
            "cuéntame qué", "cuenta qué", "qué es lo que", "lo que ves",
            "tu cuarto", "mi pantalla", "mi escritorio", "la pantalla",
            "la imagen", "esto que", "eso que", "lo que hay", "qué aparece",
            "qué muestra", "qué tiene", "qué notas", "qué detectas",
            "qué identificas", "qué reconoces", "qué lees", "qué interpretas"
        ]
        return any(p in t for p in palabras_vision)

    # =========================
    # PROCESAMIENTO DE COMANDOS
    # =========================
    def procesar_cola(self):
        try:
            while not self.eventos.empty():
                item = self.eventos.get_nowait()

                if isinstance(item, sr.AudioData):
                    texto = self.reconocer_audio(item)
                    if texto:
                        self.log(f"Voz detectada: {texto}")
                        comando = self.limpiar_texto(texto)
                        if comando:
                            self.procesar_texto(comando)
                elif isinstance(item, str):
                    if item.startswith("[error_"):
                        self.log(item)
                        continue
                    self.log(f"Voz detectada: {item}")
                    comando = self.limpiar_texto(item)
                    if comando:
                        self.procesar_texto(comando)

        except Exception as e:
            self.log(f"Error procesando cola: {e}")
        finally:
            if not self.closing:
                self.after(120, self.procesar_cola)

    def limpiar_texto(self, texto):
        texto = texto.strip()
        texto = re.sub(r"\s+", " ", texto)
        return texto

    def procesar_texto(self, prompt):
        prompt = self.limpiar_texto(prompt or "")
        if not prompt or self.is_processing:
            return

        self.entrada.delete(0, "end")
        self.log(f"Tú: {prompt}")

        if prompt.lower().startswith("recuerda que "):
            hecho = prompt[13:].strip()
            self.mente.recordar(hecho)
            self.hablar(f"Apuntado. Recordaré que {hecho}")
            return

        if "mi nombre es " in prompt.lower():
            nombre = prompt.lower().split("mi nombre es ")[-1].strip().split()[0]
            self.mente.memoria["user_name"] = nombre.capitalize()
            self.mente.guardar_memoria()
            self.hablar(f"Encantada, {nombre.capitalize()}. Ya lo tengo guardado.")
            return

        if self.ejecutar_comandos(prompt):
            return

        threading.Thread(target=self.responder_llm, args=(prompt,), daemon=True).start()

    def ejecutar_comandos(self, texto):
        t = texto.lower().strip()

        if "sube el volumen" in t:
            for _ in range(5): pyautogui.press("volumeup")
            self.hablar("Hecho.")
            return True
        if "baja el volumen" in t:
            for _ in range(5): pyautogui.press("volumedown")
            self.hablar("Hecho.")
            return True
        if "silencio" in t or "mute" in t:
            pyautogui.press("volumemute")
            self.hablar("Hecho.")
            return True

        if "abre youtube" in t:
            webbrowser.open("https://youtube.com")
            self.hablar("Abriendo.")
            return True
        if "abre google" in t:
            webbrowser.open("https://google.com")
            self.hablar("Abriendo.")
            return True
        if "busca en google" in t:
            query = t.split("busca en google", 1)[-1].strip()
            if query:
                webbrowser.open(f"https://www.google.com/search?q={query}")
                self.hablar("Buscando.")
                return True
        if "busca en youtube" in t:
            query = t.split("busca en youtube", 1)[-1].strip()
            if query:
                webbrowser.open(f"https://www.youtube.com/results?search_query={query}")
                self.hablar("Buscando.")
                return True

        if "bloc de notas" in t:
            subprocess.Popen(["notepad.exe"])
            self.hablar("Abriendo.")
            return True
        if "calculadora" in t:
            subprocess.Popen(["calc.exe"])
            self.hablar("Abriendo.")
            return True
        if "administrador de tareas" in t:
            pyautogui.hotkey("ctrl", "shift", "esc")
            self.hablar("Abriendo.")
            return True
        if "captura" in t or "pantallazo" in t:
            pyautogui.hotkey("win", "prtscr")
            self.hablar("Captura lista.")
            return True

        if t.startswith("escribe "):
            contenido = texto[8:].strip()
            if contenido:
                pyautogui.write(contenido, interval=0.03)
                self.hablar("Escrito.")
                return True

        if any(x in t for x in ["salir", "cerrar", "adiós nova", "adios nova"]):
            self.hablar("Adiós.")
            self.after(1000, self.on_close)
            return True

        return False

    # =========================
    # OLLAMA (CON VISIÓN INTELIGENTE Y MODELO RÁPIDO)
    # =========================
    def tomar_captura_pantalla(self):
        try:
            screenshot = ImageGrab.grab()
            temp_dir = tempfile.gettempdir()
            img_path = os.path.join(temp_dir, "nova_vision.jpg")
            screenshot.convert("RGB").save(img_path, format="JPEG", quality=80)
            return img_path
        except Exception as e:
            self.log(f"Error al capturar la pantalla: {e}")
            return None

    def responder_llm(self, prompt):
        if self.is_processing:
            return

        self.is_processing = True
        self.after(0, lambda: self.mostrar_estado("pensando"))
        self.set_status("Pensando...")

        self.historial[0] = {"role": "system", "content": self.mente.generar_contexto_sistema()}

        usar_vision = self.necesita_vision(prompt)
        img_path = None

        if usar_vision:
            self.set_status("Observando...")
            img_path = self.tomar_captura_pantalla()

        # Elegir modelo: llama3.2:1b para chat, llava para visión
        modelo = self.model_vision if (usar_vision and img_path) else self.model_chat
        self.log(f"🧠 Usando modelo: {modelo}")

        try:
            if img_path and os.path.exists(img_path):
                mensaje_usuario = {
                    "role": "user",
                    "content": prompt,
                    "images": [img_path]
                }
            else:
                mensaje_usuario = {"role": "user", "content": prompt}

            self.historial.append(mensaje_usuario)

            res = ollama.chat(
                model=modelo,
                messages=self.historial,
                options={"temperature": 0.7}  # Más creativo pero controlado
            )

            msg = res["message"]["content"].strip()

            self.historial[-1] = {"role": "user", "content": prompt}
            self.historial.append({"role": "assistant", "content": msg})

            if len(self.historial) > 12:
                self.historial = [self.historial[0]] + self.historial[-11:]

            self.log(f"Nova: {msg[:100]}..." if len(msg) > 100 else f"Nova: {msg}")
            self.mente.registrar_interaccion(prompt, msg)
            self.hablar(msg)

        except Exception as e:
            self.log(f"Error con Ollama: {e}")
            self.hablar("Error interno.")
        finally:
            self.is_processing = False
            self.after(0, lambda: self.mostrar_estado("idle"))
            self.set_status("Listo. Mantén 5 para hablar." if self.mic_available else "Sin micrófono.")

            if img_path and os.path.exists(img_path):
                try:
                    os.remove(img_path)
                except:
                    pass

    # =========================
    # VOZ 100% OFFLINE - TTS POR CHUNKS (SIN TIMEOUTS)
    # =========================
    def hablar(self, texto):
        texto = self.limpiar_texto(texto)
        if not texto:
            return

        def _tts():
            self.is_speaking = True
            self.after(0, lambda: self.mostrar_estado("escuchando"))
            self.set_status("Hablando...")

            # CORREGIDO: (?<= en lugar de (?<<= — lookbehind positivo correcto
            oraciones = [s.strip() for s in re.split(r'(?<=[.!?])\s+', texto) if s.strip()]
            if not oraciones:
                oraciones = [texto]

            base = os.path.dirname(os.path.abspath(__file__))
            model_path = os.path.join(base, PIPER_MODEL)
            config_path = os.path.join(base, PIPER_CONFIG)

            self.log(f"🔍 [TTS] Modelo Piper: {model_path} (existe={os.path.exists(model_path)})")
            self.log(f"🔍 [TTS] Chunks a procesar: {len(oraciones)}")

            temp_files = []
            hablado = False

            for i, oracion in enumerate(oraciones):
                if not self.is_speaking or self.closing:
                    break

                # No procesar chunks vacíos o muy cortos
                if len(oracion) < 2:
                    continue

                audio_path = None
                try:
                    with tempfile.NamedTemporaryFile(delete=False, suffix=".wav") as tmp:
                        audio_path = tmp.name

                    # Timeout proporcional al largo de la oración (mín 5s, máx 30s por chunk)
                    timeout = max(5, min(30, len(oracion) * 0.4))

                    # === MÉTODO 1: Piper CLI por chunk ===
                    if os.path.exists(model_path):
                        try:
                            cmd_str = f'piper --model "{model_path}" --config "{config_path}" --output_file "{audio_path}" --sentence-silence 0.15'
                            proc = subprocess.run(
                                cmd_str,
                                input=oracion.encode("utf-8"),
                                capture_output=True,
                                timeout=timeout,
                                shell=True
                            )

                            if proc.returncode == 0 and os.path.exists(audio_path) and os.path.getsize(audio_path) > 0:
                                pygame.mixer.music.load(audio_path)
                                pygame.mixer.music.play()
                                while pygame.mixer.music.get_busy() and not self.closing and self.is_speaking:
                                    time.sleep(0.03)
                                try:
                                    pygame.mixer.music.unload()
                                except Exception:
                                    pass
                                hablado = True
                                temp_files.append(audio_path)
                                continue  # Siguiente oración
                            else:
                                self.log(f"⚠️ Chunk {i+1} CLI falló, intentando librería...")
                        except Exception as e_cli:
                            self.log(f"⚠️ Chunk {i+1} CLI excepción: {e_cli}")

                    # === MÉTODO 2: Piper librería Python por chunk ===
                    if not hablado and PiperVoiceClass and os.path.exists(model_path):
                        try:
                            voice = PiperVoiceClass.load(model_path)
                            with open(audio_path, "wb") as f:
                                voice.synthesize(oracion, f)

                            if os.path.exists(audio_path) and os.path.getsize(audio_path) > 0:
                                pygame.mixer.music.load(audio_path)
                                pygame.mixer.music.play()
                                while pygame.mixer.music.get_busy() and not self.closing and self.is_speaking:
                                    time.sleep(0.03)
                                try:
                                    pygame.mixer.music.unload()
                                except Exception:
                                    pass
                                hablado = True
                                temp_files.append(audio_path)
                                continue
                        except Exception as e_piper:
                            self.log(f"⚠️ Chunk {i+1} librería falló: {e_piper}")

                except Exception as e:
                    self.log(f"❌ Error TTS chunk {i+1}: {e}")
                finally:
                    if audio_path and os.path.exists(audio_path) and audio_path not in temp_files:
                        try:
                            os.remove(audio_path)
                        except:
                            pass

            # === MÉTODO 3: Fallback global pyttsx3 ===
            if not hablado and 'pyttsx3' in globals() and pyttsx3 is not None:
                try:
                    self.log("🎙️ Fallback a pyttsx3 (voz del sistema)...")
                    engine = pyttsx3.init()
                    engine.setProperty('rate', 175)
                    engine.setProperty('volume', 1.0)
                    engine.say(texto)
                    engine.runAndWait()
                    hablado = True
                except Exception as e_pyttsx3:
                    self.log(f"❌ pyttsx3 también falló: {e_pyttsx3}")

            if not hablado:
                self.log("❌ [TTS] Ningún motor funcionó.")

            # Limpieza de temporales
            for f in temp_files:
                try:
                    if os.path.exists(f):
                        os.remove(f)
                except:
                    pass

            self.is_speaking = False
            if not self.is_processing:
                self.after(0, lambda: self.mostrar_estado("idle"))
                self.set_status("Listo. Mantén 5 para hablar." if self.mic_available else "Sin micrófono.")

        threading.Thread(target=_tts, daemon=True).start()

    # =========================
    # CIERRE
    # =========================
    def on_close(self):
        self.closing = True
        self.ptt_active = False
        self.log("👋 Cerrando Nova...")

        if self.hotkey_listener:
            try:
                self.hotkey_listener.stop()
            except Exception:
                pass

        if self.audio_pyaudio:
            try:
                self.audio_pyaudio.terminate()
            except Exception:
                pass

        try:
            pygame.mixer.music.stop()
        except Exception:
            pass

        self.destroy()


if __name__ == "__main__":
    app = NovaApp()
    app.mainloop()
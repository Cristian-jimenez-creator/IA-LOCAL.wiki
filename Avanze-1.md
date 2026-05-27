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
# HOTKEY GLOBAL (TECLA 5)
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
PIPER_MODEL = "es_AR-daniela-high.onnx"  # Voz femenina argentina Daniela (Piper)
PIPER_CONFIG = "es_AR-daniela-high.onnx.json"
PIPER_AVAILABLE = False
VOSK_AVAILABLE = False

# Intentar cargar Piper (TTS offline principal)
try:
    from piper import PiperVoice
    PIPER_AVAILABLE = True
    print("[NOVA] Piper importado correctamente.")
except ImportError:
    PIPER_AVAILABLE = False
    print("[NOVA] Piper no instalado. Instálalo: pip install piper-tts")

# Fallback TTS offline
try:
    import pyttsx3
except ImportError:
    pyttsx3 = None
    print("[NOVA] pyttsx3 no instalado. No habrá fallback de voz.")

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
Hablas en español. {saludo_contexto} {nombre_texto}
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

        self.model_name = "llava"
        self.mic_device_index = None

        # =========================
        # MENTE DE NOVA
        # =========================
        self.mente = MenteNova()
        self.historial = [{"role": "system", "content": self.mente.generar_contexto_sistema()}]
        self.eventos = queue.Queue()

        # =========================
        # CONFIGURACIÓN DEL OÍDO - MAXIMA SENSIBILIDAD
        # =========================
        self.recognizer = sr.Recognizer()
        # dynamic_energy_threshold en False para mantener un threshold fijo y bajo
        self.recognizer.dynamic_energy_threshold = False
        # energy_threshold BAJO = más sensible (escucha desde lejos / voz baja)
        # 50 es muy sensible. Si capta mucho ruido, sube a 80. Si no te escucha, baja a 30.
        self.recognizer.energy_threshold = 50
        self.recognizer.pause_threshold = 1.5
        self.recognizer.phrase_threshold = 0.3
        # operation_timeout permite que no se cuelgue esperando
        self.recognizer.operation_timeout = None

        self.microphone = None
        self.mic_available = False

        self.audio_thread = None
        self.stop_audio_thread = threading.Event()
        self.listen_trigger = threading.Event()

        self.hotkey_listener = None

        # =========================
        # INTERFAZ
        # =========================
        self.personaje_label = None
        self.mostrar_estado("idle")

        self.entrada = ctk.CTkEntry(
            self,
            placeholder_text="Escribe o presiona 5 para hablar...",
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
            # Piper genera wav a 22050Hz mono 16-bit generalmente
            pygame.mixer.init(frequency=22050, size=-16, channels=1, buffer=1024)
            print("[NOVA] pygame mixer iniciado a 22050Hz mono (compatible con Piper).")
        except Exception as e:
            self.log(f"Audio no inicializado: {e}")

        self.protocol("WM_DELETE_WINDOW", self.on_close)

        self.bind("<KeyPress-5>", lambda e: self.activar_escucha())
        self.bind("<Key-5>", lambda e: self.activar_escucha())

        self.after(500, self.iniciar_sistema_audio)
        self.after(600, self.iniciar_hotkey)
        self.after(700, self.procesar_cola)

        # Saludo inicial si es primera vez del día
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
            self.set_status("Silenciada. Presiona 5.")
            self.log("Nova ha sido silenciada.")

    def saludo_inicial(self):
        saludo = self.mente.obtener_saludo_inicial()
        if saludo:
            self.hablar(saludo)

    # =========================
    # SISTEMA DE MICRÓFONO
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

    def iniciar_sistema_audio(self):
        try:
            self.set_status("Detectando micrófono...")
            self.microphone = self.elegir_microfono()
            self.mic_available = True

            self.stop_audio_thread.clear()
            self.listen_trigger.clear()

            self.audio_thread = threading.Thread(target=self.audio_loop, daemon=True)
            self.audio_thread.start()

            self.set_status("Listo. Presiona 5 para hablar.")
            self.log("✅ Sistema de audio iniciado.")
            self.log(f"🎙️ Sensibilidad del micrófono (energy_threshold): {self.recognizer.energy_threshold}")
            self.log("💡 Si capta mucho ruido de fondo, sube energy_threshold a 80 o 100.")
            self.log("💡 Si no te escucha desde lejos, bájalo a 30 en el código.")
        except Exception as e:
            self.log(f"❌ Error iniciando audio: {e}")
            self.set_status("Sin micrófono.")
            self.mic_available = False

    def audio_loop(self):
        while not self.stop_audio_thread.is_set():
            if not self.listen_trigger.wait(timeout=0.5):
                continue

            self.listen_trigger.clear()

            if self.closing or self.is_speaking or self.is_processing:
                continue

            self.is_listening = True
            self.after(0, lambda: self.mostrar_estado("escuchando"))
            self.after(0, lambda: self.set_status("Escuchando..."))
            self.log("🎙️ Escuchando comando...")

            try:
                with self.microphone as source:
                    # Aumentado a 2 segundos para calibrar mejor el ruido ambiente
                    self.recognizer.adjust_for_ambient_noise(source, duration=2.0)
                    self.log(f"🔧 Umbral ajustado tras calibración: {self.recognizer.energy_threshold}")
                    audio = self.recognizer.listen(source, timeout=10, phrase_time_limit=10)

                # STT: intentar Google primero, fallback a Vosk offline
                texto = None
                try:
                    texto = self.recognizer.recognize_google(audio, language="es-CO").lower().strip()
                    self.log(f"📝 Google STT: {texto}")
                except Exception as e_online:
                    self.log(f"Google STT falló: {e_online}")
                    if VOSK_AVAILABLE and os.path.exists(VOSK_MODEL_PATH):
                        try:
                            model = Model(VOSK_MODEL_PATH)
                            rec = KaldiRecognizer(model, 16000)
                            rec.AcceptWaveform(audio.get_wav_data())
                            res = json.loads(rec.Result())
                            texto = res.get("text", "").lower().strip()
                            self.log(f"📝 Vosk STT: {texto}")
                        except Exception as e_vosk:
                            self.log(f"Vosk también falló: {e_vosk}")
                    if not texto:
                        raise sr.UnknownValueError("No se pudo reconocer con ningún motor")

                if texto:
                    self.eventos.put(texto)

            except sr.WaitTimeoutError:
                self.log("⏱️ Timeout: no se detectó voz")
                self.after(0, lambda: self.set_status("No te escuché. Presiona 5."))
            except sr.UnknownValueError:
                self.log("❓ No se entendió el audio")
                self.after(0, lambda: self.set_status("No entendí. Presiona 5."))
            except sr.RequestError as e:
                self.log(f"🌐 Error de red: {e}")
                self.after(0, lambda: self.set_status("Error de red."))
            except Exception as e:
                self.log(f"❌ Error de audio: {e}")
                self.mic_available = False
                self.after(0, lambda: self.set_status("Error micrófono."))
            finally:
                self.is_listening = False
                if not self.is_processing and not self.is_speaking and not self.closing:
                    self.after(0, lambda: self.mostrar_estado("idle"))
                    estado = "Listo. Presiona 5 para hablar." if self.mic_available else "Sin micrófono."
                    self.after(0, lambda: self.set_status(estado))

    def iniciar_hotkey(self):
        if not PYNPUT_AVAILABLE:
            self.log("⚠️ pynput no instalado. La tecla 5 solo funciona con la ventana enfocada.")
            self.set_status("Presiona 5 (foco en ventana)")
            return

        def on_press(key):
            try:
                if hasattr(key, 'char') and key.char == '5':
                    self.activar_escucha()
            except Exception:
                pass

        self.hotkey_listener = keyboard.Listener(on_press=on_press)
        self.hotkey_listener.start()
        self.log("⌨️ Hotkey global '5' activado.")
        self.set_status("Listo. Presiona 5 para hablar.")

    def activar_escucha(self):
        if self.closing:
            return
        if not self.mic_available:
            self.set_status("Sin micrófono. Reconectando...")
            self.reintentar_microfono()
            return
        if self.is_listening or self.is_speaking or self.is_processing:
            self.log("⏳ Nova ocupada, ignoro trigger")
            return

        self.log("⌨️ Tecla 5 activada - escuchando...")
        self.listen_trigger.set()

    def reintentar_microfono(self):
        self.log("🔄 Reiniciando sistema de audio...")
        self.set_status("Reconectando...")

        self.stop_audio_thread.set()

        if self.audio_thread and self.audio_thread.is_alive():
            self.audio_thread.join(timeout=2)

        self.stop_audio_thread.clear()
        self.listen_trigger.clear()
        self.mic_device_index = None
        self.is_listening = False

        self.iniciar_sistema_audio()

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
                texto = self.eventos.get_nowait()

                if texto.startswith("[error_"):
                    self.log(texto)
                    continue

                self.log(f"Voz detectada: {texto}")

                comando = self.limpiar_texto(texto)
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

        # Comando especial: "Recuerda que..."
        if prompt.lower().startswith("recuerda que "):
            hecho = prompt[13:].strip()
            self.mente.recordar(hecho)
            self.hablar(f"Apuntado. Recordaré que {hecho}")
            return

        # Comando especial: "Mi nombre es..."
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
    # OLLAMA (CON VISIÓN INTELIGENTE)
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

        # Actualizar system prompt con contexto dinámico
        self.historial[0] = {"role": "system", "content": self.mente.generar_contexto_sistema()}

        usar_vision = self.necesita_vision(prompt)
        img_path = None

        if usar_vision:
            self.set_status("Observando...")
            img_path = self.tomar_captura_pantalla()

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
                model=self.model_name,
                messages=self.historial
            )

            msg = res["message"]["content"].strip()

            self.historial[-1] = {"role": "user", "content": prompt}
            self.historial.append({"role": "assistant", "content": msg})

            if len(self.historial) > 12:
                self.historial = [self.historial[0]] + self.historial[-11:]

            self.log(f"Nova: {msg}")

            # Registrar en memoria
            self.mente.registrar_interaccion(prompt, msg)

            self.hablar(msg)

        except Exception as e:
            self.log(f"Error con Ollama: {e}")
            self.hablar("Error interno.")
        finally:
            self.is_processing = False
            self.after(0, lambda: self.mostrar_estado("idle"))
            self.set_status("Listo. Presiona 5 para hablar." if self.mic_available else "Sin micrófono.")

            if img_path and os.path.exists(img_path):
                try:
                    os.remove(img_path)
                except:
                    pass

    # =========================
    # VOZ 100% OFFLINE - DANIELA (PIPER) PRINCIPAL
    # =========================
    def hablar(self, texto):
        texto = self.limpiar_texto(texto)

        def _tts():
            self.is_speaking = True
            self.after(0, lambda: self.mostrar_estado("escuchando"))
            self.set_status("Hablando...")

            audio_path = None
            hablado = False

            # Verificar archivos de modelo
            base = os.path.dirname(os.path.abspath(__file__))
            model_path = os.path.join(base, PIPER_MODEL)
            config_path = os.path.join(base, PIPER_CONFIG)

            self.log(f"🔍 Buscando modelo Piper: {model_path}")
            self.log(f"🔍 Buscando config Piper: {config_path}")

            if not os.path.exists(model_path):
                self.log(f"❌ No encontré el modelo: {model_path}")
            if not os.path.exists(config_path):
                self.log(f"❌ No encontré la config: {config_path}")

            # 1) PIPER (offline) - Voz Daniela argentina
            if PIPER_AVAILABLE and os.path.exists(model_path):
                try:
                    self.log("🎙️ Cargando voz Daniela (Piper)...")
                    voice = PiperVoice.load(model_path)
                    with tempfile.NamedTemporaryFile(delete=False, suffix=".wav") as tmp:
                        audio_path = tmp.name
                    with open(audio_path, "wb") as f:
                        voice.synthesize(texto, f)

                    # Verificar que el archivo se generó y tiene tamaño
                    if os.path.exists(audio_path) and os.path.getsize(audio_path) > 0:
                        self.log(f"✅ Audio generado: {audio_path} ({os.path.getsize(audio_path)} bytes)")

                        # Reproducir con pygame
                        pygame.mixer.music.load(audio_path)
                        pygame.mixer.music.play()
                        while pygame.mixer.music.get_busy() and not self.closing and self.is_speaking:
                            time.sleep(0.05)
                        try:
                            pygame.mixer.music.unload()
                        except Exception:
                            pass

                        hablado = True
                        self.log("✅ Piper TTS (Daniela) reprodujo correctamente.")
                    else:
                        self.log("❌ El archivo de audio de Piper está vacío.")

                except Exception as e_piper:
                    self.log(f"❌ Piper falló: {e_piper}")
                    import traceback
                    traceback.print_exc()

            # 2) Fallback a pyttsx3 (offline, voz del sistema)
            if not hablado and 'pyttsx3' in globals() and pyttsx3 is not None:
                try:
                    self.log("🔄 Fallback a pyttsx3 (offline)...")
                    engine = pyttsx3.init()
                    engine.setProperty('rate', 170)
                    engine.setProperty('volume', 1.0)
                    engine.say(texto)
                    engine.runAndWait()
                    hablado = True
                    self.log("✅ pyttsx3 (offline) usado.")
                except Exception as e_pyttsx3:
                    self.log(f"❌ pyttsx3 también falló: {e_pyttsx3}")

            if not hablado:
                self.log("❌ Ningún motor TTS funcionó. Verifica que los archivos es_AR-daniela-high.onnx y .json estén en la misma carpeta que el script.")

            self.is_speaking = False

            if not self.is_processing:
                self.after(0, lambda: self.mostrar_estado("idle"))
                self.set_status("Listo. Presiona 5 para hablar." if self.mic_available else "Sin micrófono.")

            if audio_path and os.path.exists(audio_path):
                try:
                    os.remove(audio_path)
                except Exception:
                    pass

        threading.Thread(target=_tts, daemon=True).start()

    # =========================
    # CIERRE
    # =========================
    def on_close(self):
        self.closing = True
        self.log("👋 Cerrando Nova...")

        if self.hotkey_listener:
            try:
                self.hotkey_listener.stop()
            except Exception:
                pass

        self.stop_audio_thread.set()
        if self.audio_thread:
            try:
                self.audio_thread.join(timeout=2)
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

# 📚 API Reference

Technische API-Dokumentation für das Vogel-Kamera-Linux System.

## 🎯 Übersicht

Diese Referenz dokumentiert:
- 🐍 **Python-Module** und ihre APIs
- ⚙️ **Konfiguration-API** (config.py)
- 🔌 **SSH-Verbindungs-API** (paramiko)
- 🎥 **Kamera-Steuerungs-API** (libcamera)
- 🤖 **KI-Integrations-API** (YOLO)
- 🌐 **REST-API** (optional)

## 🔧 Core Configuration API

### 📋 config.py Module

#### 🏗️ Config Class
```python
class Config:
    """
    Zentrale Konfigurationsklasse für das Vogel-Kamera-System.
    
    Lädt Einstellungen aus .env-Dateien und bietet Validierung.
    """
    
    def __init__(self, env_file: str = '.env'):
        """
        Initialisiert Konfiguration.
        
        Args:
            env_file: Pfad zur .env-Datei (default: '.env')
        """
        
    def get_remote_host_config(self) -> Dict[str, Union[str, int]]:
        """
        SSH-Verbindungsparameter für Remote-Host.
        
        Returns:
            Dict mit SSH-Konfiguration:
            {
                'hostname': str,     # IP oder Hostname
                'port': int,         # SSH-Port (default: 22)
                'username': str,     # SSH-Username
                'password': str,     # SSH-Password (optional)
                'key_filename': str  # SSH-Key-Pfad (optional)
            }
            
        Raises:
            ConfigurationError: Bei fehlenden erforderlichen Werten
        """
        
    def get_video_path(self, year: int, week_number: int, 
                      timestamp: str, recording_type: str) -> str:
        """
        Generiert automatischen Pfad für Aufnahmen.
        
        Args:
            year: Jahreszahl (z.B. 2025)
            week_number: Kalenderwoche (1-52)
            timestamp: Zeitstempel mit Wochentag
            recording_type: "Video", "Audio", oder "Zeitlupe"
            
        Returns:
            Vollständiger Pfad: "/base/2025/KW_01/Montag__2025-01-06__08-30-15_Video/"
            
        Example:
            >>> config = Config()
            >>> path = config.get_video_path(2025, 1, "Montag__2025-01-06__08-30-15", "Video")
            >>> print(path)
            "/media/external/vogel-aufnahmen/2025/KW_01/Montag__2025-01-06__08-30-15_Video/"
        """
        
    def validate_config(self) -> List[str]:
        """
        Validiert die gesamte Konfiguration.
        
        Returns:
            Liste von Fehlermeldungen (leer wenn alles OK)
            
        Example:
            >>> config = Config()
            >>> errors = config.validate_config()
            >>> if errors:
            ...     print("Konfigurationsfehler:", errors)
            ... else:
            ...     print("Konfiguration OK")
        """
        
    def get_ai_config(self) -> Dict[str, Union[str, int, float, bool]]:
        """
        KI-spezifische Konfiguration (optional).
        
        Returns:
            Dict mit KI-Einstellungen:
            {
                'enabled': bool,              # KI aktiviert
                'model': str,                 # YOLO-Modell-Pfad
                'confidence_threshold': float, # Konfidenz-Schwelle (0.0-1.0)
                'bird_class_id': int,         # COCO-Klassen-ID für Vögel (14)
                'detection_interval': int     # Erkennungs-Intervall in Sekunden
            }
        """
```

#### 🔍 Utility Functions
```python
def load_env_config(env_file: str = '.env') -> Dict[str, str]:
    """
    Lädt .env-Datei direkt.
    
    Args:
        env_file: Pfad zur .env-Datei
        
    Returns:
        Dictionary mit allen .env-Variablen
        
    Raises:
        FileNotFoundError: Wenn .env-Datei nicht existiert
    """

def validate_ssh_connection(config: Dict[str, Union[str, int]]) -> bool:
    """
    Testet SSH-Verbindung ohne Aufnahme zu starten.
    
    Args:
        config: SSH-Konfiguration von get_remote_host_config()
        
    Returns:
        True wenn Verbindung erfolgreich, False sonst
        
    Example:
        >>> from config import config, validate_ssh_connection
        >>> ssh_config = config.get_remote_host_config()
        >>> if validate_ssh_connection(ssh_config):
        ...     print("SSH-Verbindung OK")
    """
```

## 🔐 SSH Connection API

### 📡 Paramiko Integration
```python
class SSHManager:
    """
    SSH-Verbindungsmanager für Remote-Kamera-Steuerung.
    """
    
    def __init__(self, config: Dict[str, Union[str, int]]):
        """
        Initialisiert SSH-Manager.
        
        Args:
            config: SSH-Konfiguration (aus config.get_remote_host_config())
        """
        
    def connect(self) -> bool:
        """
        Stellt SSH-Verbindung her.
        
        Returns:
            True bei erfolgreicher Verbindung
            
        Raises:
            paramiko.AuthenticationException: Bei Authentifizierungsfehlern
            paramiko.SSHException: Bei SSH-Verbindungsfehlern
            socket.error: Bei Netzwerkproblemen
        """
        
    def execute_command(self, command: str, timeout: int = 30) -> Tuple[str, str, int]:
        """
        Führt Kommando auf Remote-Host aus.
        
        Args:
            command: Auszuführendes Kommando
            timeout: Timeout in Sekunden
            
        Returns:
            Tuple (stdout, stderr, exit_code)
            
        Example:
            >>> ssh = SSHManager(config.get_remote_host_config())
            >>> ssh.connect()
            >>> stdout, stderr, code = ssh.execute_command("libcamera-hello --list-cameras")
            >>> if code == 0:
            ...     print("Kameras gefunden:", stdout)
        """
        
    def upload_file(self, local_path: str, remote_path: str, 
                   progress_callback: Optional[Callable] = None) -> bool:
        """
        Lädt Datei auf Remote-Host hoch.
        
        Args:
            local_path: Lokaler Dateipfad
            remote_path: Remote-Dateipfad
            progress_callback: Optional progress callback function
            
        Returns:
            True bei erfolgreichem Upload
        """
        
    def download_file(self, remote_path: str, local_path: str,
                     progress_callback: Optional[Callable] = None) -> bool:
        """
        Lädt Datei vom Remote-Host herunter.
        
        Args:
            remote_path: Remote-Dateipfad
            local_path: Lokaler Ziel-Dateipfad
            progress_callback: Optional progress callback function
            
        Returns:
            True bei erfolgreichem Download
        """
        
    def disconnect(self):
        """Schließt SSH-Verbindung."""
```

## 📹 Camera Control API

### 🎥 LibCamera Interface
```python
class CameraController:
    """
    High-level Interface für libcamera-Steuerung.
    """
    
    def __init__(self, ssh_manager: SSHManager):
        """
        Initialisiert Kamera-Controller.
        
        Args:
            ssh_manager: Aktive SSH-Verbindung
        """
        
    def list_cameras(self) -> List[Dict[str, Union[str, int]]]:
        """
        Listet verfügbare Kameras auf.
        
        Returns:
            Liste von Kamera-Informationen:
            [
                {
                    'id': int,          # Kamera-ID
                    'model': str,       # Kamera-Modell
                    'resolution': str,  # Max. Auflösung
                    'formats': List[str] # Unterstützte Formate
                }
            ]
        """
        
    def capture_video(self, duration: int, width: int, height: int,
                     fps: int = 30, codec: str = 'h264',
                     output_path: str = None, **kwargs) -> bool:
        """
        Startet Video-Aufnahme.
        
        Args:
            duration: Aufnahmedauer in Minuten
            width: Video-Breite in Pixeln
            height: Video-Höhe in Pixeln
            fps: Framerate (default: 30)
            codec: Video-Codec (default: 'h264')
            output_path: Ausgabe-Pfad (optional)
            **kwargs: Zusätzliche libcamera-Parameter
            
        Returns:
            True bei erfolgreicher Aufnahme
            
        Example:
            >>> camera = CameraController(ssh_manager)
            >>> success = camera.capture_video(
            ...     duration=5,
            ...     width=1920,
            ...     height=1080,
            ...     rotation=180,
            ...     autofocus_mode='continuous'
            ... )
        """
        
    def capture_still(self, width: int, height: int,
                     output_path: str = None, **kwargs) -> bool:
        """
        Macht Einzelbild-Aufnahme.
        
        Args:
            width: Bild-Breite
            height: Bild-Höhe
            output_path: Ausgabe-Pfad
            **kwargs: libcamera-Parameter
            
        Returns:
            True bei erfolgreicher Aufnahme
        """
        
    def get_camera_status(self) -> Dict[str, Union[str, bool, float]]:
        """
        Prüft Kamera-Status.
        
        Returns:
            Status-Dictionary:
            {
                'available': bool,      # Kamera verfügbar
                'model': str,          # Kamera-Modell
                'temperature': float,   # Sensor-Temperatur (falls verfügbar)
                'last_error': str      # Letzter Fehler (falls vorhanden)
            }
        """
```

### 🎛️ LibCamera Parameters
```python
LIBCAMERA_PARAMETERS = {
    # Video-Parameter
    'width': {'type': int, 'min': 64, 'max': 4096, 'default': 1920},
    'height': {'type': int, 'min': 64, 'max': 2160, 'default': 1080},
    'fps': {'type': int, 'min': 1, 'max': 200, 'default': 30},
    'codec': {'type': str, 'options': ['h264', 'h265'], 'default': 'h264'},
    
    # Kamera-Einstellungen
    'rotation': {'type': int, 'options': [0, 90, 180, 270], 'default': 0},
    'autofocus_mode': {
        'type': str, 
        'options': ['manual', 'auto', 'continuous'], 
        'default': 'continuous'
    },
    'autofocus_range': {
        'type': str,
        'options': ['normal', 'macro', 'full'],
        'default': 'full'
    },
    
    # Erweiterte Parameter
    'hdr': {'type': str, 'options': ['off', 'auto'], 'default': 'off'},
    'roi': {'type': str, 'format': 'x,y,w,h', 'optional': True},
    'cam': {'type': int, 'options': [0, 1], 'default': 0}
}

def validate_libcamera_params(**kwargs) -> Tuple[bool, List[str]]:
    """
    Validiert libcamera-Parameter.
    
    Args:
        **kwargs: Parameter zum Validieren
        
    Returns:
        Tuple (valid: bool, errors: List[str])
    """
```

## 🎵 Audio Control API

### 🔊 Audio Recording Interface
```python
class AudioController:
    """
    Audio-Aufnahme-Controller.
    """
    
    def __init__(self, ssh_manager: SSHManager):
        """
        Initialisiert Audio-Controller.
        
        Args:
            ssh_manager: Aktive SSH-Verbindung
        """
        
    def list_audio_devices(self) -> List[Dict[str, Union[str, int]]]:
        """
        Listet verfügbare Audio-Geräte auf.
        
        Returns:
            Liste von Audio-Geräten:
            [
                {
                    'card': int,        # Karten-Nummer
                    'device': int,      # Device-Nummer
                    'name': str,        # Device-Name
                    'channels': int,    # Anzahl Kanäle
                    'sample_rates': List[int]  # Unterstützte Sample-Raten
                }
            ]
        """
        
    def record_audio(self, duration: int, sample_rate: int = 44100,
                    channels: int = 1, bit_depth: int = 16,
                    output_path: str = None) -> bool:
        """
        Startet Audio-Aufnahme.
        
        Args:
            duration: Aufnahmedauer in Minuten
            sample_rate: Sample-Rate in Hz (default: 44100)
            channels: Anzahl Kanäle (1=Mono, 2=Stereo)
            bit_depth: Bit-Tiefe (16 oder 24)
            output_path: Ausgabe-Pfad
            
        Returns:
            True bei erfolgreicher Aufnahme
        """
        
    def test_audio_device(self, card: int, device: int) -> bool:
        """
        Testet Audio-Gerät.
        
        Args:
            card: Karten-Nummer
            device: Device-Nummer
            
        Returns:
            True wenn Gerät funktioniert
        """
```

## 🤖 AI Integration API

### 🎯 YOLO Detection Interface
```python
class BirdDetector:
    """
    YOLOv8-basierte Vogel-Erkennung.
    """
    
    def __init__(self, model_path: str = 'yolov8n.pt', 
                 confidence: float = 0.5):
        """
        Initialisiert Vogel-Detektor.
        
        Args:
            model_path: Pfad zum YOLO-Modell
            confidence: Konfidenz-Schwelle (0.0-1.0)
        """
        
    def detect_birds(self, image_path: str) -> List[Dict[str, Union[str, float, List[float]]]]:
        """
        Erkennt Vögel in einem Bild.
        
        Args:
            image_path: Pfad zum Bild
            
        Returns:
            Liste von Erkennungen:
            [
                {
                    'class': str,           # 'bird'
                    'confidence': float,    # 0.0-1.0
                    'bbox': List[float],    # [x1, y1, x2, y2]
                    'timestamp': datetime   # Erkennungs-Zeitpunkt
                }
            ]
        """
        
    def analyze_activity(self, image_path: str) -> Dict[str, Union[float, List[Dict], datetime]]:
        """
        Analysiert Gesamtaktivität im Bild.
        
        Args:
            image_path: Pfad zum Bild
            
        Returns:
            Aktivitäts-Analyse:
            {
                'activity_score': float,    # Gesamtaktivität (0.0+)
                'objects': List[Dict],      # Alle erkannten Objekte
                'bird_count': int,          # Anzahl Vögel
                'timestamp': datetime       # Analyse-Zeitpunkt
            }
        """
        
    def get_model_info(self) -> Dict[str, Union[str, int, List[str]]]:
        """
        Informationen über das geladene Modell.
        
        Returns:
            Modell-Informationen:
            {
                'model_path': str,          # Pfad zum Modell
                'model_size': int,          # Dateigröße in Bytes
                'classes': List[str],       # Unterstützte Klassen
                'input_size': Tuple[int]    # Eingabe-Auflösung
            }
        """
```

## 🌐 REST API (Optional)

### 📡 Flask-basierte API
```python
@app.route('/api/status', methods=['GET'])
def get_system_status():
    """
    System-Status abrufen.
    
    Returns:
        JSON:
        {
            "timestamp": "2025-01-06T08:30:15",
            "cpu_temp": 45.2,
            "cpu_usage": 23.5,
            "memory_usage": 67.1,
            "disk_usage": 45.8,
            "camera_status": "available",
            "last_recording": "2025-01-06T08:00:00",
            "network_status": "connected"
        }
    """

@app.route('/api/recordings', methods=['GET'])
def list_recordings():
    """
    Alle Aufnahmen auflisten.
    
    Query Parameters:
        - limit: Anzahl Ergebnisse (default: 50)
        - offset: Offset für Paging (default: 0)
        - type: Filter nach Typ ('video', 'audio', 'slowmo')
        - date_from: Filter ab Datum (ISO format)
        - date_to: Filter bis Datum (ISO format)
    
    Returns:
        JSON:
        {
            "total": 123,
            "recordings": [
                {
                    "id": "uuid",
                    "path": "/path/to/recording",
                    "timestamp": "2025-01-06T08:30:15",
                    "type": "video",
                    "duration": 300,
                    "size": 1048576,
                    "resolution": "1920x1080",
                    "fps": 30
                }
            ]
        }
    """

@app.route('/api/trigger/<recording_type>', methods=['POST'])
def trigger_recording(recording_type: str):
    """
    Aufnahme ferngesteuert auslösen.
    
    Args:
        recording_type: 'video', 'audio', oder 'slowmo'
        
    Request Body (JSON):
        {
            "duration": 5,              # Dauer in Minuten
            "width": 1920,              # Video-Breite (nur Video)
            "height": 1080,             # Video-Höhe (nur Video)
            "fps": 30,                  # Framerate
            "quality": "high"           # Qualitäts-Preset
        }
    
    Returns:
        JSON:
        {
            "status": "started",
            "recording_id": "uuid",
            "estimated_completion": "2025-01-06T08:35:15"
        }
    """

@app.route('/api/ai/detect', methods=['POST'])
def detect_birds_api():
    """
    KI-Vogel-Erkennung für hochgeladenes Bild.
    
    Request: multipart/form-data mit 'image' file
    
    Returns:
        JSON:
        {
            "detections": [
                {
                    "class": "bird",
                    "confidence": 0.85,
                    "bbox": [100, 50, 200, 150]
                }
            ],
            "activity_score": 1.7,
            "processing_time": 0.234
        }
    """
```

## 📊 Data Models

### 🗃️ Recording Metadata
```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional, Dict, Any

@dataclass
class RecordingMetadata:
    """Metadaten einer Aufnahme."""
    
    id: str                          # Eindeutige ID
    timestamp: datetime              # Aufnahme-Zeitpunkt
    type: str                        # 'video', 'audio', 'slowmo'
    duration: int                    # Dauer in Sekunden
    file_path: str                   # Pfad zur Datei
    file_size: int                   # Dateigröße in Bytes
    
    # Video-spezifisch
    width: Optional[int] = None      # Video-Breite
    height: Optional[int] = None     # Video-Höhe
    fps: Optional[int] = None        # Framerate
    codec: Optional[str] = None      # Video-Codec
    
    # Audio-spezifisch
    sample_rate: Optional[int] = None    # Sample-Rate
    channels: Optional[int] = None       # Anzahl Kanäle
    bit_depth: Optional[int] = None      # Bit-Tiefe
    
    # Kamera-Parameter
    camera_settings: Optional[Dict[str, Any]] = None
    
    # KI-Daten
    ai_detections: Optional[Dict[str, Any]] = None

@dataclass 
class BirdDetection:
    """Vogel-Erkennungs-Daten."""
    
    timestamp: datetime              # Erkennungs-Zeitpunkt
    confidence: float               # Konfidenz-Wert (0.0-1.0)
    bbox: List[float]               # Bounding Box [x1,y1,x2,y2]
    image_path: str                 # Pfad zum analysierten Bild
    species: Optional[str] = None   # Vogelart (falls klassifiziert)
    activity_score: Optional[float] = None  # Aktivitäts-Score
```

## 🔧 Error Handling

### ❌ Custom Exceptions
```python
class VogelKameraError(Exception):
    """Basis-Exception für alle Vogel-Kamera-Fehler."""
    pass

class ConfigurationError(VogelKameraError):
    """Konfigurationsfehler."""
    pass

class SSHConnectionError(VogelKameraError):
    """SSH-Verbindungsfehler."""
    pass

class CameraError(VogelKameraError):
    """Kamera-bezogene Fehler."""
    pass

class AudioError(VogelKameraError):
    """Audio-bezogene Fehler."""
    pass

class AIModelError(VogelKameraError):
    """KI-Modell-Fehler."""
    pass

# Verwendung:
try:
    config = Config()
    errors = config.validate_config()
    if errors:
        raise ConfigurationError(f"Konfigurationsfehler: {errors}")
except ConfigurationError as e:
    logger.error(f"Konfiguration fehlerhaft: {e}")
    sys.exit(1)
```

## 📋 API Usage Examples

### 🔧 Complete Workflow Example
```python
#!/usr/bin/env python3
"""Vollständiges API-Verwendungsbeispiel."""

from config import Config
from api.ssh_manager import SSHManager
from api.camera_controller import CameraController
from api.audio_controller import AudioController
from api.bird_detector import BirdDetector

def main():
    # 1. Konfiguration laden
    config = Config()
    errors = config.validate_config()
    if errors:
        print(f"Konfigurationsfehler: {errors}")
        return
    
    # 2. SSH-Verbindung aufbauen
    ssh_config = config.get_remote_host_config()
    ssh_manager = SSHManager(ssh_config)
    
    if not ssh_manager.connect():
        print("SSH-Verbindung fehlgeschlagen")
        return
    
    # 3. Kamera-Controller initialisieren
    camera = CameraController(ssh_manager)
    cameras = camera.list_cameras()
    print(f"Verfügbare Kameras: {len(cameras)}")
    
    # 4. Video-Aufnahme starten
    success = camera.capture_video(
        duration=5,
        width=1920,
        height=1080,
        fps=30,
        rotation=180,
        autofocus_mode='continuous'
    )
    
    if success:
        print("Video-Aufnahme erfolgreich")
        
        # 5. Optional: KI-Analyse
        if config.get_ai_config()['enabled']:
            detector = BirdDetector()
            # Analyse des ersten Frames
            detections = detector.detect_birds('/tmp/frame.jpg')
            print(f"Vögel erkannt: {len(detections)}")
    
    # 6. Verbindung schließen
    ssh_manager.disconnect()

if __name__ == "__main__":
    main()
```

---

**📖 Siehe auch:**
- [[Configuration]] - Konfiguration einrichten
- [[Advanced Features]] - Erweiterte API-Nutzung
- [[Troubleshooting]] - API-Fehlerbehebung
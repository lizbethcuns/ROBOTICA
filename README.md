# ROBOTICA
3. ¿Cómo verificar si Python detecta los puertos COM?

Puedes usar:

import serial.tools.list_ports

ports = serial.tools.list_ports.comports()
print([p.device for p in ports])


Si te muestra algo como:

['COM3', 'COM4']
# ----------------------------------------------------------------------------------------------------------

Sí, ya tienes el SDK instalado y listo para usar.
Cuando conectes el Dobot por USB y quieras probar un ejemplo rápido, puedes usar este código mínimo:
Pythonfrom pydobot import Dobot

port = "COMx"  # cambia COMx por el puerto que te aparezca en Windows
device = Dobot(port=port, verbose=True)

(x, y, z, r, j1, j2, j3, j4) = device.pose()
print(f"x:{x} y:{y} z:{z} r:{r}")
# ----------------------------------------------------------------------------------------------------------
Ahora sí viene lo emocionante.
Sigue esto:

✔️ 1. Conecta el Dobot Magician con su cable USB

Espera 5 segundos.

✔️ 2. Ejecuta este código para detectar el puerto del robot:
import serial.tools.list_ports

for p in serial.tools.list_ports.comports():
    print(p.device, " - ", p.description)


Esto te mostrará algo como:

COM4 - USB-SERIAL CH340


Ese será el DOBOT.
# ----------------------------------------------------------------------------------------------------------
3. Una vez que tengamos el puerto correcto, ejecutamos el primer movimiento del DOBOT

Aquí está el script que moverá el brazo suavemente:

from pydobot import Dobot
import serial.tools.list_ports

# Identificar el puerto del Dobot
ports = serial.tools.list_ports.comports()
port = None

for p in ports:
    if "USB" in p.description or "CH340" in p.description:
        port = p.device

print("Conectando a:", port)

# Conexión al Dobot
robot = Dobot(port=port, verbose=True)

# Movimiento de prueba
robot.move_to(200, 0, 0, 0)
print("Movimiento completado.")

# Cerrar conexión
robot.close()
# ----------------------------------------------------------------------------------------------------------
 Usa OpenCV para capturar frames.


# Conectar al robot
CON_STR = {
    dType.DobotConnect.DobotConnect_NoError: "DobotConnect_NoError",
    dType.DobotConnect.DobotConnect_NotFound: "DobotConnect_NotFound",
    dType.DobotConnect.DobotConnect_Occupied: "DobotConnect_Occupied"
}
api = dType.load()
state = dType.ConnectDobot(api, "", 115200)[0]
print("Conexión:", CON_STR[state])
if state != dType.DobotConnect.DobotConnect_NoError:
    print("Error de conexión")
    exit()

# Configurar I/O (ejemplos del manual sección 5.16)
# TCRT5000 en ADC EIO12 (analógico)
# E18-D80NK en input EIO11
# Motor DC via PWM EIO14
# Buzzer en output EIO17

# Inicializar cámara
cap = cv2.VideoCapture(0)  # Cámara USB 0

# Función para clasificar con TCRT5000 (calibra valores)
def clasificar_reflectancia():
    valor_adc = dType.GetIOMultiplex(api, 12)[0]  # Leer ADC EIO12
    if valor_adc > 800: return "papel"  # Alto reflectancia
    elif 400 < valor_adc <= 800: return "plástico"
    else: return "metal"

# Función para visión con OpenCV (simple segmentación por color, adáptala)
def clasificar_vision():
    ret, frame = cap.read()
    if not ret: return None
    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    # Máscaras para colores (ej: azul para plástico, blanco para papel, gris para metal)
    # Ejemplo simple para azul (plástico)
    lower_azul = np.array([100, 150, 50])
    upper_azul = np.array([140, 255, 255])
    mask = cv2.inRange(hsv, lower_azul, upper_azul)
    if np.sum(mask) > 10000: return "plástico"  # Ajusta umbrales
    # Agrega más máscaras para papel/metal
    return "desconocido"  # Ver tutoriales como [Plastic Waste Detection](https://learnopencv.com/plastic-waste-detection-with-deep-learning/)

# Bucle principal
while True:
    # Detectar objeto con E18-D80NK
    if dType.GetIODI(api, 11)[0] == 0:  # Activo low
        print("Objeto detectado")
        dType.SetPTP(api, dType.PTPMode.PTPMOVJXYZMode, x_pick, y_pick, z_pick, r_pick)  # Mover a pick (coordenadas calibradas)
        # Clasificar
        tipo_ref = clasificar_reflectancia()
        tipo_vis = clasificar_vision()
        tipo = tipo_vis if tipo_vis != "desconocido" else tipo_ref  # Confirmar con visión
        print("Tipo:", tipo)
        # Depositar en contenedor correspondiente
        if tipo == "papel": deposito = [x_papel, y_papel, z_papel, r]
        elif tipo == "plástico": deposito = [x_plastico, y_plastico, z_plastico, r]
        else: deposito = [x_metal, y_metal, z_metal, r]
        dType.SetPTP(api, dType.PTPMode.PTPMOVJXYZMode, *deposito)
        # Buzzer sonido
        dType.SetIODO(api, 17, 1, True)  # Encender buzzer
        time.sleep(0.5)
        dType.SetIODO(api, 17, 0, True)  # Apagar
        # Control motor banda (PWM para velocidad)
        dType.SetIOPWM(api, 14, 50, 128, True)  # 50% duty cycle
    time.sleep(0.1)

# Desconectar
dType.DisconnectDobot(api)
cap.release()


Explicación: Reemplaza coordenadas (x_pick, etc.) con valores calibrados usando Teaching en DobotStudio. Calibra umbrales en funciones. Para motor, ajusta PWM. Ver ejemplos TCRT5000 Instructables, E18-D80NK Instructables. Para CV, usa Recyclable Waste Classifier video.

Pruebas: Ejecuta partes por separado. Usa Scripting en DobotStudio (páginas 144-145) para probar I/O antes de Python pleno.

device.move_to(200, 0, 150, 0, wait=True)


# ----------------------------------------------------------------------------------------------------------


5. Desarrollo de la App Móvil (HMI)
Usa MIT App Inventor para una app simple que monitoree conteo de objetos y controle inicio/pausa.

Paso a paso:
Ve a appinventor.mit.edu y crea un proyecto.
Diseña interfaz: Botones "Inicio", "Pausa", label para "Conteo total: 0".
Backend: En Python, crea un servidor simple con Flask para API (conteo, comandos).Pythonfrom flask import Flask, request
app = Flask(__name__)
conteo = 0

@app.route('/conteo', methods=['GET'])
def get_conteo():
    return str(conteo)

@app.route('/control', methods=['POST'])
def control():
    accion = request.form['accion']
    if accion == 'inicio':  # Inicia banda/motor
        dType.SetIOPWM(api, 14, 50, 128, True)
    elif accion == 'pausa':  # Pausa
        dType.SetIOPWM(api, 14, 50, 0, True)
    return "OK"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
En App Inventor: Usa Web component para HTTP GET/POST al IP del PC (e.g., http://192.168.1.100:5000/conteo). Actualiza label cada segundo. Botones envían POST para inicio/pausa.
Tutorial: Ver Medium guide y YouTube. Para backend, MIT con Python.


# ----------------------------------------------------------------------------------------------------------


3. Qué tienes que hacer YA MISMO (orden recomendado)
Paso 1 – Prueba conexión básica con Python (5 minutos)
Crea una carpeta en tu escritorio llamada Proyecto_Residuos, mete ahí los archivos del SDK correcto y crea un archivo test_conexion.py con este código:
Pythonimport DobotDllType as dType

# Carga la DLL (cámbiale la ruta si tu DLL está en otra carpeta)
api = dType.load()

# Conecta por USB (deja "" para que busque automáticamente el puerto COM)
state = dType.ConnectDobot(api, "", 115200)[0]

if state == 0:
    print("¡DOBOT CONECTADO!")
    dType.SetHomedCmd(api, isQueued=0)  # Homing rápido
else:
    print("Error de conexión, revisa cable/puerto COM")

# Desconectar al final
dType.DisconnectDobot(api)
Ejecuta y si dice “¡DOBOT CONECTADO!” ya ganaste la mitad del proyecto.
Paso 2 – Prueba tus sensores en DobotStudio primero
Abre DobotStudio → pestaña Advanced → I/O
Conecta:

Sensor inductivo (metal) → pin digital input (ej. EIO 7 o 11)
Sensor capacitivo (plástico/papel) → otro pin digital input (ej. EIO 8 o 12)
Relay 1 (motor banda) → pin digital output (ej. EIO 14)
Relay 2 o buzzer → otro output

Ahí puedes encender/apagar y leer en tiempo real para confirmar que todo funciona antes de pasar a Python.
Paso 3 – Cuando ya tengas los pines confirmados, me dices:

Qué pin usaste para sensor inductivo
Qué pin usaste para sensor capacitivo
Qué pin usaste para el relay del motor
y te paso el código Python COMPLETO y 100 % adaptado a tus sensores LJC18A3 + LJ18A3 + relays + OpenCV + conteo para la app móvil.



2. Instala las librerías que faltan (una sola línea)
Abre la terminal negra (CMD) que ya tienes abierta y pega esto:
Bashpip install opencv-python numpy flask pyserial
Dale Enter y espera 1-2 minutos.
3. Crea el primer programa que conecta el robot (copia y pega)
Dentro de la carpeta Magician_Python_SDK-main crea un archivo nuevo llamado
01_conexion.py
Pega exactamente este código (ya incluye la ruta correcta de la DLL):
Python# 01_conexion.py - Prueba de conexión DOBOT Magician
import DobotDllType as dType
import time
import os

# Ruta automática a la DLL (funciona aunque cambies de PC)
carpeta_sdk = os.path.dirname(os.path.abspath(__file__))
dll_path = os.path.join(carpeta_sdk, "DobotDll.dll")

# Carga la DLL
api = dType.load(dll_path)

print("Buscando el robot DOBOT Magician...")

# Conecta ("" = busca automáticamente el puerto COM)
con_state = dType.ConnectDobot(api, "", 115200)[0]

if con_state == 0:
    print("¡DOBOT CONECTADO CORRECTAMENTE!")
    print("Haciendo Homing...")
    dType.SetHOMECmd(api, temp=0, isQueued=0)
    time.sleep(4)
    print("Homing terminado. ¡Todo listo!")
else:
    print("ERROR de conexión")
    print("Posibles causas:")
    print("  - Cable USB suelto o en otro puerto")
    print("  - DobotStudio abierto al mismo tiempo → ciérralo")
    print("  - Robot apagado")

input("\nPresiona Enter para cerrar...")
dType.DisconnectDobot(api)
Guarda el archivo y ejecuta el archivo haciendo doble clic (o desde la terminal con python 01_conexion.py).
Qué debe pasar

El robot enciende la luz verde fuerte
Hace el homing (se mueve a la posición cero)
En pantalla dice “DOBOT CONECTADO CORRECTAMENTE!”

Cuando veas eso, mándame una foto o solo escribe:
“CONECTÓ”
y de inmediato te paso el código completo de tu proyecto con:

Sensor inductivo LJ18A3 (detecta metal)
Sensor capacitivo LJC18A3 (detecta plástico/papel)
2 relays (motor de banda + buzzer)
Cámara + OpenCV (para separar papel de plástico)
Conteo total
Control inicio/pausa desde la app móvil

Ya estás a un paso. Hazlo ahora y en 10 minutos me avisas. ¡Vas volando!


device.close()

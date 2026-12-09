# Helena – Asistente de voz en Python

Asistente personal controlado por voz, en español. Escucha pedidos por
micrófono, los interpreta y responde hablando. Proyecto personal para
practicar Python, consumo de librerías y APIs, y manejo de errores.

## Qué puede hacer
- Abrir YouTube o el navegador
- Decir el día de la semana y la hora
- Buscar en Wikipedia y leer un resumen
- Buscar en internet y reproducir videos de YouTube
- Contar bromas
- Consultar el precio de acciones (Apple, Amazon, Google)

## Comandos de voz
| Decí...                          | Acción                              |
|----------------------------------|-------------------------------------|
| "abrir youtube"                  | Abre YouTube                        |
| "abrir navegador"                | Abre Google                         |
| "qué día es hoy"                 | Dice el día de la semana            |
| "qué hora es"                    | Dice la hora actual                 |
| "busca en wikipedia [tema]"      | Lee un resumen de Wikipedia         |
| "busca en internet [tema]"       | Busca en Google                     |
| "reproducir [video]"             | Busca y reproduce en YouTube        |
| "broma"                          | Cuenta una broma                    |
| "precio de las acciones de [x]"  | Cotización de apple, amazon o google|
| "adiós"                          | Cierra el asistente                 |

## Tecnologías
Python · SpeechRecognition (Google Speech API) · pyttsx3 · pywhatkit ·
wikipedia · yfinance · pyjokes

## Instalación
> Requisitos: Windows (usa las voces del sistema), micrófono e internet.

1. Clonar el repositorio:
   `git clone https://github.com/thiaguito-blip/[nombre-del-repo]`
2. Instalar dependencias:
   `pip install pyttsx3 SpeechRecognition pywhatkit yfinance pyjokes wikipedia pyaudio`
3. Ejecutar:
   `python [nombre-del-archivo].py`

## Cómo funciona
1. `trasformar_audio_en_texto()` captura el audio y lo convierte en texto.
2. `pedir_cosas()` es el loop principal: compara el texto con los comandos
   conocidos y llama a la función correspondiente.
3. `hablar()` convierte la respuesta en voz con pyttsx3.

## Limitaciones y mejoras futuras
- Funciona solo en Windows (ids de voz del registro del sistema)
- Manejo de errores de Wikipedia (páginas ambiguas o inexistentes)
- Ampliar la lista de acciones y comandos
- Reconocimiento por palabras clave en lugar de frases exactas
- Soporte para inglés

## Autor
Thiago Grigera – [LinkedIn](https://linkedin.com/in/thiago-grigera-452631216)

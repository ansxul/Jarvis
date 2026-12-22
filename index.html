"""
JARVIS - a simple voice assistant.

Install:  pip install SpeechRecognition pyttsx3 pyaudio
Run:      python jarvis.py          (voice mode)
          python jarvis.py --text   (typing mode, no microphone needed)
"""
import ast
import datetime
import json
import operator
import sys
import urllib.parse
import urllib.request
import webbrowser
from pathlib import Path

try:
    import speech_recognition as sr
except ImportError:
    sr = None
try:
    import pyttsx3
except ImportError:
    pyttsx3 = None

NOTES = Path.home() / "jarvis_notes.txt"
SITES = {
    "youtube": "https://youtube.com",
    "google": "https://google.com",
    "gmail": "https://mail.google.com",
    "github": "https://github.com",
}
OPS = {ast.Add: operator.add, ast.Sub: operator.sub,
       ast.Mult: operator.mul, ast.Div: operator.truediv}


def speak(text):
    print(f"Jarvis: {text}")
    if pyttsx3:
        try:
            engine = pyttsx3.init()
            engine.setProperty("rate", 175)
            engine.say(text)
            engine.runAndWait()
        except Exception:
            pass  # the text is already printed


def listen(recognizer):
    with sr.Microphone() as source:
        print("Listening...")
        recognizer.adjust_for_ambient_noise(source, duration=0.5)
        try:
            audio = recognizer.listen(source, timeout=5, phrase_time_limit=8)
            heard = recognizer.recognize_google(audio, language="en-IN").lower()
        except (sr.WaitTimeoutError, sr.UnknownValueError):
            return ""
        except sr.RequestError:
            speak("Speech service is unreachable. Check your internet.")
            return ""
    print(f"You: {heard}")
    return heard


def calculate(expression):
    """Safe arithmetic (no eval)."""
    def walk(node):
        if isinstance(node, ast.Constant) and type(node.value) in (int, float):
            return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in OPS:
            return OPS[type(node.op)](walk(node.left), walk(node.right))
        if isinstance(node, ast.UnaryOp) and isinstance(node.op, ast.USub):
            return -walk(node.operand)
        raise ValueError("unsupported")
    return walk(ast.parse(expression, mode="eval").body)


def wikipedia_summary(topic):
    title = urllib.parse.quote(topic.strip().title().replace(" ", "_"), safe="")
    url = f"https://en.wikipedia.org/api/rest_v1/page/summary/{title}"
    request = urllib.request.Request(url, headers={"User-Agent": "Jarvis/1.0"})
    with urllib.request.urlopen(request, timeout=8) as response:
        text = json.load(response).get("extract", "")
    return ". ".join(text.split(". ")[:2])


def handle(command):
    """Run one command. Returns False when Jarvis should stop."""
    if command in ("exit", "quit", "stop", "goodbye", "bye"):
        speak("Goodbye.")
        return False

    if command in ("hello", "hi", "hey"):
        speak("Hello. How can I help?")
    elif "time" in command.split():
        speak(datetime.datetime.now().strftime("It is %I:%M %p"))
    elif "date" in command.split():
        speak(datetime.date.today().strftime("Today is %A, %d %B %Y"))
    elif command.startswith("open "):
        name = command[5:].strip()
        if name in SITES:
            speak(f"Opening {name}")
            webbrowser.open(SITES[name])
        else:
            speak(f"I don't know the site {name} yet.")
    elif command.startswith("search "):
        query = command[7:]
        speak(f"Searching for {query}")
        webbrowser.open("https://google.com/search?q=" + urllib.parse.quote_plus(query))
    elif command.startswith("play "):
        query = command[5:]
        speak(f"Finding {query} on YouTube")
        webbrowser.open("https://youtube.com/results?search_query="
                        + urllib.parse.quote_plus(query))
    elif command.startswith(("who is ", "what is ")):
        topic = command.split(" is ", 1)[1].rstrip("?")
        try:
            speak(f"The answer is {calculate(topic.replace('x', '*')):g}")
            return True
        except (ValueError, SyntaxError, ZeroDivisionError, OverflowError):
            pass
        try:
            speak(wikipedia_summary(topic) or "I found nothing on that.")
        except Exception:
            speak("I couldn't look that up.")
    elif command.startswith("note "):
        with NOTES.open("a", encoding="utf-8") as file:
            file.write(command[5:] + "\n")
        speak("Noted.")
    elif command == "read notes":
        text = NOTES.read_text(encoding="utf-8") if NOTES.exists() else ""
        speak(text or "You have no notes.")
    else:
        speak("Sorry, I don't know that command yet.")
    return True


def main():
    text_mode = "--text" in sys.argv or sr is None
    recognizer = None if text_mode else sr.Recognizer()
    speak("Jarvis online.")
    if text_mode:
        print("Typing mode. Example: open youtube")
    else:
        print("Start each command with 'Jarvis'. Example: Jarvis, open youtube")

    while True:
        if text_mode:
            command = input("You: ").lower().strip()
        else:
            try:
                heard = listen(recognizer)
            except (OSError, AttributeError):
                print("Microphone unavailable, switching to typing mode.")
                text_mode = True
                continue
            if "jarvis" not in heard:
                continue
            command = heard.split("jarvis", 1)[1].strip(" ,")
            if not command:
                speak("Yes?")
                command = listen(recognizer)

        if command and not handle(command):
            break


if __name__ == "__main__":
    try:
        main()
    except (KeyboardInterrupt, EOFError):
        print("\nJarvis offline.")

import os
import sys
from datetime import datetime
import speech_recognition as sr

LOG_FILE = "log_speech.txt"
NOTES_FILE = "notes.txt"

# Настройки режимов:
# Для Уровня 1 (Junior) можно поставить REQUIRE_WAKE_WORD = False.
# Для Уровня 2 (Middle) установите REQUIRE_WAKE_WORD = True и SHOW_HYPOTHESES = True.
REQUIRE_WAKE_WORD = False
SHOW_HYPOTHESES = True
AMBIENT_DURATION = 1.0  # Для эксперимента в Уровне 3 меняйте на 0.5 или 2.0


def log_speech(text: str) -> None:
    """Дописывает распознанный текст в журнал с меткой времени."""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with open(LOG_FILE, "a", encoding="utf-8") as f:
        f.write(f"[{timestamp}] {text}\n")


def save_note(note_text: str) -> None:
    """Сохраняет заметку в файл notes.txt с датой и временем."""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with open(NOTES_FILE, "a", encoding="utf-8") as f:
        f.write(f"[{timestamp}] {note_text}\n")


def read_notes() -> None:
    """Считывает и выводит все заметки из файла notes.txt."""
    if not os.path.exists(NOTES_FILE):
        print("Ассистент: Файл заметок пока пуст.")
        return
    with open(NOTES_FILE, "r", encoding="utf-8") as f:
        content = f.read().strip()
    if not content:
        print("Ассистент: У вас пока нет сохранённых заметок.")
    else:
        print("\n--- Ваши заметки ---")
        print(content)
        print("--------------------\n")


def react(text: str) -> bool:
    """
    Обрабатывает распознанную команду.
    Возвращает False, если нужно завершить программу, иначе True.
    """
    lower = text.lower().strip()

    # Проверка слова активации (Уровень 2)
    if REQUIRE_WAKE_WORD:
        matched_wake = next((w for w in WAKE_WORDS if w in lower), None)
        if not matched_wake:
            print("Ассистент: Слово активации («Аида») не обнаружено — фраза проигнорирована.")
            return True
        # Убираем слово активации из текста для чистой обработки команд
        lower = lower.replace(matched_wake, "", 1).strip(" ,.!?")

    # Команды для заметок (Уровень 3)
    if "запиши" in lower:
        idx = lower.find("запиши")
        note_content = lower[idx + len("запиши"):].strip(" :,-")
        if note_content:
            save_note(note_content)
            print(f"Ассистент: Заметка сохранена: «{note_content}».")
        else:
            print("Ассистент: После слова «запиши» не было текста заметки.")
        return True

    if "прочитай заметки" in lower:
        read_notes()
        return True

    # Базовые и добавленные реакции (Уровень 1)
    if "привет" in lower or "здравствуй" in lower:
        print("Ассистент: Привет! Чем могу помочь?")
    elif "спасибо" in lower:
        print("Ассистент: Всегда пожалуйста! Рад помочь.")
    elif "музык" in lower:
        print("Ассистент: Включаю подборку любимых треков (режим имитации).")
    elif "погода" in lower:
        print("Ассистент: За окном отличная погода для программирования на Python!")
    elif "время" in lower or "который час" in lower:
        now = datetime.now().strftime("%H:%M")
        print(f"Ассистент: Сейчас {now}.")
    elif "пока" in lower or "выход" in lower or "стоп" in lower:
        print("Ассистент: До свидания! Завершаю работу.")
        return False
    else:
        print(f"Ассистент: Команда распознана («{text}»), но специальная реакция не задана.")

    return True


def recognize_audio(recognizer: sr.Recognizer, audio: sr.AudioData) -> str | None:
    """Отправляет аудио в Google STT, при необходимости печатает все гипотезы."""
    try:
        if SHOW_HYPOTHESES:
            result = recognizer.recognize_google(audio, language="ru-RU", show_all=True)
            if not result or "alternative" not in result:
                raise sr.UnknownValueError()
            print("Гипотезы распознавания:", result["alternative"])
            return result["alternative"][0]["transcript"]

        return recognizer.recognize_google(audio, language="ru-RU")

    except sr.UnknownValueError:
        print("Не удалось распознать речь (тишина или нечёткий звук).")
    except sr.RequestError as exc:
        print(f"Ошибка сервиса распознавания (проверьте интернет): {exc}")
    return None


def run_from_files(recognizer: sr.Recognizer, file_paths: list[str]) -> None:
    """Резервный режим: распознавание заранее записанных WAV-файлов."""
    print("Запуск в режиме чтения аудиофайлов...")
    for path in file_paths:
        if not os.path.exists(path):
            print(f"Файл не найден: {path}")
            continue

        print(f"\nОбработка файла: {path}")
        with sr.AudioFile(path) as source:
            audio = recognizer.record(source)

        text = recognize_audio(recognizer, audio)
        if text:
            print(f"Распознано: {text}")
            log_speech(text)
            if not react(text):
                break


def run_from_mic(recognizer: sr.Recognizer) -> None:
    """Основной режим: прослушивание через микрофон."""
    print("Запуск в режиме микрофона. Скажите «пока» или нажмите Ctrl+C для выхода.")
    with sr.Microphone() as source:
        print(f"Калибровка фонового шума ({AMBIENT_DURATION} сек)...")
        recognizer.adjust_for_ambient_noise(source, duration=AMBIENT_DURATION)

        while True:
            print("\nСлушаю...")
            try:
                audio = recognizer.listen(source, timeout=5, phrase_time_limit=8)
            except sr.WaitTimeoutError:
                print("Таймаут ожидания речи. Повторное прослушивание...")
                continue

            text = recognize_audio(recognizer, audio)
            if text:
                print(f"Вы сказали: {text}")
                log_speech(text)
                if not react(text):
                    break


def main() -> None:
    recognizer = sr.Recognizer()

    # Если переданы пути к WAV-файлам, запускаем fallback-режим
    if len(sys.argv) > 1:
        run_from_files(recognizer, sys.argv[1:])
        return

    try:
        run_from_mic(recognizer)
    except KeyboardInterrupt:
        print("\nПрограмма остановлена пользователем.")
    except (AttributeError, OSError) as exc:
        print(f"Ошибка микрофона/PyAudio: {exc}")
        print("Передайте WAV-файлы аргументами: python voice_assistant_final.py audio/test.wav")


if __name__ == "__main__":
    main()

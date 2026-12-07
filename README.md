# auto_organizer.py
Python 
import json
import os
import shutil
import time
from datetime import datetime

INPUT_DIR = "notes_input"
PRIORITY_DIR = "priority_notes"
STATE_FILE = "processed_state.json"
REPORT_FILE = "automation_log.txt"
KEYWORDS = ["urgent", "important", "todo"]


def load_state():
  if os.path.exists(STATE_FILE):
    with open(STATE_FILE, "r", encoding="utf-8") as f:
      return json.load(f)
  return {}


def save_state(state):
  with open(STATE_FILE, "w", encoding="utf-8") as f:
    json.dump(state, f, indent=2)


def write_log(message):
  timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
  line = f"[{timestamp}] {message}"
  print(line)
  with open(REPORT_FILE, "a", encoding="utf-8") as f:
    f.write(line + "\n")


def process_file(filename, state):
  full_path = os.path.join(INPUT_DIR, filename)
  stat = os.stat(full_path)
  signature = f"{stat.st_size}_{int(stat.st_mtime)}"

  # Agar file pehle hi isi roop mein process ho chuki hai, to chhod do
  if state.get(filename) == signature:
    return

  with open(full_path, "r", encoding="utf-8", errors="ignore") as f:
    content = f.read()

  lines = content.splitlines()
  words = content.split()
  lower_content = content.lower()

  matched_keywords = [kw for kw in KEYWORDS if kw in lower_content]

  # Niyam: Agar koi zaroori keyword mila, to priority folder mein copy karo
  if matched_keywords:
    os.makedirs(PRIORITY_DIR, exist_ok=True)
    shutil.copy2(full_path, os.path.join(PRIORITY_DIR, filename))
    write_log(
        f"PRIORITY '{filename}' -> keywords: {', '.join(matched_keywords)}"
        f" | Lines: {len(lines)}, Words: {len(words)}"
    )
  else:
    write_log(
        f"PROCESSED '{filename}' -> Lines: {len(lines)}, Words: {len(words)}"
    )

  state[filename] = signature
  save_state(state)


def run_automation(interval=10):
  os.makedirs(INPUT_DIR, exist_ok=True)
  state = load_state()
  write_log(f"Automation start hua. '{INPUT_DIR}' par nazar rakhi ja rahi hai...")

  try:
    while True:
      for filename in sorted(os.listdir(INPUT_DIR)):
        if filename.endswith(".txt"):
          file_path = os.path.join(INPUT_DIR, filename)
          if os.path.isfile(file_path):
            process_file(filename, state)
      time.sleep(interval)
  except KeyboardInterrupt:
    write_log("Automation band kiya gaya (user stop).")


if __name__ == "__main__":
  run_automation(interval=10)
  

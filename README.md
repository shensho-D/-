# -
一个便捷化知识库
[Uploading KnowledgeBase.zip…]()
"""Knowledge Base Desktop App"""
import os, sys, subprocess, threading, webview, socket, time

os.chdir(os.path.dirname(os.path.abspath(__file__)))

def is_running():
    try:
        s = socket.socket(); s.settimeout(0.5)
        s.connect(('127.0.0.1', 8000)); s.close()
        return True
    except Exception:
        return False

if not is_running():
    # Use Python backend (stable)
    import uvicorn
    sys.path.insert(0, 'backend')
    def start_python():
        uvicorn.run("backend.main:app", host="127.0.0.1", port=8000, log_level="error")
    t = threading.Thread(target=start_python, daemon=True)
    t.start()

    for _ in range(20):
        if is_running():
            break
        time.sleep(0.3)

webview.create_window(
    title='知识库',
    url='http://localhost:8000',
    width=1200,
    height=800,
    min_size=(800, 600),
)
webview.start()

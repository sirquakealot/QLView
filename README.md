Shows live server info, the current map and player list, and connects with one click.

`main.py` (entry point, window + tray) · `ui.py` (`UIManager`) · `server.py` (`ServerHandler`, A2S + ping) · `utils.py` (config/favorites/autostart) · `config.py` (constants, color schemes)
```
pip install python-a2s Pillow pystray winshell pywin32
python main.py
```
```
pyinstaller --noconsole --icon="quake3.ico" --onedir --add-data="quake3.ico;." --add-data="Mapshots;Mapshots" --hidden-import="pystray._win32" main.py
```
![preview1](https://github.com/sirquakealot/QLView/releases/download/v1.73/preview1.jpg "QLView")

GL & HF

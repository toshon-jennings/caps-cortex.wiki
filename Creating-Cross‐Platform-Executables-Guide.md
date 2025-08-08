# Creating Cross‐Platform Executables for Your Python Script

## Method 1: PyInstaller (Recommended)

PyInstaller is the most popular tool for creating standalone executables from Python scripts.

### Installation
```bash
pip install pyinstaller
```

### Basic Usage

**For a simple executable:**
```bash
pyinstaller --onefile config-snapshot.py
```

**For a more optimized executable with custom icon:**
```bash
pyinstaller --onefile --windowed --name "ConfigSnapshot" --icon=icon.ico config-snapshot.py
```

### Platform-Specific Commands

**Windows:**
```bash
# Basic executable
pyinstaller --onefile config_snapshot.py

# With Windows-specific optimizations
pyinstaller --onefile --windowed --name "ConfigSnapshot" --icon=icon.ico --add-data "README.txt;." config-snapshot.py
```

**Linux/Mac:**
```bash
# Basic executable
pyinstaller --onefile config-snapshot.py

# With optimizations
pyinstaller --onefile --name "ConfigSnapshot" --add-data "README.txt:." config-snapshot.py
```

### PyInstaller Spec File

Create a `config_snapshot.spec` file for more control:

```python
# -*- mode: python ; coding: utf-8 -*-

block_cipher = None

a = Analysis(
    ['config-snapshot.py'],
    pathex=[],
    binaries=[],
    datas=[],
    hiddenimports=['json', 'platform', 'subprocess', 'webbrowser'],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    win_no_prefer_redirects=False,
    win_private_assemblies=False,
    cipher=block_cipher,
    noarchive=False,
)

pyz = PYZ(a.pure, a.zipped_data, cipher=block_cipher)

exe = EXE(
    pyz,
    a.scripts,
    a.binaries,
    a.zipfiles,
    a.datas,
    [],
    name='SysAudit',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    upx_exclude=[],
    runtime_tmpdir=None,
    console=True,
    disable_windowed_traceback=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
)
```

Then run: `pyinstaller sysaudit.spec`

## Method 2: Auto-py-to-exe (GUI for PyInstaller)

A graphical interface for PyInstaller that's easier for beginners.

### Installation
```bash
pip install auto-py-to-exe
```

### Usage
```bash
auto-py-to-exe
```

This opens a GUI where you can:
- Select your Python file
- Choose one file or one directory output
- Add an icon
- Configure advanced options
- Generate the executable

## Method 3: cx_Freeze

Another popular alternative that works well across platforms.

### Installation
```bash
pip install cx_freeze
```

### Setup Script (setup.py)
```python
from cx_Freeze import setup, Executable
import sys

# Dependencies are automatically detected, but it might need fine tuning.
build_options = {
    'packages': ['json', 'platform', 'subprocess', 'webbrowser', 'datetime', 'pathlib', 'shutil'],
    'excludes': []
}

base = 'Win32GUI' if sys.platform == 'win32' else None

executables = [
    Executable('config-snapshot.py', base=base, target_name='ConfigSnapshot')
]

setup(name='SysAudit',
      version='1.0',
      description='System Audit Tool',
      options={'build_exe': build_options},
      executables=executables)
```

### Build Commands
```bash
# Build
python setup.py build

# Create installer (Windows)
python setup.py bdist_msi
```

## Method 4: Nuitka (Performance-focused)

Compiles Python to C++ for better performance.

### Installation
```bash
pip install nuitka
```

### Usage
```bash
# Basic compilation
python -m nuitka --onefile config-snapshot.py

# With optimizations
python -m nuitka --onefile --enable-plugin=anti-bloat --windows-disable-console config-snapshot.py
```

## Platform-Specific Considerations

### Windows
- Use `--windowed` or `--noconsole` to hide the console window
- Add an `.ico` icon file with `--icon=icon.ico`
- Consider code signing for distribution
- Test on different Windows versions

### macOS
- May need to handle app bundling for distribution
- Consider code signing and notarization for distribution outside the App Store
- Use `--osx-bundle-identifier` for proper app identification

### Linux
- Consider creating `.deb` or `.rpm` packages
- May need to handle different distributions
- AppImage is a good cross-distro option

## Build Scripts for Automation

### Windows Batch Script (build_windows.bat)
```batch
@echo off
echo Building Windows executable...
pyinstaller --onefile --windowed --name "ConfigSnapshot" --icon=icon.ico config-snapshot.py
echo Build complete! Check dist/ folder
pause
```

### Linux/Mac Shell Script (build_unix.sh)
```bash
#!/bin/bash
echo "Building executable..."
pyinstaller --onefile --name "ConfigSnapshot" config-snapshot.py
echo "Build complete! Check dist/ folder"
```

## Recommendations

1. **Start with PyInstaller** - it's the most reliable and widely used
2. **Test thoroughly** on each target platform
3. **Use virtual environments** to ensure clean dependencies
4. **Consider file size** - use `--exclude-module` to remove unnecessary modules
5. **Handle permissions** - ensure your script has necessary permissions for system info gathering
6. **Add error handling** for missing dependencies or permissions

## Distribution Tips

- **Windows**: Consider using NSIS or Inno Setup for installers
- **macOS**: Create DMG files for easy distribution
- **Linux**: Consider Flatpak, Snap, or AppImage for universal distribution
- **All platforms**: Include clear documentation and system requirements

## Troubleshooting Common Issues

1. **Missing modules**: Add them to `hiddenimports` in spec file
2. **Large file size**: Use `--exclude-module` for unused packages
3. **Slow startup**: Consider using `--debug` to identify bottlenecks
4. **Permission issues**: Test with different user permissions
5. **Path issues**: Use relative paths and bundle required files

The executable will be created in the `dist/` folder after building.
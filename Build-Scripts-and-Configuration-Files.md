<pre><code>
# Build configuration and scripts for SysAudit`

`# 1. PyInstaller Spec File (sysaudit.spec)`
`# Save this as sysaudit.spec`
`"""`
`# -*- mode: python ; coding: utf-8 -*-`

`block_cipher = None`

`a = Analysis(`
    `['config-snapshot.py'],`
    `pathex=[],`
    `binaries=[],`
    `datas=[],`
    `hiddenimports=[`
        `'json', 'platform', 'subprocess', 'sys', 'os', 'webbrowser',`
        `'datetime', 'pathlib', 'shutil'`
    `],`
    `hookspath=[],`
    `hooksconfig={},`
    `runtime_hooks=[],`
    `excludes=[`
        `'tkinter', 'matplotlib', 'numpy', 'pandas', 'PIL', 'PyQt5', `
        `'PyQt6', 'PySide2', 'PySide6'`
    `],`
    `win_no_prefer_redirects=False,`
    `win_private_assemblies=False,`
    `cipher=block_cipher,`
    `noarchive=False,`
`)`

`pyz = PYZ(a.pure, a.zipped_data, cipher=block_cipher)`

`exe = EXE(`
    `pyz,`
    `a.scripts,`
    `a.binaries,`
    `a.zipfiles,`
    `a.datas,`
    `[],`
    `name='SysAudit',`
    `debug=False,`
    `bootloader_ignore_signals=False,`
    `strip=False,`
    `upx=True,`
    `upx_exclude=[],`
    `runtime_tmpdir=None,`
    `console=True,  # Set to False if you don't want console window`
    `disable_windowed_traceback=False,`
    `target_arch=None,`
    `codesign_identity=None,`
    `entitlements_file=None,`
    `icon='icon.ico'  # Add your icon file here`
`)`
`"""`

`# 2. Windows Build Script (build_windows.bat)`
`# Save this as build_windows.bat`
`windows_build_script = """`
`@echo off`
`title SysAudit Builder for Windows`
`echo ======================================`
`echo    SysAudit Windows Builder`
`echo ======================================`
`echo.`

`echo [1/5] Checking Python installation...`
`python --version >nul 2>&1`
`if errorlevel 1 (`
    `echo ERROR: Python is not installed or not in PATH`
    `echo Please install Python and try again.`
    `pause`
    `exit /b 1`
`)`
`echo ✓ Python found`

`echo.`
`echo [2/5] Installing/updating PyInstaller...`
`pip install --upgrade pyinstaller`
`if errorlevel 1 (`
    `echo ERROR: Failed to install PyInstaller`
    `pause`
    `exit /b 1`
`)`
`echo ✓ PyInstaller ready`

`echo.`
`echo [3/5] Cleaning previous builds...`
`if exist dist rmdir /s /q dist`
`if exist build rmdir /s /q build`
`if exist __pycache__ rmdir /s /q __pycache__`
`echo ✓ Cleaned`

`echo.`
`echo [4/5] Building executable...`
`pyinstaller --onefile --name "ConfigSnapshot" config-snapshot.py`
`if errorlevel 1 (`
    `echo ERROR: Build failed`
    `pause`
    `exit /b 1`
`)`
`echo ✓ Build successful`

`echo.`
`echo [5/5] Build complete!`
`echo ✓ Executable created: dist\\SysAudit.exe`
`echo.`
`echo You can now distribute the SysAudit.exe file`
`echo The executable is standalone and doesn't require Python to be installed`
`echo.`
`pause`
`"""`

`# 3. Linux/Mac Build Script (build_unix.sh)`
`# Save this as build_unix.sh and make it executable with: chmod +x build_unix.sh`
`unix_build_script = """#!/bin/bash`

`echo "======================================"`
`echo "   SysAudit Unix Builder"`
`echo "======================================"`
`echo`

`# Colors for output`
`RED='\\033[0;31m'`
`GREEN='\\033[0;32m'`
`YELLOW='\\033[1;33m'`
`NC='\\033[0m' # No Color`

`echo -e "${YELLOW}[1/5]${NC} Checking Python installation..."`
`if ! command -v python3 &> /dev/null && ! command -v python &> /dev/null; then`
    `echo -e "${RED}ERROR:${NC} Python is not installed"`
    `echo "Please install Python 3 and try again."`
    `exit 1`
`fi`

`# Use python3 if available, otherwise python`
`if command -v python3 &> /dev/null; then`
    `PYTHON_CMD="python3"`
    `PIP_CMD="pip3"`
`else`
    `PYTHON_CMD="python"`
    `PIP_CMD="pip"`
`fi`

`echo -e "${GREEN}✓${NC} Python found ($($PYTHON_CMD --version))"`

`echo`
`echo -e "${YELLOW}[2/5]${NC} Installing/updating PyInstaller..."`
`$PIP_CMD install --upgrade pyinstaller`
`if [ $? -ne 0 ]; then`
    `echo -e "${RED}ERROR:${NC} Failed to install PyInstaller"`
    `exit 1`
`fi`
`echo -e "${GREEN}✓${NC} PyInstaller ready"`

`echo`
`echo -e "${YELLOW}[3/5]${NC} Cleaning previous builds..."`
`rm -rf dist build __pycache__ *.spec`
`echo -e "${GREEN}✓${NC} Cleaned"`

`echo`
`echo -e "${YELLOW}[4/5]${NC} Building executable..."`
`pyinstaller --onefile --name "ConfigSnapshot" config-snapshot.py`
`if [ $? -ne 0 ]; then`
    `echo -e "${RED}ERROR:${NC} Build failed"`
    `exit 1`
`fi`
`echo -e "${GREEN}✓${NC} Build successful"`

`echo`
`echo -e "${YELLOW}[5/5]${NC} Build complete!"`
`echo -e "${GREEN}✓${NC} Executable created: dist/SysAudit"`
`echo`

`# Make the executable... executable`
`chmod +x dist/SysAudit`

`echo "You can now distribute the SysAudit executable"`
`echo "The executable is standalone and doesn't require Python to be installed"`
`echo`
`echo "To run: ./dist/SysAudit"`
`"""`

`# 4. Cross-platform Python build script (build.py)`
`# Save this as build.py`
`python_build_script = '''#!/usr/bin/env python3`
`"""`
`Cross-platform build script for SysAudit`
`Supports Windows, Linux, and macOS`
`"""`

`import os`
`import sys`
`import shutil`
`import subprocess`
`import platform`
`from pathlib import Path`

`def run_command(cmd, description=""):`
    `"""Run a command and handle errors"""`
    `print(f"Running: {description or cmd}")`
    `try:`
        `result = subprocess.run(cmd, shell=True, check=True, `
                              `capture_output=True, text=True)`
        `return True`
    `except subprocess.CalledProcessError as e:`
        `print(f"ERROR: {e}")`
        `print(f"Output: {e.output}")`
        `return False`

`def clean_build():`
    `"""Clean previous build artifacts"""`
    `print("🧹 Cleaning previous builds...")`
    `dirs_to_clean = ['dist', 'build', '__pycache__']`
    `files_to_clean = ['*.spec']`
    
    `for dir_name in dirs_to_clean:`
        `if os.path.exists(dir_name):`
            `shutil.rmtree(dir_name)`
            `print(f"   Removed {dir_name}/")`
    
    `for pattern in files_to_clean:`
        `for file_path in Path('.').glob(pattern):`
            `file_path.unlink()`
            `print(f"   Removed {file_path}")`

`def install_pyinstaller():`
    `"""Install or upgrade PyInstaller"""`
    `print("📦 Installing/updating PyInstaller...")`
    `cmd = f"{sys.executable} -m pip install --upgrade pyinstaller"`
    `return run_command(cmd, "Installing PyInstaller")`

`def build_executable():`
    `"""Build the executable using PyInstaller"""`
    `print("🔨 Building executable...")`
    
    `# Base command`
    `cmd = [`
        `"pyinstaller",`
        `"--onefile",`
        `"--name", "SysAudit",`
    `]`
    
    `# Platform-specific options`
    `system = platform.system().lower()`
    `if system == "windows":`
        `cmd.extend(["--console"])  # Keep console on Windows for now`
        `# cmd.extend(["--icon", "icon.ico"])  # Add if you have an icon`
    `elif system == "darwin":  # macOS`
        `cmd.extend(["--console"])`
    `else:  # Linux`
        `cmd.extend(["--console"])`
    
    `# Add the Python script`
    `cmd.append("config-snapshot.py")`
    
    `# Run the build command`
    `cmd_str = " ".join(cmd)`
    `return run_command(cmd_str, "Building with PyInstaller")`

`def make_executable():`
    `"""Make the file executable on Unix systems"""`
    `if platform.system().lower() != "windows":`
        `executable_path = Path("dist/ConfigSnapshot")`
        `if executable_path.exists():`
            `os.chmod(executable_path, 0o755)`
            `print("✓ Made executable file executable")`

`def main():`
    `print("=" * 50)`
    `print("    SysAudit Cross-Platform Builder")`
    `print("=" * 50)`
    `print(f"Platform: {platform.system()} {platform.release()}")`
    `print(f"Python: {sys.version}")`
    `print()`
    
    `# Check if the source file exists`
    `if not Path("config-snapshot.py").exists():`
        `print("❌ ERROR: config-snapshot.py not found in current directory")`
        `print("Please ensure you're running this script in the same directory as config-snapshot.py")`
        `return 1`
    
    `# Build steps`
    `steps = [`
        `("Cleaning builds", clean_build),`
        `("Installing PyInstaller", install_pyinstaller),`
        `("Building executable", build_executable),`
        `("Setting permissions", make_executable),`
    `]`
    
    `for i, (description, func) in enumerate(steps, 1):`
        `print(f"[{i}/{len(steps)}] {description}...")`
        `if not func():`
            `print(f"❌ Failed at step: {description}")`
            `return 1`
        `print("✅ Success\\n")`
    
    `# Final success message`
    `print("=" * 50)`
    `print("🎉 Build completed successfully!")`
    `print()`
    
    `executable_name = "SysAudit.exe" if platform.system().lower() == "windows" else "SysAudit"`
    `executable_path = Path("dist") / executable_name`
    
    `if executable_path.exists():`
        `size_mb = executable_path.stat().st_size / (1024 * 1024)`
        `print(f"📁 Executable: {executable_path}")`
        `print(f"📏 Size: {size_mb:.1f} MB")`
        `print()`
        `print("The executable is standalone and doesn't require Python to be installed on the target system.")`
        `print()`
        
        `if platform.system().lower() == "windows":`
            `print("To run: double-click SysAudit.exe")`
        `else:`
            `print(f"To run: ./{executable_path}")`
    `else:`
        `print("❌ Executable not found in expected location")`
        `return 1`
    
    `return 0`

`if __name__ == "__main__":`
    `sys.exit(main())`
`'''`

`print("Build Scripts Created!")`
`print("=" * 50)`
`print("I've created comprehensive build scripts for your SysAudit tool:")`
`print()`
`print("1. **sysaudit.spec** - PyInstaller configuration")`
`print("2. **build_windows.bat** - Windows batch script")`
`print("3. **build_unix.sh** - Linux/Mac shell script") `
`print("4. **build.py** - Cross-platform Python script")
<code><pre>
# Python & Playwright Cheatsheet (macOS `zsh`)

## 1. Check Versions
| Tool | Command | Description |
| :--- | :--- | :--- |
| **Python** | `python3 --version` | Check installed Python version |
| **pip** | `python3 -m pip --version` | Check package installer (`pip`) version |
| **pytest** | `python3 -m pytest --version` | Check `pytest` version |
| **Playwright** | `python3 -m playwright --version` | Check Playwright CLI version |
| **All Packages** | `python3 -m pip list` | List all installed packages and versions |

---

## 2. Install Commands
| Task | Command |
| :--- | :--- |
| **Install pytest** | `python3 -m pip install pytest` |
| **Install Playwright + pytest plugin** | `python3 -m pip install pytest-playwright` |
| **Install all Playwright browsers** | `python3 -m playwright install` |
| **Install only Chromium browser** | `python3 -m playwright install chromium` |

---

## 3. Update (Upgrade) Commands
| Task | Command |
| :--- | :--- |
| **Upgrade pip** | `python3 -m pip install --upgrade pip` |
| **Upgrade pytest** | `python3 -m pip install --upgrade pytest` |
| **Upgrade Playwright + pytest plugin** | `python3 -m pip install --upgrade pytest-playwright playwright` |
| **Update Playwright browsers** | `python3 -m playwright install` |

---

## 4. Run Scripts & Tests
| Task | Command |
| :--- | :--- |
| **Run a standard Python script (`print()` output)** | `python3 filename.py` |
| **Run all `pytest` tests (headless)** | `python3 -m pytest` |
| **Run a specific test file** | `python3 -m pytest test_first.py` |
| **Run tests with visible browser (`--headed`)** | `python3 -m pytest test_first.py --headed` |
| **Show `print()` output during `pytest` (`-s`)** | `python3 -m pytest -s test_first.py` |
| **Run browser in slow motion (ms)** | `python3 -m pytest test_first.py --headed --slowmo 500` |
| **Record a test with Playwright Codegen** | `python3 -m playwright codegen https://example.com` |

---

## 5. Daily Folder & File Shortcuts (`zsh`)
* **Go to your project folder:** `cd "/Users/naveenhooda/Documents/Automation learn"`
* **Create a new file:** `touch test_new.py`
* **Open current folder in VS Code:** `open -a "Visual Studio Code" .`
* **Open a specific file in VS Code:** `open -a "Visual Studio Code" test_new.py`

> **Golden Rule on macOS:** Always prefix commands with `python3` or `python3 -m` instead of typing `python`, `pip`, `pytest`, or `playwright` alone to avoid `zsh: command not found` errors.
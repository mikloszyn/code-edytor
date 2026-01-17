<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CodeMaster IDE Ultimate - Clean Edition</title>
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/codemirror.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/theme/dracula.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/theme/neo.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/addon/hint/show-hint.min.css">
    
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/codemirror.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/mode/python/python.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/mode/clike/clike.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/mode/htmlmixed/htmlmixed.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/mode/xml/xml.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/mode/javascript/javascript.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/mode/css/css.min.js"></script>
    
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/addon/edit/closebrackets.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/addon/hint/show-hint.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/codemirror/5.65.13/addon/hint/anyword-hint.min.js"></script>
    
    <script src="https://cdn.jsdelivr.net/pyodide/v0.24.1/full/pyodide.js"></script>

    <style>
        :root {
            --bg-color: #f8f9fa;
            --text-color: #212529;
            --panel-color: #ffffff;
            --accent-color: #007bff;
            --danger-color: #dc3545;
            --success-color: #28a745;
            --border-color: #dee2e6;
            --shadow: 0 4px 6px rgba(0,0,0,0.1);
            --admin-color: #8e44ad;
        }

        .theme-dark {
            --bg-color: #1e1e1e;
            --text-color: #f8f9fa;
            --panel-color: #2d2d2d;
            --accent-color: #0d6efd;
            --border-color: #444;
        }

        body, html {
            margin: 0; padding: 0; height: 100%;
            font-family: 'Segoe UI', Roboto, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            transition: background 0.3s, color 0.3s;
            overflow: hidden;
        }

        #auth-screen {
            position: fixed; inset: 0;
            background: linear-gradient(135deg, #007bff, #6610f2);
            z-index: 10000;
            display: flex; align-items: center; justify-content: center;
            transition: transform 0.5s ease-in-out;
        }

        .auth-container {
            background: white; padding: 40px; border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            width: 350px; text-align: center; color: #333;
        }

        .auth-input {
            width: 100%; padding: 12px; margin-bottom: 15px;
            border: 1px solid #ddd; border-radius: 8px;
            box-sizing: border-box; font-size: 16px;
        }

        #main-app { display: none; flex-direction: column; height: 100vh; }

        header {
            background: var(--panel-color); padding: 10px 25px;
            display: flex; justify-content: space-between; align-items: center;
            border-bottom: 1px solid var(--border-color);
            box-shadow: var(--shadow); z-index: 100;
        }

        #dashboard { flex: 1; padding: 30px; display: flex; gap: 30px; overflow-y: auto; }

        .sidebar {
            width: 300px; background: var(--panel-color); padding: 20px;
            border-radius: 15px; height: fit-content;
            border: 1px solid var(--border-color); position: sticky; top: 0;
        }

        .project-grid {
            flex: 1; display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px; align-content: flex-start;
        }

        .project-card {
            background: var(--panel-color); padding: 20px; border-radius: 12px;
            border: 1px solid var(--border-color); transition: 0.3s;
            position: relative; cursor: pointer;
        }
        .project-card:hover { transform: translateY(-5px); box-shadow: var(--shadow); }

        #editor-view { display: none; flex: 1; flex-direction: column; padding: 10px; box-sizing: border-box; }

        .editor-toolbar {
            background: var(--panel-color); padding: 10px; margin-bottom: 10px;
            border-radius: 10px; display: flex; justify-content: space-between; align-items: center;
        }

        .workspace { display: flex; flex: 1; gap: 15px; min-height: 0; }
        #code-area { flex: 1; border-radius: 10px; overflow: hidden; border: 1px solid var(--border-color); }
        .CodeMirror { height: 100% !important; font-size: 15px; }

        .output-panel {
            flex: 1; display: flex; flex-direction: column;
            background: #000; border-radius: 10px; overflow: hidden;
        }

        #console {
            flex: 1; color: #00ff00; padding: 15px;
            font-family: 'Consolas', monospace; font-size: 14px;
            overflow-y: auto; white-space: pre-wrap;
        }

        #html-preview { flex: 1; background: white; border: none; display: none; }

        .btn {
            padding: 10px 20px; border: none; border-radius: 8px;
            cursor: pointer; font-weight: 600; transition: 0.2s;
        }
        .btn-primary { background: var(--accent-color); color: white; }
        .btn-danger { background: var(--danger-color); color: white; }
        .btn-secondary { background: #6c757d; color: white; }
        .btn-admin { background: var(--admin-color); color: white; }

        #admin-badge {
            background: var(--admin-color); color: white;
            padding: 5px 12px; border-radius: 20px; font-size: 12px; display: none;
        }

        #system-alert {
            display: none; background: #fff3cd; color: #856404;
            padding: 10px; text-align: center; font-weight: bold;
        }
    </style>
</head>
<body>

<div id="system-alert">UWAGA: Edytujesz kod źródłowy systemu!</div>

<div id="auth-screen">
    <div class="auth-container">
        <h1>CodeMaster</h1>
        <div id="auth-forms">
            <input type="text" id="login-u" class="auth-input" placeholder="Nazwa użytkownika">
            <input type="password" id="login-p" class="auth-input" placeholder="Hasło">
            <button class="btn btn-primary" style="width:100%" onclick="App.handleAuth('login')">Zaloguj</button>
            <p style="margin: 15px 0 5px; font-size: 14px;">Nowy tutaj?</p>
            <button class="btn btn-secondary" style="width:100%" onclick="App.handleAuth('register')">Zarejestruj się</button>
        </div>
    </div>
</div>

<div id="main-app">
    <header>
        <div style="display:flex; align-items:center; gap:15px;">
            <h2 style="margin:0; font-weight: 800; color:var(--accent-color)">IDE</h2>
            <div id="admin-badge">ADMIN MODE</div>
            <button id="edit-system-btn" class="btn btn-admin" style="display:none" onclick="App.openSystemSource()">🛡 EDYTUJ SYSTEM</button>
        </div>
        <div class="nav-btns">
            <span id="user-display" style="margin-right:15px; align-self:center; font-weight:600;"></span>
            <button class="btn btn-secondary" onclick="App.toggleTheme()">Motyw</button>
            <button class="btn btn-danger" onclick="App.deleteAccount()">Usuń Konto</button>
            <button class="btn btn-secondary" style="background:#444" onclick="App.logout()">Wyloguj</button>
        </div>
    </header>

    <div id="dashboard">
        <div class="sidebar">
            <h3>Nowy Projekt</h3>
            <input type="text" id="new-p-name" class="auth-input" placeholder="Nazwa projektu...">
            <select id="new-p-lang" class="auth-input">
                <option value="python">Python 🐍</option>
                <option value="htmlmixed">HTML 🌐</option>
                <option value="text/x-c++src">C++ ⚙️</option>
            </select>
            <button class="btn btn-primary" style="width:100%" onclick="App.createNewProject()">Utwórz</button>
        </div>
        <div id="project-list" class="project-grid"></div>
    </div>

    <div id="editor-view">
        <div class="editor-toolbar">
            <button class="btn btn-secondary" onclick="App.closeEditor()">← Powrót</button>
            <h4 id="editing-project-name" style="margin:0">Projekt</h4>
            <div style="display:flex; gap:10px">
                <button class="btn btn-primary" style="background:var(--success-color)" onclick="App.runCode()">Uruchom ▶</button>
                <button class="btn btn-primary" onclick="App.saveCurrentProject()">Zapisz ✅</button>
                <button class="btn btn-secondary" onclick="App.exportProject()">Pobierz</button>
            </div>
        </div>
        <div class="workspace">
            <div id="code-area">
                <textarea id="real-textarea"></textarea>
            </div>
            <div class="output-panel">
                <div style="padding:10px; background:#222; color:#aaa; font-size:12px; border-bottom:1px solid #333; display: flex; justify-content: space-between; align-items: center;">
                    <span>WYNIK / KONSOLA</span>
                    <button class="btn" style="padding: 2px 8px; font-size: 10px; background: #444; color: white;" onclick="App.clearConsole()">WYCZYŚĆ</button>
                </div>
                <div id="console">> Gotowy...</div>
                <iframe id="html-preview"></iframe>
            </div>
        </div>
    </div>
</div>

<script>
    const App = {
        users: JSON.parse(localStorage.getItem('cm_pro_users') || "{}"),
        currentUser: null,
        activeProjectIndex: null,
        editor: null,
        pyodide: null,
        isAdmin: false,
        isSystemEditing: false,

        init() {
            const customCore = localStorage.getItem('cm_custom_core');
            if (customCore && !sessionStorage.getItem('core_loaded')) {
                sessionStorage.setItem('core_loaded', 'true');
                document.open();
                document.write(customCore);
                document.close();
                return;
            }

            this.editor = CodeMirror.fromTextArea(document.getElementById("real-textarea"), {
                lineNumbers: true,
                theme: "dracula",
                autoCloseBrackets: true,
                matchBrackets: true,
                extraKeys: {"Ctrl-Space": "autocomplete"},
                indentUnit: 4,
                tabSize: 4
            });

            this.editor.on("inputRead", (cm, change) => {
                if (change.text[0].match(/[a-z]/i)) cm.showHint({ completeSingle: false });
            });
        },

        handleAuth(type) {
            const u = document.getElementById('login-u').value.trim();
            const p = document.getElementById('login-p').value;

            if(u === "admin 1324" && p === "186 Wox65") {
                this.isAdmin = true;
                this.currentUser = "Administrator";
                if(!this.users[this.currentUser]) this.users[this.currentUser] = { pass: p, projects: [] };
                this.onLoginSuccess();
                return;
            }

            if(type === 'register') {
                if(this.users[u]) return alert("Użytkownik istnieje!");
                this.users[u] = { pass: p, projects: [] };
                this.saveToStorage();
                alert("Zarejestrowano!");
            } else {
                if(this.users[u] && this.users[u].pass === p) {
                    this.currentUser = u;
                    this.onLoginSuccess();
                } else alert("Błąd logowania!");
            }
        },

        onLoginSuccess() {
            document.getElementById('auth-screen').style.transform = 'translateY(-100%)';
            document.getElementById('main-app').style.display = 'flex';
            document.getElementById('user-display').innerText = this.currentUser;
            if(this.isAdmin) {
                document.getElementById('admin-badge').style.display = 'block';
                document.getElementById('edit-system-btn').style.display = 'block';
            }
            this.renderProjects();
        },

        renderProjects() {
            const list = document.getElementById('project-list');
            list.innerHTML = "";
            this.users[this.currentUser].projects.forEach((p, i) => {
                const card = document.createElement('div');
                card.className = "project-card";
                card.innerHTML = `<h3>${p.name}</h3><span class="lang-tag">${p.lang}</span>
                    <div style="margin-top:20px; display:flex; gap:10px;">
                        <button class="btn btn-primary" style="flex:1" onclick="App.openProject(${i})">Otwórz</button>
                        <button class="btn btn-danger" onclick="event.stopPropagation(); App.deleteProject(${i})">🗑</button>
                    </div>`;
                card.onclick = () => this.openProject(i);
                list.appendChild(card);
            });
        },

        openProject(i) {
            this.activeProjectIndex = i;
            this.isSystemEditing = false;
            const p = this.users[this.currentUser].projects[i];
            document.getElementById('system-alert').style.display = 'none';
            this.setupEditorUI(p.name, p.lang, p.code);
        },

        openSystemSource() {
            if(!this.isAdmin) return;
            this.isSystemEditing = true;
            this.activeProjectIndex = null;
            const sourceCode = document.documentElement.outerHTML;
            document.getElementById('system-alert').style.display = 'block';
            this.setupEditorUI("SYSTEM_CORE_EDITOR", "htmlmixed", sourceCode);
        },

        setupEditorUI(name, lang, code) {
            document.getElementById('dashboard').style.display = 'none';
            document.getElementById('editor-view').style.display = 'flex';
            document.getElementById('editing-project-name').innerText = name;
            
            const isHTML = lang === "htmlmixed";
            document.getElementById('console').style.display = isHTML ? "none" : "block";
            document.getElementById('html-preview').style.display = isHTML ? "block" : "none";

            this.editor.setOption("mode", lang);
            this.editor.setValue(code);
            setTimeout(() => this.editor.refresh(), 50);
            if(isHTML) this.updateHTMLPreview();
        },

        clearConsole() {
            document.getElementById('console').innerText = "> ";
        },

        async runCode() {
            if(this.isSystemEditing) return;
            
            this.clearConsole(); // AUTOMATYCZNE CZYSZCZENIE PRZED URUCHOMIENIEM
            
            const p = this.users[this.currentUser].projects[this.activeProjectIndex];
            const code = this.editor.getValue();
            const consoleEl = document.getElementById('console');

            if(p.lang === "python") {
                consoleEl.innerText = "> Ładowanie Python...";
                try {
                    if(!this.pyodide) this.pyodide = await loadPyodide();
                    await this.pyodide.runPythonAsync("import sys, io\nsys.stdout = io.StringIO()");
                    await this.pyodide.runPythonAsync(code);
                    consoleEl.innerText = this.pyodide.runPython("sys.stdout.getvalue()") || "> Program zakończony pomyślnie.";
                } catch(err) { consoleEl.innerText = "> BŁĄD:\n" + err; }
            } else if(p.lang === "htmlmixed") {
                this.updateHTMLPreview();
            }
        },

        updateHTMLPreview() {
            const frame = document.getElementById('html-preview');
            const doc = frame.contentDocument || frame.contentWindow.document;
            doc.open(); doc.write(this.editor.getValue()); doc.close();
        },

        saveCurrentProject() {
            const code = this.editor.getValue();
            if(this.isSystemEditing) {
                if(confirm("ZAPISAĆ ZMIANY W SYSTEMIE?")) {
                    localStorage.setItem('cm_custom_core', code);
                    sessionStorage.removeItem('core_loaded');
                    window.location.reload();
                }
                return;
            }
            if(this.activeProjectIndex === null) return;
            this.users[this.currentUser].projects[this.activeProjectIndex].code = code;
            this.saveToStorage();
            alert("Zapisano.");
        },

        createNewProject() {
            const name = document.getElementById('new-p-name').value || "Nowy";
            const lang = document.getElementById('new-p-lang').value;
            this.users[this.currentUser].projects.push({
                name, lang, code: this.getDefaultCode(lang)
            });
            this.saveToStorage(); this.renderProjects();
        },

        getDefaultCode(l) {
            if(l === "python") return "print('Witaj świecie!')";
            if(l === "htmlmixed") return "<h1>Witaj</h1>";
            return "";
        },

        logout() { window.location.replace(window.location.href); },
        
        deleteAccount() {
            if(confirm("Usunąć konto?")) {
                delete this.users[this.currentUser];
                this.saveToStorage();
                this.logout();
            }
        },

        saveToStorage() { localStorage.setItem('cm_pro_users', JSON.stringify(this.users)); },
        toggleTheme() {
            document.body.classList.toggle('theme-dark');
            this.editor.setOption("theme", document.body.classList.contains('theme-dark') ? "dracula" : "neo");
        },
        closeEditor() {
            document.getElementById('editor-view').style.display = 'none';
            document.getElementById('dashboard').style.display = 'flex';
            this.isSystemEditing = false;
            this.renderProjects();
        },

        deleteProject(i) {
            if(confirm("Usunąć projekt?")) {
                this.users[this.currentUser].projects.splice(i, 1);
                this.saveToStorage(); this.renderProjects();
            }
        },

        exportProject() {
            const blob = new Blob([this.editor.getValue()], {type: "text/plain"});
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = "kod.txt"; a.click();
        }
    };

    window.onload = () => App.init();
</script>
</body>
</html>

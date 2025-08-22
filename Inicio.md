# **Arquitetura do Desktop App (Electron)**

O aplicativo desktop do **Chronos** é construído usando **Electron**.  
O Electron permite criar aplicativos de desktop multiplataforma (Windows, macOS, Linux) usando tecnologias web padrão: **HTML, CSS e JavaScript**.

Essencialmente, um aplicativo Electron possui dois tipos de processos que trabalham juntos:  
o **Processo Principal (Main Process)** e o **Processo de Renderização (Renderer Process)**.

---

## **1. O Processo Principal (Main Process)**

O Processo Principal é o ponto de entrada e a espinha dorsal do aplicativo.  
Ele é um ambiente **Node.js completo**, o que significa que tem acesso a todas as APIs do Node.js, como manipulação de arquivos, redes e, neste projeto, a comunicação com a porta serial.

No nosso projeto, o **Processo Principal** é o arquivo **`electron.js`**.

### Principais responsabilidades:
- **Gerenciar o Ciclo de Vida do Aplicativo:**  
  Controla eventos como inicialização, fechamento de janelas e encerramento do app (`app.on('ready', ...)`, `app.on('window-all-closed', ...)`).
- **Criar e Gerenciar Janelas:**  
  Utiliza o módulo **BrowserWindow** para criar as janelas onde a interface do usuário será exibida.
- **Executar Tarefas de Backend:**  
  Por ter acesso total ao Node.js, lida com operações que a interface gráfica não pode ou não deve fazer por questões de segurança.  
  No Chronos, isso inclui:
  - Inicializar o servidor Express (`startServer()`).
  - Listar as portas seriais disponíveis (`SerialPort.list()`).
  - Conectar-se a uma porta serial e receber dados do hardware (`new SerialPort(...)`).
- **Comunicação:**  
  Ele ouve e responde a mensagens vindas da interface através do módulo **ipcMain**.

---

## **2. O Processo de Renderização (Renderer Process)**

Cada janela criada pelo Processo Principal executa seu próprio **Processo de Renderização**.  
Este processo é, basicamente, um navegador **Chromium**, responsável por renderizar a interface do usuário (o frontend em React, carregado a partir de `front/dist/index.html`).

⚠️ **Segurança:**  
Por ser um ambiente de navegador, ele **não tem acesso direto às APIs do Node.js** por padrão.  
No projeto, isso é garantido pelas configurações:  
- `nodeIntegration: false`  
- `contextIsolation: true`

---

## **3. A Ponte Segura: O Script de Pré-carregamento (Preload Script)**

Se o Processo de Renderização não pode acessar o Node.js diretamente, como ele pede para listar as portas seriais?  
➡️ A resposta é o **Preload Script**.

O **`preload.js`** é um script especial definido em **webPreferences** da janela.  
Ele roda em um contexto privilegiado com acesso tanto ao **DOM** quanto a um subconjunto das APIs do Node.js e do Electron (ex: `ipcRenderer`).

### Função:
Atuar como uma **ponte segura** entre a interface (**Renderer**) e o backend (**Main**) usando a API `contextBridge`.

No projeto, o `preload.js` expõe um objeto global `window.serialAPI` para o frontend, com funções que a interface pode chamar:

- `serialAPI.listPorts()`: Pede a lista de portas.  
- `serialAPI.connect(path)`: Pede para conectar a uma porta.  
- `serialAPI.onData(callback)`: Registra uma função para ser chamada quando dados chegarem da porta serial.  

---

## **4. Comunicação Inter-Processos (IPC) na Prática**

Exemplo de fluxo quando o usuário clica em um botão para listar as portas seriais:

1. **Renderer (Frontend):**  
   O React chama `window.serialAPI.listPorts()` exposto pelo preload.
2. **Preload (preload.js):**  
   A função `listPorts` usa `ipcRenderer.invoke('serial:listPorts')` para enviar uma mensagem ao Processo Principal.
3. **Main (electron.js):**  
   O Main escuta esse canal via `ipcMain.handle('serial:listPorts', ...)`.  
   Executa `await SerialPort.list()` e retorna o resultado.
4. **Retorno:**  
   O resultado viaja de volta para o preload, que o repassa ao frontend.
5. **Finalização:**  
   O frontend exibe a lista de portas ao usuário.

📡 Da mesma forma, quando o **Main** recebe dados da porta serial (`port.on('data', ...)`), ele envia para a interface com:  
`win.webContents.send('serial:data', ...)`.  

O **preload.js** ouve com `ipcRenderer.on('serial:data', ...)` e executa o callback registrado no frontend.

---

## **5. Empacotamento e Distribuição**

Para transformar o projeto em um aplicativo instalável (`.exe`, `.dmg`, `.deb`), utilizamos o **Electron Forge**.  

As configurações no **`package.json`** (`"package"`, `"make"`) automatizam:  
- Compilar o frontend  
- Agrupar todo o código em um executável  
- Criar instaladores para diferentes sistemas operacionais  

---
# 🐚 Shell SO

Um interpretador de comandos (*Shell*) estilo Unix desenvolvido em **Zig** como projeto prático da disciplina de **Sistemas Operacionais (SO)**. O objetivo do projeto é explorar na prática o funcionamento interno de um sistema operacional, incluindo criação e gerenciamento de processos, chamadas de sistema (*syscalls*), manipulação de descritores de arquivos e comunicação entre processos.

---

## 📋 Índice

- [Funcionalidades](#-funcionalidades)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Pré-requisitos](#-pré-requisitos)
- [Como Compilar e Executar](#-como-compilar-e-executar)
- [Exemplos de Uso](#-exemplos-de-uso)
- [Conceitos de SO Aplicados](#-conceitos-de-so-aplicados)
- [Autores](#-autores)

---

## ✨ Funcionalidades

> **Nota:** Ajuste os itens abaixo conforme os recursos específicos implementados no seu `src/main.zig`.

- **Loop Interativo (REPL):** Leitura, análise léxica/sintática (*parsing*) e execução contínua de linhas de comando com exibição de *prompt* personalizado.
- **Execução de Programas Externos:** Busca e execução de binários do sistema (como `ls`, `grep`, `cat`, `ps`, etc.) utilizando a variável de ambiente `PATH` ou caminhos relativos/absolutos.
- **Comandos Internos (*Built-ins*):**
  - `cd <diretório>`: Altera o diretório de trabalho atual do processo do shell.
  - `pwd`: Exibe o caminho completo do diretório atual.
  - `echo <texto>`: Imprime mensagens ou variáveis de ambiente na saída padrão.
  - `help`: Exibe a lista de comandos suportados.
  - `exit [código]`: Encerra a sessão do shell de forma limpa.
- **Redirecionamento de Entrada e Saída (I/O):**
  - `comando > arquivo`: Redireciona a saída padrão (`stdout`) sobrescrevendo o arquivo.
  - `comando >> arquivo`: Redireciona a saída padrão (`stdout`) anexando ao final do arquivo.
  - `comando < arquivo`: Redireciona a entrada padrão (`stdin`) a partir de um arquivo.
- **Pipes (`|`):** Encadeamento de múltiplos comandos, conectando a saída padrão de um processo à entrada padrão do próximo.
- **Execução em Segundo Plano (`&`):** Permite rodar processos em *background* sem bloquear o prompt principal do shell.

---

## 📁 Estrutura do Projeto

```text
shell-so/
├── src/
│   ├── main.zig        # Ponto de entrada, loop principal (REPL), parser e controle de processos
│   └── root.zig        # Módulo raiz da biblioteca e funções auxiliares
├── build.zig           # Script de build e configuração de testes do Zig
├── build.zig.zon       # Manifesto do projeto e gerenciamento de dependências
└── .gitignore          # Arquivos e diretórios ignorados pelo controle de versão (zig-out, .zig-cache)
```

---

## ⚙️ Pré-requisitos

Para compilar e executar este projeto, você precisará de:

- **Sistema Operacional compatível com POSIX:** Linux, macOS ou Windows via **WSL** (Windows Subsystem for Linux).
- **Compilador Zig:** Versão `0.13.0` ou superior (verifique a versão exata em `build.zig.zon`).

Para verificar se o Zig está instalado corretamente:

```bash
zig version
```

---

## 🚀 Como Compilar e Executar

1. **Clone o repositório** (ou extraia os arquivos do projeto):
   ```bash
   git clone https://github.com/LiR4/shell-so.git
   cd shell-so
   ```

2. **Compile o projeto:**
   ```bash
   zig build
   ```
   O executável será gerado em `zig-out/bin/`.

3. **Execute o Shell diretamente via Zig:**
   ```bash
   zig build run
   ```
   Ou execute o binário compilado diretamente:
   ```bash
   ./zig-out/bin/shell-so
   ```

4. **Execute os testes unitários (se aplicável):**
   ```bash
   zig build test
   ```

---

## 💻 Exemplos de Uso

Após iniciar o shell, você pode executar comandos normalmente como em um terminal Unix:

```bash
# Navegação e listagem de arquivos
shell-so> pwd
/home/usuario/shell-so
shell-so> ls -la

# Uso de Pipes (|) para filtrar resultados
shell-so> ls -l | grep .zig

# Redirecionamento de saída e leitura de entrada
shell-so> echo "Teste de Sistemas Operacionais" > notas.txt
shell-so> cat < notas.txt
Teste de Sistemas Operacionais

# Execução em segundo plano (background)
shell-so> sleep 5 &

# Encerrando o shell
shell-so> exit
```

---

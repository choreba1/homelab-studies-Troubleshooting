# RDP Ubuntu + Windows — Troubleshooting Completo

## 📋 Índice
- [Ambiente do Lab](#ambiente-do-lab)
- [Problema Original](#problema-original)
- [Entendendo o Problema](#entendendo-o-problema)
- [Protocolos para GUI Remota](#protocolos-para-gui-remota)
- [Configurando o RDP](#configurando-o-rdp)
- [Diagnóstico da Tela Preta](#diagnóstico-da-tela-preta)
- [Solução — Instalando o XFCE](#solução--instalando-o-xfce)
- [Erro do dbus-launch](#erro-do-dbus-launch)
- [Resultado Final](#resultado-final)
- [Comandos Utilizados](#comandos-utilizados)
- [Aprendizados](#aprendizados)

---

## Ambiente do Lab

- **VM 1:** Windows 10
- **VM 2:** Ubuntu (servidor gráfico)
- **Conexão:** SSH e RDP entre as VMs
- **Objetivo:** Acessar a interface gráfica do Ubuntu a partir do Windows

---

## Problema Original

Ao tentar executar o Tor Browser via SSH com o comando:

```bash
./start-tor-browser.desktop
```

O terminal mostrava que o programa estava em "launching" mas ele nunca abria visualmente no Ubuntu.

**Causa:** SSH é um protocolo de texto. Ele não redireciona interface gráfica por padrão. Programas gráficos precisam de um "display" para saber onde desenhar a janela — e o SSH puro não fornece isso.

---

## Entendendo o Problema

O SSH sozinho não transmite imagens ou janelas, apenas texto. Para abrir programas com interface gráfica remotamente, é necessário um protocolo específico para isso.

### Opções de protocolo para GUI remota

| Protocolo | Facilidade | Performance | Ideal para |
|-----------|-----------|-------------|------------|
| RDP | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Windows → Ubuntu |
| VNC | ⭐⭐⭐⭐ | ⭐⭐⭐ | Multiplataforma simples |
| SPICE | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | VMs (KVM/QEMU) |
| NoMachine | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Uso geral, melhor UX |
| SSH + X11 | ⭐⭐ | ⭐⭐ | App isolado sem desktop |

**Escolha:** RDP por ser nativo no Windows e fácil de configurar.

---

## Configurando o RDP

### 1. Instalando o xrdp no Ubuntu

```bash
sudo apt install xrdp
sudo systemctl enable xrdp
```

**O que faz:**
- `sudo apt install xrdp` → instala o servidor RDP para Linux
- `systemctl enable xrdp` → faz o xrdp iniciar automaticamente no boot

### 2. Verificando se o serviço está rodando

```bash
sudo systemctl status xrdp
```

Resultado esperado: **active (running)**

### 3. Verificando se a porta 3389 está aberta

```bash
ss -tlnp | grep 3389
```

**Explicação do comando:**
- `ss` → mostra conexões e portas abertas
- `-t` → só conexões TCP
- `-l` → só portas escutando
- `-n` → mostra números de porta
- `-p` → mostra qual processo usa cada porta
- `| grep 3389` → filtra só a linha da porta do RDP

### 4. Liberando a porta no firewall

```bash
sudo ufw allow 3389
sudo ufw reload
```

### 5. Testando a porta pelo Windows (PowerShell)

```powershell
Test-NetConnection -ComputerName IP_DO_UBUNTU -Port 3389
```

Resultado esperado: `TcpTestSucceeded: True`

### 6. Conectando via mstsc

`Win + R` → `mstsc` → digita o IP do Ubuntu → Conectar

> <img width="1025" height="770" alt="Captura de tela 2026-05-13 220836" src="https://github.com/user-attachments/assets/e8c5a5b2-ab1d-4698-a5e1-93cd3a1c8d00" />

---

## Diagnóstico da Tela Preta

Após conectar, a tela ficou completamente preta:

> <img width="1038" height="766" alt="Captura de tela 2026-05-13 232927" src="https://github.com/user-attachments/assets/2f53ec71-de1a-46d1-9dd9-1052773f656e" />

Para investigar, fui analisado o log em tempo real:
```bash
sudo tail -f /var/log/xrdp-sesman.log
```

**O que o `tail -f` faz:**
- `tail` → mostra o final de um arquivo
- `-f` → fica monitorando em tempo real (follow)
- `/var/log/` → pasta onde o Linux guarda todos os logs do sistema

### Log com o erro encontrado

> <img width="1199" height="645" alt="image" src="https://github.com/user-attachments/assets/71ea62b2-c716-446c-93b9-1927ff148d4b" />


### Linha crítica do log

```
[WARN] Window manager (pid 4725, display 10) exited with non-zero exit code 1 and signal 0.
This could indicate a window manager config problem
[WARN] Window manager (pid 4725, display 10) exited quickly (0 secs).
This could indicate a window manager config problem
```

**O que isso significa:**

| Termo | Significado |
|---|---|
| `Window manager` | Programa que gerencia as janelas na tela |
| `exit code 1` | Saiu com erro (0 = sucesso, qualquer outro = falha) |
| `exited quickly (0 secs)` | Fechou instantaneamente, nem chegou a rodar |

**Fluxo do problema:**
```
xrdp conecta ✅
sessão cria   ✅
tenta iniciar o window manager ❌ → fecha na hora
tela fica preta porque não tem nada para desenhar
sessão encerra
```

### Causa raiz — Wayland vs X11

O Ubuntu usa **Wayland** por padrão, e o xrdp não é compatível com ele.

| Componente | Analogia | Exemplo |
|---|---|---|
| X11 | A fundação da casa | Sistema base que permite gráficos |
| Window Manager | As paredes e estrutura | Gerencia onde as janelas ficam |
| Desktop Environment | A decoração e móveis | O que você vê e usa no dia a dia |

### Desativando o Wayland

```bash
sudo nano /etc/gdm3/custom.conf
```

Remover o `#` da linha:
```
WaylandEnable=false
```

Salvar: `Ctrl+O → Enter → Ctrl+X`

```bash
sudo systemctl restart gdm3
```

### Verificando o tipo de sessão

```bash
echo $XDG_SESSION_TYPE
```

- Retorna `x11` → ✅ compatível com xrdp
- Retorna `wayland` → ❌ ainda precisa da correção

---

## Solução — Instalando o XFCE

O GNOME (ambiente padrão do Ubuntu) é pesado e tem problemas com sessões remotas via xrdp. O **XFCE** é leve e compatível.

### 1. Instalando o XFCE

```bash
sudo apt install xfce4 xfce4-goodies -y
```

> <img width="1184" height="494" alt="Captura de tela 2026-05-13 222021" src="https://github.com/user-attachments/assets/e7f185af-dc4e-4f1e-9ecd-98aaebcffa28" />

### 2. Configurando o .xsession

```bash
echo "startxfce4" > ~/.xsession
chmod +x ~/.xsession
```

**O que faz:**
- `.xsession` → arquivo que diz ao xrdp qual ambiente gráfico iniciar
- `>` → redireciona a saída para dentro do arquivo
- `chmod +x` → dá permissão de execução ao arquivo

### 3. Editando o startwm.sh

```bash
sudo nano /etc/xrdp/startwm.sh
```

Adicionar antes das linhas `test -x`:

```bash
unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR
```

**O que faz:**
- `unset` → remove variáveis de ambiente que conflitam com a sessão remota
- `DBUS_SESSION_BUS_ADDRESS` e `XDG_RUNTIME_DIR` → variáveis que o sistema local já define, e que causam conflito numa sessão RDP

> <img width="1213" height="724" alt="Captura de tela 2026-05-13 223200" src="https://github.com/user-attachments/assets/8e44a6ff-edd1-4817-888d-240f6dd68e0b" />


### 4. Reiniciando o xrdp

```bash
sudo systemctl restart xrdp
```

---

## Erro do dbus-launch

Após a primeira tentativa com XFCE, apareceu um novo erro:

> **"Não foi possível se comunicar com o servidor de configurações. Falha ao executar processo filho 'dbus-launch' (Arquivo ou diretório inexistente)"**

> <img width="968" height="737" alt="Captura de tela 2026-05-13 223805" src="https://github.com/user-attachments/assets/ad966ab2-78c5-4a3b-86bb-fb860536c54f" />

### Diagnóstico

```bash
which dbus-launch
```

**O que o `which` faz:** mostra onde um programa está instalado no sistema. Se não retornar nada, o programa não está instalado.

**Resultado:** retornou vazio → `dbus-launch` não estava instalado.

### Solução

```bash
sudo apt install dbus-x11
```

```bash
sudo systemctl restart xrdp
```

---

## Resultado Final

Após instalar o `dbus-x11`, a conexão RDP funcionou completamente, abrindo o desktop do Ubuntu no Windows via Remote Desktop.

> <img width="1013" height="764" alt="Captura de tela 2026-05-13 224608" src="https://github.com/user-attachments/assets/08a04675-1b76-4935-99df-3835f3a21956" />



> <img width="1435" height="844" alt="Captura de tela 2026-05-13 235338" src="https://github.com/user-attachments/assets/45b5c4e7-563c-498f-b7b0-6291c6786c23" />



---

## Comandos Utilizados

```bash
# Instalar e habilitar o xrdp
sudo apt install xrdp
sudo systemctl enable xrdp
sudo systemctl start xrdp

# Verificar status do serviço
sudo systemctl status xrdp

# Verificar porta aberta
ss -tlnp | grep 3389

# Liberar firewall
sudo ufw allow 3389
sudo ufw reload

# Descobrir IP do Ubuntu
ip a

# Desativar Wayland
sudo nano /etc/gdm3/custom.conf  # WaylandEnable=false
sudo systemctl restart gdm3

# Verificar tipo de sessão gráfica
echo $XDG_SESSION_TYPE

# Instalar XFCE
sudo apt install xfce4 xfce4-goodies -y
sudo apt install dbus-x11

# Configurar sessão para XFCE
echo "startxfce4" > ~/.xsession
chmod +x ~/.xsession

# Editar startwm.sh
sudo nano /etc/xrdp/startwm.sh

# Reiniciar xrdp
sudo systemctl restart xrdp

# Monitorar logs em tempo real
sudo tail -f /var/log/xrdp-sesman.log

# Verificar se um programa está instalado
which dbus-launch
```

---

## Aprendizados

- **SSH é só texto** — não transmite interface gráfica por padrão
- **RDP** é o protocolo mais fácil para acessar GUI do Ubuntu pelo Windows
- **Wayland não é compatível com xrdp** — é necessário usar X11
- **Logs ficam em `/var/log/`** — sempre o primeiro lugar para investigar erros
- **`which <programa>`** verifica se um programa está instalado no sistema
- **Exit code 0** = sucesso, qualquer outro número = erro
- **XFCE** é mais leve e compatível com sessões remotas que o GNOME
- **`tail -f`** monitora logs em tempo real durante troubleshooting
- **`ss -tlnp`** mostra portas abertas e quais processos as usam
- **`ufw`** é o firewall do Ubuntu — portas precisam ser liberadas explicitamente

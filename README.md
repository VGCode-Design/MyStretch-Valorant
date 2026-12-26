
<p align="center">
  <img
    src="assets/banner-jett.webp"
    alt="MyStretch - Valorant by VG.DEV"
    width="100%"
  />
</p>


# MyStretch - Valorant

Launcher local para aplicar **True Stretch** no VALORANT em monitores únicos ou duplos, com abertura animada, visual em vidro líquido escuro (`Acrylic` / `Mica` / `Sólido`) e restauração automática de resolução, ordem dos monitores e drivers ao fechar o jogo.

**Desenvolvido por `VG.DEV`**

> Distribuição oficial somente em binário compilado na aba **Releases**. Todos os direitos reservados — consulte o arquivo `LICENSE`.

## Configuração necessária no VALORANT
1. Abra **Configurações → Vídeo → Geral**.
2. Defina **Modo de exibição** como **Tela cheia em janela** (*Windowed Fullscreen*).
3. Defina **Método de proporção** como **Preencher** (*Fill*).

## Suporte a GPUs
| GPU | Resolução customizada (`Criar +`) | Escala "Tela inteira" |
| :--- | :--- | :--- |
| **NVIDIA** | Automática via NVAPI | Automática via NVAPI + Windows CCD |
| **Intel** | Automática via IGCL (`ControlLib.dll`) | Automática via IGCL + Windows CCD |
| **AMD** | Manual (Adrenalin ou CRU) | Via Windows CCD (pode exigir *Escala de GPU → Painel completo* no Adrenalin) |
| **AMD** — Resolução customizada (Criar +): | Via ADL (atiadlxx.dll), | com fallback manual (Adrenalin/CRU)|
| **AMD** — Escala "Tela inteira": | Automática via ADL (Painel completo) | + Windows CCD |

### Usando em placa AMD (v1.0.1)
A criação automática de resoluções customizadas em AMD ainda não está integrada. Antes de jogar:
1. No **AMD Software: Adrenalin Edition**, vá em **Jogos → Tela** e ative **Escala de GPU** com modo **Painel completo**.
2. Em **Resoluções personalizadas**, adicione o preset desejado (ex.: `1440×1080` na taxa do monitor) — ou use o **CRU** caso a opção não apareça.
3. Abra o **MyStretch - Valorant** e clique em **Atualizar** na aba **TELAS**.

## Como baixar e usar
1. Baixe `mystretch.exe` na aba **Releases**.
   * *(Opcional)* Confira no PowerShell se o arquivo é o original da `VG.DEV`, comparando com o hash publicado nas notas da Release:
     ```powershell
     Get-FileHash .\mystretch.exe -Algorithm SHA256
     ```
   * *SmartScreen / Defender:* por ser um executável sem assinatura digital paga e que interage com `pnputil` e janelas do sistema, o Windows pode exibir aviso na primeira execução (**Mais informações → Executar assim mesmo**).
2. Ao abrir, o app pede permissão de Administrador uma única vez para desativar/reativar o driver do monitor sem popups UAC durante o uso.
   * *Notebook + monitor externo:* deixe **Só a tela selecionada** marcada na aba **TELAS** para evitar travar o controle de brilho da tela interna.
   * *Discord / Push-to-Talk / Overlay:* como o jogo herda elevação ao abrir pelo launcher, programas de voz e overlays podem precisar rodar como Administrador para responder dentro da partida.
3. Na aba **JOGAR**, selecione a tela alvo, escolha o preset (ex.: `CLASSIC 4:3` `1440×1080`) e clique em **PLAY STRETCHED**.

### Abas do launcher
* **JOGAR:** preview tático interativo (`16:9` vs. esticado e corte lateral de FOV), presets com miniatura de proporção, `Custom`, chips rápidos (`Mover HDMI`, `Auto no mapa`, `Driver no Play`) e ações (`Testar na tela`, `Forçar escala`, `Restaurar tudo`).
* **TELAS:** mapa físico da ordem dos monitores, leitura de escala do Windows/NVIDIA, botões `Salvar layout` / `Atualizar` e controle manual/automático dos drivers do monitor.
* **CONFIG:** modo de vidro (`ACRYLIC` / `MICA` / `SÓLIDO`), opacidade do vidro, automações, caminho do Riot Client e atalhos globais.

### Atalhos globais
* **`Ctrl + Alt + S`** — alternar entre modo esticado e nativo durante a partida.
* **`Ctrl + Alt + R`** — restaurar resolução, escala e ordem dos monitores.

### Arquivos locais
Gravados em `%LOCALAPPDATA%\MyStretch\`:
* `settings.txt` — preferências do launcher e aparência.
* `layout_backup.txt` — backup da ordem e resolução das telas.
* `launch_path.txt` — caminho salvo do Riot Client / `VALORANT.exe`.
* `mystretch.log` — log de diagnóstico (botão **Abrir log** no rodapé).

## Opcional: abrir como Admin sem popup UAC
No PowerShell como Administrador (ajuste `$exe` para a pasta onde você salvou o arquivo):
```powershell
$exe = "C:\MyStretch\mystretch.exe"
$dir = Split-Path $exe$user = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name

$action = New-ScheduledTaskAction -Execute$exe -WorkingDirectory $dir$principal = New-ScheduledTaskPrincipal -UserId $user -LogonType Interactive -RunLevel Highest$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit ([TimeSpan]::Zero) -MultipleInstances IgnoreNew

Register-ScheduledTask -TaskName "MyStretch" -Action $action -Principal $principal -Settings$settings -Force
```
Para remover a tarefa no futuro:
```powershell
Unregister-ScheduledTask -TaskName "MyStretch" -Confirm:$false
```

---
© 2026 **VG.DEV** — Todos os direitos reservados.

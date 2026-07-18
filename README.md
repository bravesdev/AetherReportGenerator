
# ⚡ Aether Report Generator

![Version](https://img.shields.io/badge/version-27.7.0-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6.svg)
![Framework](https://img.shields.io/badge/.NET-Windows%20Forms-512BD4.svg)
![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)

O **Aether Report Generator** é uma aplicação desktop corporativa de alta performance desenvolvida em **.NET (Windows Forms)** para a automação, emissão e diagnóstico de relatórios técnicos. O sistema combina uma interface moderna e responsiva com visualização de documentos em tempo real, validação de hardware e controle robusto de licenciamento local.

---

##  Principais Funcionalidades

*  **Autenticação e Licenciamento Restrito:** Sistema de login com validação de código de segurança (OTP) enviado via e-mail, exclusivo para o domínio corporativo `@suaorganizcao.com`. Geração automática de licença local (`ident.lic`).
*  **Live Preview em Tempo Real:** Integração nativa com **Microsoft WebView2** para pré-visualização instantânea do relatório enquanto os dados são preenchidos pelo operador.
*  **Diagnóstico de Hardware e Laudos:** Módulo dedicado para registro de testes de componentes técnicos (CPU, RAM, HD/SSD — status de *OK* ou *Falha*), alimentação, voltagem, números de série e parecer técnico.
* **Gestão de Mídias e Assinaturas:** Suporte para anexo de múltiplas fotos de evidência técnica, inserção automática de logo corporativa e assinatura digital diretamente no documento.
*  **Exportação Avançada:** Geração de relatórios formatados utilizando as bibliotecas **DocX** e **Microsoft Word Interop**, garantindo compatibilidade e layout profissional.
* **Atualizações Automáticas:** Sistema de checagem e atualização de versão em segundo plano de forma silenciosa para não interromper a usabilidade do operador.
*  **Controle de Instância Única:** Proteção via *Mutex* nativo do Windows, impedindo a execução duplicada do software na mesma máquina.

---

##  Tecnologias e Dependências

O projeto utiliza as seguintes bibliotecas e frameworks para entregar sua experiência e funcionalidades:

| Componente / Pacote | Versão | Finalidade |
| :--- | :--- | :--- |
| **.NET Framework / Core** | WinForms | Base estrutural da aplicação desktop Windows. |
| **Guna.UI2.WinForms** | `2.0.4.8` | Componentes visuais modernos (cards, botões estilizados, bordas arredondadas). |
| **Microsoft.Web.WebView2** | `1.0.4078.44` | Motor Chromium embarcado para a renderização do Live Preview. |
| **DocX / Xceed.Words.NET** | `5.2.0` | Manipulação e criação rápida de documentos sem depender exclusivamente do Office. |
| **Microsoft.Office.Interop.Word** | `15.0.4797.1004` | Integração profunda com o Microsoft Word para exportação e formatação nativa. |
| **Newtonsoft.Json** | `13.0.4` | Leitura e processamento de dados e metadados estruturados via JSON. |

---

## Estrutura do Projeto

```text
Aether Report Generator/
│
├── metadados/                 # Pasta autogerada para armazenamento de logos, temporários e licenças (ident.lic)
├── Resources/                 # Arquivos de recursos e ícones (ex: certificate_2_excl-0.ico)
│
├── Home.cs                    # Tela principal: Controle de laudos, Live Preview (WebView2), anexos e exportação
├── Home.Designer.cs           # Interface visual da tela principal (Guna UI2 Components)
├── Login.cs                   # Módulo de segurança: Disparo de e-mail SMTP, validação OTP e verificação de domínio
├── Login.Designer.cs          # Interface visual da tela de autenticação
├── Program.cs                 # Ponto de entrada: Gerenciamento de Mutex (Instância Única) e roteamento de licença
├── updater.cs                 # Lógica para rastreamento e download de atualizações do sistema
│
└── Aether Report Generator.csproj  # Configuração de dependências e target de compilação

```

---

## ⚙️ Pré-requisitos e Instalação

### 💻 Pré-requisitos

* Sistema Operacional: **Windows 10 ou superior** (x64 ou x86).
* [Microsoft WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) instalado na máquina do usuário.
* Visual Studio 2022 (para desenvolvimento e compilação).
* Conexão com a internet (para verificação de licença via e-mail na primeira execução e auto-update).

### 🔨 Como Executar o Projeto em Desenvolvimento

1. **Clone o repositório:**
```bash
git clone [https://github.com/SeuUsuario/Aether-Report-Generator.git](https://github.com/SeuUsuario/AetherReportGenerator.git)

```


2. **Abra a Solução:**
Abra o arquivo `Aether Report Generator.csproj` no **Visual Studio**.
3. **Restaure os Pacotes NuGet:**
No Visual Studio, clique com o botão direito no projeto e selecione `Restore NuGet Packages` (ou execute no terminal):
```bash
dotnet restore

```


4. **Compile e Execute:**
Pressione `F5` ou clique em **Start** no Visual Studio para compilar e testar a aplicação.

---

##  Fluxo de Autenticação

1. Ao abrir o aplicativo, o `Program.cs` verifica a existência do arquivo `metadados/ident.lic`.
2. Caso não exista, o painel de **Login** é acionado.
3. O usuário insere seu e-mail corporativo (obrigatório terminar com `@suaorganização.com`).
4. O sistema gera um código OTP e envia via e-mail com servidor SMTP autenticado.
5. Após a validação bem-sucedida, a licença é salva localmente e o acesso à **Home** é liberado permanentemente.

---

## Licença

Este projeto é distribuído sob a licença **GPL-3.0**. Para mais detalhes, consulte o link de licenciamento no menu da própria aplicação ou acesse [https://opensource.org/license/gpl-3.0](https://opensource.org/license/gpl-3.0).

```

```


# 📶 Gerador de QR Code para Wi-Fi

Aplicação desktop desenvolvida em Python para gerar QR Codes de redes Wi-Fi por meio de uma interface gráfica.

O programa permite informar os dados da rede, visualizar o QR Code gerado, personalizar o fundo e exportar o resultado em formato PNG e PDF.

## ✨ Funcionalidades

- Interface gráfica desenvolvida com Tkinter.
- Informar o nome da rede Wi-Fi (SSID).
- Informar a senha da rede.
- Selecionar o tipo de criptografia.
- Configurar redes ocultas ou visíveis.
- Visualizar o QR Code gerado.
- Personalizar a cor de fundo utilizando controles RGB.
- Definir um título para o PDF.
- Salvar o QR Code em PNG.
- Gerar um documento PDF personalizado.
- Limpar os campos e restaurar a interface.

## 🛠️ Tecnologias utilizadas

- Python
- Tkinter e ttk
- Pillow
- wifi-qrcode-generator
- ReportLab

## 📦 Instalação

Clone o repositório:

```bash
git clone https://github.com/joaovictorworks/projects_pequenos.git
```

Entre na pasta do projeto:

```bash
cd projects_pequenos/Gerador_QR_Code
```

Crie um ambiente virtual:

```bash
python -m venv .venv
```

No Windows, ative o ambiente:

```bash
.venv\Scripts\activate
```

Instale as dependências:

```bash
python -m pip install Pillow wifi-qrcode-generator qrcode reportlab
```

## ▶️ Como executar

Execute o arquivo principal do projeto:

```bash
python nome_do_arquivo.py
```

Substitua `nome_do_arquivo.py` pelo nome real do arquivo Python principal.

## 📁 Recursos visuais

O programa utiliza imagens auxiliares:

- `logo.png`
- `gerar.png`
- `limpar.png`
- `sair.png`

Caso essas imagens não sejam encontradas, o código utiliza imagens de fallback.

## 📄 Arquivos gerados

Ao gerar um QR Code, a aplicação cria:

- `qr.png`: imagem do QR Code.
- `output.pdf`: documento PDF personalizado.

Os arquivos são salvos no diretório de trabalho da execução.

## 🔐 Segurança

O QR Code gerado contém as informações de acesso à rede Wi-Fi, incluindo a senha quando aplicável.

Não compartilhe publicamente o QR Code ou o PDF gerado para redes privadas.

## 🎯 Objetivo do projeto

Projeto desenvolvido como prática de programação em Python, com foco em interfaces gráficas, manipulação de imagens, geração de QR Codes e criação de documentos PDF.

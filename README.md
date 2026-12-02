# ThalesConvert

Conversor web ilimitado em lote para **imagens, documentos e dados**, executado **100% localmente no navegador** (*client-side*), com interface responsiva em tons de branco e azul claro.

## Recursos Principais

- **Processamento 100% Local e Seguro:** Nenhum arquivo é enviado para servidores externos. Toda leitura, conversão e compactação acontece diretamente na memória RAM do dispositivo.
- **Upload Ilimitado em Lote:** Adicione dezenas ou centenas de arquivos por *Drag & Drop* (no computador) ou seleção múltipla (no celular).
- **Conversão de Imagens:** Suporte para `PNG`, `JPG`, `WEBP`, `BMP`, `GIF`, `SVG`, `AVIF` e `ICO` (incluindo geradores binários nativos de `.ico` e `.bmp`, ajuste de qualidade, redimensionamento proporcional e unificação em PDF único).
- **Conversão de Dados e Documentos:** Transformação entre `JSON`, `CSV`, `XLSX`, `XML`, `TXT`, `MD`, `HTML` e `PDF`.
- **Responsivo:** Adaptado automaticamente para desktop, notebook, tablet e smartphones.

## Estrutura do Projeto

```text
thalesconvert/
├── index.html
├── README.md
└── libs/
    ├── jszip.min.js
    ├── xlsx.full.min.js
    └── jspdf.umd.min.js
```

## Publicação Automática (Windows)

Execute o arquivo **`publicar_thalesconvert.bat`** incluído neste pacote para:
1. Baixar automaticamente as 3 bibliotecas locais para a pasta `libs/`.
2. Inicializar o repositório Git e preparar o commit na branch `main`.
3. Enviar os arquivos para o GitHub e ativar o GitHub Pages.

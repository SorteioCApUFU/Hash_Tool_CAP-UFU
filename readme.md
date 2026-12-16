# Hash Tool CAP/UFU

Aplicativo web em arquivo único (`hash-tool-br.html`) para geração e validação de hashes **MD5** de arquivos e **SHA-256** de textos, com interface em português brasileiro e identidade visual do **Colégio de Aplicação da Universidade Federal de Uberlândia (CAP/UFU)** voltada a processos de auditoria e integridade (como sorteios públicos).

Todo o processamento ocorre **100% localmente no navegador**, sem envio de arquivos ou textos para servidores externos.

---

## Funcionalidades

### 1. Arquivos (MD5)
- **Arrastar e soltar (`Drag and Drop`) ou seleção múltipla:** adicione um ou vários arquivos de qualquer tamanho e formato.
- **Cálculo incremental em blocos de 2 MB:** lê os arquivos em *chunks* via `FileReader` e aplica implementação própria de MD5 (RFC 1321), mantendo a interface responsiva e exibindo progresso percentual por arquivo.
- **Compatibilidade:** gera digests compatíveis com ferramentas padrão como `certutil -hashfile <arquivo> MD5` e `md5sum`.
- **Validação global e individual:** compare os hashes calculados contra um hash MD5 esperado (campo global ou por arquivo), com indicadores visuais de *Válido (Corresponde)* ou *Inválido (Divergente)*.
- **Cópia rápida e gerenciamento da lista:** copie o hash de cada item com um clique, remova arquivos individualmente ou limpe toda a lista.

### 2. Texto (SHA-256)
- **Geração em UTF-8 via Web Crypto API:** calcula o hash SHA-256 (FIPS 180-4) nativamente com `crypto.subtle.digest`, exibindo contagem de caracteres e bytes.
- **Modo em tempo real ou manual:** alterne entre cálculo automático ao digitar ou disparo manual pelo botão **Gerar Hash SHA-256**.
- **Validação de hash esperado:** compare o SHA-256 gerado com um valor de referência de 64 caracteres hexadecimais, ignorando espaços extras e diferenças de caixa.

### 3. Controles Globais e Exportação
- **Formato hexadecimal (`abc (min)` / `ABC (MAI)`):** alterna imediatamente entre letras minúsculas e maiúsculas nos hashes exibidos e exportados.
- **Tema claro e escuro:** alternância de tema com Tailwind CSS.
- **Exportação consolidada em `.ODS`:** o botão **Exportar Relatório (ODS)** na barra superior gera uma planilha OpenDocument Spreadsheet (`relatorio-hash-tool-cap-ufu-<timestamp>.ods`) compatível com LibreOffice Calc, OpenOffice e Microsoft Excel, reunindo os resultados de **Arquivos (MD5)** e **Texto (SHA-256)** em uma única tabela.

---

## Como Usar

1. Faça o download ou clone o repositório contendo `hash-tool-br.html`.
2. Abra o arquivo `hash-tool-br.html` diretamente em um navegador moderno (Google Chrome, Microsoft Edge, Firefox, Brave etc.).
3. Escolha a aba **Arquivos (MD5)** ou **Texto (SHA-256)**, informe o hash esperado (opcional) e, se desejar, clique em **Exportar Relatório (ODS)** no topo para baixar a planilha consolidada.

> **Observação:** como o projeto utiliza Tailwind CSS via CDN e fontes do Google Fonts, uma conexão com a internet deixa o visual completo; o cálculo dos hashes e a geração do arquivo `.ods` continuam funcionando localmente no navegador.

---

## Estrutura do Repositório

```text
├── hash-tool-br.html   # Aplicação completa (estrutura, estilos, lógica MD5/SHA-256 e gerador ODS)
└── README.md          # Documentação do projeto
```

---

## Tecnologias Utilizadas

- **HTML5**, **CSS3** e **Tailwind CSS** (com suporte a modo escuro)
- **JavaScript (ES6+)** com implementação incremental de **MD5 (RFC 1321)**
- **Web Crypto API** (`crypto.subtle.digest`) para **SHA-256 (FIPS 180-4)**
- **Gerador nativo de `.ods` (OASIS OpenDocument Spreadsheet)** sem dependências externas de runtime

---

## Contexto Institucional

Desenvolvido para apoio à verificação de integridade e transparência no âmbito do **Colégio de Aplicação da Universidade Federal de Uberlândia (CAP/UFU)**.

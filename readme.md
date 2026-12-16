# Hash Tool CAP/UFU — Verificação de Integridade MD5

Ferramenta web *client-side* desenvolvida para o **Colégio de Aplicação da Universidade Federal de Uberlândia (CAP/UFU)** com foco em auditoria, transparência e verificação de integridade de arquivos digitais (especialmente no contexto de **Sorteios Públicos** e publicações oficiais).

Todo o processamento criptográfico ocorre **100% localmente no navegador** do usuário — nenhum arquivo ou dado é enviado para servidores externos.

---

## Principais Funcionalidades

- **Cálculo Incremental de MD5 (RFC 1321):**
  - Implementação pura em JavaScript compatível com `certutil -hashfile <arquivo> MD5` (Windows) e `md5sum` (Linux/macOS).
  - Leitura otimizada em blocos (*chunks*) de **2 MB**, permitindo processar arquivos grandes (PDF, ZIP, ISO, planilhas, executáveis) sem travar a interface do navegador e com barra de progresso em tempo real.
- **Processamento em Lote (Drag & Drop):**
  - Suporte a múltiplos arquivos simultâneos via arrastar e soltar ou seletor de arquivos.
- **Validação de Integridade (Global e Individual):**
  - **Comparação Global:** Cole um hash MD5 esperado no campo superior para validar rapidamente contra todos os arquivos carregados.
  - **Comparação Individual:** Valide cada arquivo contra seu próprio hash MD5 específico (com prioridade sobre o campo global).
  - Indicadores visuais claros de status: **Válido (Corresponde)**, **Inválido (Divergente)** ou **Não validado**.
- **Exportação de Relatório de Auditoria (`.ods`):**
  - Geração nativa no navegador de planilhas **OpenDocument Spreadsheet (`.ods`)** contendo nome do arquivo, tamanho formatado e em bytes, algoritmo, hash calculado, hash esperado, status da validação e data/hora da emissão.
- **Personalização de Visualização:**
  - Alternância instantânea entre representação hexadecimal em **minúsculas (`abc`)** e **maiúsculas (`ABC`)**.
  - Suporte a **Tema Claro** e **Tema Escuro**.
  - Botão de cópia rápida para a área de transferência em cada resultado.

---

## Arquitetura e Tecnologias

O projeto foi concebido como uma aplicação **Single-File** (arquivo único HTML autocontido), facilitando a hospedagem estática (GitHub Pages, portais institucionais) ou a execução *offline* diretamente do sistema de arquivos.

- **HTML5 & JavaScript (ES6+):** Leitura binária via `FileReader` / `ArrayBuffer` e implementação própria das classes `IncrementalMD5` e empacotador ZIP STORE + XML para geração nativa de arquivos `.ods` sem dependências externas de backend.
- **Tailwind CSS (via CDN):** Estilização responsiva com suporte a *Dark Mode*.
- **Identidade Visual Institucional:** Cabeçalho vetorial (SVG) personalizado com os emblemas do **CAP** e da **UFU**.

---

## Como Utilizar

### Execução Local (Offline)
1. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/hash-tool-cap-ufu.git
   ```
2. Abra o arquivo `hash_tool_cap_ufu_gerador_e_validador_de_hashes.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).

### Hospedagem Estática (GitHub Pages)
Basta ativar o **GitHub Pages** nas configurações do repositório apontando para a *branch* principal (recomenda-se renomear ou criar uma cópia do arquivo HTML como `index.html` para acesso direto na raiz da URL).

---

## Compatibilidade de Verificação

Os hashes MD5 gerados por esta ferramenta seguem rigorosamente a especificação **RFC 1321** sobre os bytes brutos do arquivo e produzem resultados idênticos aos utilitários padrão de linha de comando:

- **Windows (CMD / PowerShell):**
  ```powershell
  certutil -hashfile documento.pdf MD5
  ```
- **Linux / macOS:**
  ```bash
  md5sum documento.pdf
  ```

---

## Privacidade e Segurança

- **Zero Upload:** Nenhum arquivo selecionado sai do dispositivo do usuário.
- **Auditoria Independente:** Por ser distribuído em arquivo HTML único e legível, o código-fonte pode ser inspecionado diretamente no navegador ou editor de texto por qualquer interessado ou comissão de auditoria.

---

## 👥 Equipe e Créditos

Desenvolvido para uso institucional no âmbito do **Colégio de Aplicação da Universidade Federal de Uberlândia (CAP/UFU)** — Uberlândia/MG.

* **Desenvolvimento:**

  * Edson Silva de Lima

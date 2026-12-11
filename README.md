# Romaneio de Carga – Wheaton Logística

Sistema que lê os arquivos TSV de requisição e gera o Romaneio de Carga (layout RLS125).

- Seleciona vários arquivos TSV de uma vez
- Junta itens repetidos (mesmo produto e UDM) em uma única linha
- Gera número de carga sequencial (salvo no navegador)
- Cliente fixo: LOJA WHEATON BRASIL VIDROS
- Campo PALETE com código de barras (Code 128)
- Descrição e pallet editáveis clicando na folha
- Funciona off-line e pode ser instalado como aplicativo

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `romaneio`).
2. Envie todos os arquivos desta pasta (Add file → Upload files).
3. Vá em **Settings → Pages**, em *Source* escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Após 1 a 2 minutos o site fica disponível em `https://SEU-USUARIO.github.io/romaneio/`.

## Instalar como aplicativo

- **Computador (Chrome/Edge):** abra o site e clique em **Instalar aplicativo** na página, ou no ícone de instalar na barra de endereço.
- **Android:** menu do Chrome → **Instalar app** / **Adicionar à tela inicial**.
- **iPhone:** Safari → Compartilhar → **Adicionar à Tela de Início**.

O aplicativo usa o ícone Wheaton Logística.

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | O sistema |
| `manifest.json` | Configuração do aplicativo (nome, ícone, cores) |
| `service-worker.js` | Funcionamento off-line |
| `favicon.ico`, `icons/` | Ícones |

Ao alterar o `index.html`, troque `romaneio-v1` para `romaneio-v2` no `service-worker.js` para que o aplicativo instalado receba a atualização.

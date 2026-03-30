# Guia de Publicação Online (Deploy) - SIAGEC

Este guia explica como colocar o SIAGEC online gratuitamente utilizando provedores modernos de hospedagem.

O projeto já está configurado para **Vercel** (`vercel.json`) e **Netlify** (`netlify.toml`).

---

## 🆘 Solução de Problemas: TELA BRANCA

Se após o deploy seu site ficar com a **tela branca**, verifique o arquivo `package.json`.

O erro acontece porque a configuração para criar o executável de computador (Electron) conflita com a configuração web.

1. Abra o arquivo `package.json` na raiz do projeto.
2. Procure pela linha:
   ```json
   "homepage": "./",
   ```
3. **Remova essa linha** ou mude para:
   ```json
   "homepage": "",
   ```
4. Faça o deploy novamente.

*(Nota: Se futuramente você for gerar um novo .exe para Windows, precisará colocar o `"homepage": "./"` de volta temporariamente).*

---

## 🚀 Opção 1: Vercel (Recomendado)

1.  Crie uma conta na [Vercel](https://vercel.com).
2.  Instale o **Vercel CLI** no seu computador (opcional, mas facilita) ou conecte seu **GitHub**:
    *   **Via GitHub (Mais fácil):** Envie seu código para um repositório no GitHub, vá no painel da Vercel, clique em "New Project" e importe o repositório.
3.  **Configuração da IA (Importante):**
    *   Durante a importação (ou nas configurações do projeto depois), procure a seção **Environment Variables**.
    *   Adicione uma nova variável:
        *   Nome: `API_KEY`
        *   Valor: *(Sua chave da API Gemini do Google AI Studio)*
    *   **DICA:** Se estiver usando Create React App padrão, talvez precise nomear a variável como `REACT_APP_API_KEY` e ajustar no código, mas a configuração padrão deve funcionar com a maioria dos bundlers modernos.
4.  Clique em **Deploy**.

## 📦 Opção 2: Netlify (Arrastar e Soltar)

1.  No terminal do seu projeto, execute o comando de construção:
    ```bash
    npm run build
    ```
    *(Certifique-se de ter removido o "homepage": "./" do package.json antes)*
2.  Isso criará uma pasta chamada `build`.
3.  Acesse [Netlify Drop](https://app.netlify.com/drop).
4.  Arraste a pasta `build` para a área indicada.
5.  **Configuração da IA:**
    *   Após o upload, vá em **Site settings** > **Build & deploy** > **Environment**.
    *   Clique em **Add variable**.
    *   Key: `API_KEY`
    *   Value: *(Sua chave da API Gemini)*

---

## ☁️ Pós-Instalação: Configurando o Banco de Dados

Como removemos o Google Drive, agora usamos o **JSONBin** para salvar dados na nuvem.

1.  Abra seu novo site online.
2.  Vá no menu **Configurações**.
3.  Selecione **Nuvem Simplificada**.
4.  Insira suas chaves do JSONBin (Master Key e Bin ID).
    *   *Se não tiver, crie gratuitamente em [jsonbin.io](https://jsonbin.io).*
5.  Clique em **Salvar Credenciais**.

Pronto! Seu sistema de Engenharia Clínica está online, com IA ativa e salvando dados na nuvem.
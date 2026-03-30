
# 🛠 Como Gerar o seu Executável (.exe) do SIAGEC

Para transformar este código em um programa instalável no Windows, siga estes 3 passos simples:

## 1. Instalação do Ambiente
Certifique-se de ter o [Node.js](https://nodejs.org/) instalado.
No terminal da pasta do projeto, instale as ferramentas necessárias:
```bash
npm install
```

## 2. Testar em Modo Janela (Opcional)
Se quiser ver como o app fica antes de gerar o instalador:
```bash
npm run electron:dev
```

## 3. Gerar o Instalador (.exe)
Execute o comando final de construção:
```bash
npm run electron:build
```

### Onde encontro o programa?
Após o comando terminar, uma pasta chamada `dist` será criada.
O arquivo **SIAGEC Setup 1.0.0.exe** estará lá dentro. Basta enviar esse arquivo para qualquer computador e instalar!

---
**Dica de Especialista:** Se o app abrir com tela branca após instalar, verifique se o arquivo `package.json` tem a linha `"homepage": "./"`. Eu já a configurei corretamente no código acima para evitar este erro comum.

# Órbita — pacote PWA

Este é o app completo, pronto a instalar no telemóvel ou computador — mas para o botão
"Adicionar ao ecrã principal" aparecer, o service worker e o manifest **precisam de ser
servidos a partir de um endereço https:// real**. Isso é uma regra do próprio navegador
(Chrome, Safari, etc.), não uma limitação deste app — não funciona a partir de um ficheiro
aberto localmente ou de dentro de uma conversa de chat.

A boa notícia: publicar isto é grátis e demora ~2 minutos.

## Opção mais simples — Netlify Drop
1. Aceda a **https://app.netlify.com/drop**
2. Arraste a pasta `orbita-pwa` inteira (com `index.html`, `manifest.json`, `sw.js`, `icons/`) para a página
3. Vai receber um link `https://algo-aleatorio.netlify.app`
4. Abra esse link no telemóvel → no Chrome (Android) vai aparecer "Instalar app"; no Safari (iOS) toque em **Partilhar → Adicionar ao ecrã principal**

## Alternativa — GitHub Pages
1. Crie um repositório novo no GitHub e envie o conteúdo desta pasta para a raiz
2. Em **Settings → Pages**, escolha a branch principal como fonte
3. O site fica disponível em `https://SEU-USUARIO.github.io/SEU-REPO/`
4. Abra esse link no telemóvel e instale como acima

## Estrutura do pacote
```
orbita-pwa/
├── index.html       (app completo)
├── manifest.json    (nome, ícones, cores do app instalado)
├── sw.js             (cache offline)
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-180.png  (Apple touch icon)
    └── favicon-32.png
```

## O que muda depois de instalado
- Abre em ecrã inteiro, sem barra de endereço, como um app nativo
- Funciona offline (o service worker guarda o "esqueleto" da app em cache)
- Ícone próprio no ecrã principal / gaveta de apps
- Os dados de ciclos continuam guardados por utilizador, tal como na versão web

## Sobre os dados
Os ciclos ficam guardados em `localStorage`, isto é, **dentro do navegador daquele
dispositivo**. Isso significa:
- Os dados sobrevivem a fechar o app, reiniciar o telemóvel, etc.
- Os dados **não sincronizam** entre telemóvel e computador, e se desinstalar o app ou
  limpar dados do navegador, perde-se o histórico.
- Não há servidor nenhum a ver os seus dados — tudo fica só no aparelho.

Se mais tarde quiser sincronizar entre dispositivos ou ter cópia de segurança na nuvem,
o próximo passo é ligar o app a uma base de dados (ex.: Supabase, Firebase) — é uma mudança
localizada nas funções `loadData()` e `saveData()` do `index.html`. Posso ajudar nesse passo
se for essa a direção.

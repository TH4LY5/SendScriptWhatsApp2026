# 🟢 SendScriptWhatsApp2026
### Envio do roteiro completo do Shrek pelo WhatsApp — para zoar com os amigos 🐸

> Script atualizado em 2026 com ajuda do **Claude IA** para corrigir bugs, melhorar a robustez e adicionar progresso em tempo real no console.

---

## 📖 O que é isso?

Um script JavaScript que roda direto no console do navegador (WhatsApp Web) e envia o **roteiro completo do filme Shrek** linha por linha para qualquer conversa aberta.

Perfeito para:
- 💀 Destruir o WhatsApp do seu amigo
- 😂 A brincadeira clássica de mandar o roteiro inteiro do Shrek
- 🤓 Testar automações no WhatsApp Web

---

## 🆕 O que mudou em 2026?

A versão original tinha dois problemas graves que foram corrigidos com ajuda do **Claude IA**:

### ❌ Problema 1 — Seletores desatualizados
O WhatsApp Web atualizou a interface e os atributos `data-testid="send"` e `data-icon="send"` pararam de funcionar, causando o erro:
```
Cannot read properties of null (reading 'click')
```

### ✅ Solução
Adicionados múltiplos seletores como fallback, incluindo `aria-label` em português e inglês, que são mais estáveis entre atualizações:
```js
const sendBtn = main.querySelector(`[data-testid="send"]`)
  || main.querySelector(`[data-icon="send"]`)
  || main.querySelector(`button[aria-label="Enviar"]`)
  || main.querySelector(`button[aria-label="Send"]`);
```

---

### ❌ Problema 2 — Timing quebrado
O `setTimeout` original não era aguardado corretamente dentro do loop, causando cliques fora de ordem e mensagens enviadas antes do texto aparecer.

### ✅ Solução
Substituído por `await sleep()` corretamente encadeado:
```js
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));
await sleep(300); // espera o botão aparecer
sendBtn.click();
await sleep(350); // intervalo entre mensagens
```

---

### 🆕 Novidade — Barra de progresso no console
Agora dá pra acompanhar o envio em tempo real com porcentagem, contador e preview da mensagem:

```
[█░░░░░░░░░░░░░░░░░░░]  5.0% — (1/580) → "SHREK"
[████░░░░░░░░░░░░░░░░] 20.0% — (116/580) → "Once upon a time there was a lovely..."
[████████████████████] 100.0% — (580/580) → "THE END"
✅ Concluído! 580 mensagens enviadas.
```

---

## 🚀 Como usar

### 1. Abra o WhatsApp Web
Acesse [web.whatsapp.com](https://web.whatsapp.com) e abra a conversa da vítima.

### 2. Abra o console do navegador
- **Chrome/Edge:** `F12` → aba **Console**
- **Firefox:** `F12` → aba **Console**

### 3. Cole o script e pressione Enter
Copie o conteúdo do arquivo `shrekSendScript.js` e cole no console.

### 4. Assista ao caos 🐸

---

## ⚠️ Avisos

- O WhatsApp pode detectar automações e bloquear temporariamente o envio se forem muitas mensagens muito rápido. Os delays de 300-350ms ajudam a evitar isso, mas não há garantia.
- Use apenas para fins de brincadeira entre amigos — não envie para desconhecidos.
- Se o botão de enviar não for encontrado, o script avisa no console e pula a linha em vez de travar.
- Se parar de funcionar após uma atualização do WhatsApp Web, inspecione o botão de enviar (`botão direito → Inspecionar`) e verifique o novo seletor.

---

## 🤖 Sobre o uso do Claude IA

O código foi revisado e melhorado pelo **Claude Sonnet (Anthropic)** que:
- Diagnosticou o erro de `null` no seletor do botão
- Corrigiu o problema de timing com `async/await`
- Adicionou a barra de progresso com `█░` no console
- Sugeriu múltiplos seletores de fallback para maior compatibilidade

---

## 📁 Arquivos

```
SendScriptWhatsApp2026/
└── shrekSendScript.js   # Script principal
└── README.md            # Este arquivo
```

---

## 📜 Licença

Nenhuma. É um script de zoeira. Vai lá mandar o Shrek pro seu amigo. 🐸

# Worker do WhatsApp da Alice

Liga a [Alice](https://github.com/FelipeStruchel/alice) ao seu WhatsApp como mais um aparelho vinculado, pelo
mesmo `whatsapp-web.js` do bot dos grupos. Ele roda **no PC**, ao lado da `alice-api`, e só escuta em
`127.0.0.1`. O bot dos grupos (`index.js` na raiz) continua igual e separado: são dois processos, com sessões
diferentes.

O worker não decide nada. Ele repassa o que chega e só envia o que vem com a aprovação assinada pela Alice:

- **Toda mensagem vira evento** para a Alice, que descarta na hora o que for de conversa desligada. O texto
  só fica na memória do worker até a Alice ler; no disco vai só o número do último evento.
- **Nada sai sem aprovação assinada.** Cada `POST /enviar` traz a aprovação (Ed25519) que o PC assinou quando
  você aprovou. O worker confere de novo com a chave pública: a conversa, o texto exato (SHA-256), a validade
  e que aquela aprovação ainda não foi usada. Sem a chave pública, ele não envia nada.
- **Token:** toda chamada precisa de `Authorization: Bearer <token>`, lido do mesmo arquivo que a `alice-api`
  usa.

O contrato completo está em `docs/whatsapp.md`, no repositório da Alice.

## Rodar no PC

```bash
npm install                      # na raiz deste repositório (whatsapp-web.js baixa o Chromium)
npm run alice-worker             # ouve em http://127.0.0.1:8767
```

Na primeira vez ele sobe esperando vínculo. Abra Conectores > WhatsApp na Alice e leia o QR (ou peça o
código de 8 letras, que precisa de `ALICE_WHATSAPP_NUMERO`).

| Variável | Padrão | Para quê |
| --- | --- | --- |
| `ALICE_WHATSAPP_PORTA` | `8767` | Porta local. |
| `ALICE_WHATSAPP_TOKEN` | `~/.alice/whatsapp.token` | Arquivo do token (0600). Quem subir primeiro, worker ou Alice, cria. |
| `ALICE_CHAVE_PUBLICA_ARQUIVO` | `~/.alice/aprovacao.pub` | Chave pública das aprovações, que a Alice grava ao lado da chave privada. Ou `ALICE_CHAVE_PUBLICA` com o valor. |
| `ALICE_WHATSAPP_SESSAO` | `~/.alice/whatsapp-sessao` | Sessão do WhatsApp Web (o vínculo). Apagar = vincular de novo. |
| `ALICE_WHATSAPP_NUMERO` | | Seu número com DDI, só para o código de 8 letras. |
| `ALICE_WHATSAPP_APARELHO` | `Alice · PC de casa` | Nome do aparelho no seu WhatsApp. |
| `PUPPETEER_EXECUTABLE_PATH` | | Chrome do sistema, se não quiser o que o puppeteer baixa. |

Na Alice: `ALICE_WHATSAPP=http://127.0.0.1:8767` e `ALICE_WHATSAPP_TOKEN=~/.alice/whatsapp.token`.

## Testes

```bash
npm run test:alice-worker        # node --test, sem WhatsApp nem rede
```

## Ainda falta

- **Áudio transcrito:** áudio chega como `[áudio]`; a transcrição na GPU do PC fica para depois.
- **Mensagens de quando o worker estava fora:** o `whatsapp-web.js` não entrega o histórico perdido como
  evento. A Alice avisa que pode faltar algo do intervalo.

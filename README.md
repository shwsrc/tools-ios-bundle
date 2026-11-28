# tools-ios-bundle

Arquivos que a dylib do Tools baixa ao abrir o Discord. Não há código-fonte nem chaves aqui.

| Arquivo | O que é |
|---|---|
| `manifest.json` | Revisão, canal, data e SHA-512 de cada bundle |
| `manifest.json.sig` | Assinatura Ed25519 do `manifest.json` |
| `unbound.98.bundle` | Bundle em bytecode Hermes 98 |
| `unbound.js` | Mesmo bundle em JavaScript (fallback) |
| `i18n/*.json` | Traduções |

A dylib só executa o bundle se `manifest.json.sig` conferir com a chave pública compilada nela
e se cada arquivo bater com o SHA-512 do manifesto. Qualquer alteração aqui sem a chave privada
faz o app abrir sem o mod.

Trabalho derivado do [Unbound](https://github.com/marioparaschiv/unbound), distribuído sob a GPL-3.0 (ver `LICENSE`).
O código-fonte correspondente está disponível mediante solicitação ao mantenedor.

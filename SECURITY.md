# Política de segurança

## Como reportar uma vulnerabilidade

**Não abra uma issue pública.** Use o reporte privado do GitHub:
[Security → Report a vulnerability](https://github.com/webpeak-br/winkit/security/advisories/new).

Inclua a versão do WinKit, a versão do Windows, os passos para reproduzir e o impacto esperado. Respondemos em até 5 dias úteis e combinamos com você a data de divulgação depois da correção.

## Versões com correção

Corrigimos só a versão mais recente, publicada em
[Releases](https://github.com/webpeak-br/winkit/releases) com o SHA-256 em `SHA256SUMS.txt`.

## O que o projeto faz para se proteger

- Toda alteração no sistema aceita `-DryRun` e fica registrada com undo; um ponto de restauração é criado antes, no Windows Desktop.
- Downloads só por HTTPS, com SHA-256 e assinatura Authenticode conferidos antes de executar. O WinKit não redistribui binários de terceiros.
- Sem telemetria. Nenhuma credencial no código; o repositório tem varredura de segredos com bloqueio de envio.

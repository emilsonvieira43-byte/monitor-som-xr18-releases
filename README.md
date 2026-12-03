# Monitor Som XR18 — atualizações

Canal público de instaladores do Monitor Som XR18. Este repositório não contém o código-fonte do aplicativo, credenciais, configurações do operador, áudios ou relatórios.

## Primeira publicação — 10.0.0

A automação **Preparar instalador XR18** cria um rascunho `v10.0.0` com `latest.yml` e `Monitor-Som-XR18-Instalar-10.0.0.exe.blockmap`. Ela não publica o rascunho automaticamente.

1. Abra **Releases** e edite o rascunho **Monitor Som XR18 10.0.0**.
2. Anexe somente o instalador original **Monitor-Som-XR18-Instalar-10.0.0.exe** e aguarde o envio terminar.
3. Confira os três arquivos: instalador `.exe`, `latest.yml` e `.exe.blockmap`.
4. Publique como versão estável, com a tag `v10.0.0`. Não marque como pré-lançamento.

Instalador original: **150729582 bytes**.

SHA-256: `ad387201db8e8bea8713e7e0870cde0a31467e293ec1981a3d7685f16d6d2309`.

No PowerShell, confira o arquivo antes do envio:

```powershell
Get-FileHash .\Monitor-Som-XR18-Instalar-10.0.0.exe -Algorithm SHA256
```

Não envie outro instalador usando esse manifesto. Se a versão já estiver publicada, a automação recusa sobrescrevê-la.

## Uso no notebook

Instale a versão 10.0.0 manualmente uma vez, com a versão anterior fechada. Em **Ajustes → Atualizações**, mantenha a verificação ao abrir e o download automático habilitados. O aplicativo só encontra versões estáveis posteriores à instalada. A instalação exige encerrar captura e sessões de som.

A verificação de integridade usa SHA-512. O instalador desta versão não possui assinatura Authenticode. O funcionamento na XR18 e a atualização entre duas versões precisam de conferência no notebook Windows.

## Versões futuras

As próximas versões precisam ser geradas e publicadas com os três arquivos correspondentes. A automação deste repositório prepara apenas a versão 10.0.0; ela não gera melhorias ou novos instaladores por conta própria. O projeto privado contém os comandos de compilação e publicação das próximas versões.

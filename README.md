# Umbra

O Umbra é um sistema de backup de arquivos para Windows: copia pastas escolhidas para um HD externo ou pendrive, em arquivos normais, e restaura a cópia atual.

**[Baixar a versão mais recente](https://github.com/Ith4c4/umbra-releases/releases/latest)**

## Como instalar

1. Baixe `Umbra-0.1.0-instalador.exe` e `Umbra-0.1.0-instalador.exe.sha256` na página do release.
2. Confira o hash no PowerShell e compare com o conteúdo do arquivo `.sha256`:
   `(Get-FileHash .\Umbra-0.1.0-instalador.exe -Algorithm SHA256).Hash`
3. Execute o instalador. Não precisa de administrador; o app fica em `%LOCALAPPDATA%\Programs\Umbra`.

## Aviso: Smart App Control

O Umbra ainda não tem assinatura digital. No Windows 11 com o Smart App Control ligado, o instalador é bloqueado ("Uma política de Controle de Aplicativo bloqueou este arquivo"), sem opção de executar assim mesmo.

Para instalar, desligue-o em *Segurança do Windows > Controle de aplicativos e navegador > Smart App Control*. Depois da instalação você pode ligá-lo de novo.

## SHA-256 da versão 0.1.0

```
a81507084dba7f2f4053c3e1bd6a079b423ea3a256b53293cee7d4f6dd8668b2  Umbra-0.1.0-instalador.exe
```

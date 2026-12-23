# Método Speccy81 (edição básica)

Uma skill para o Claude Code que leva um projeto da ideia ao lançamento numa ordem fixa: investigação por partes, uma base de conhecimento verificada para o teu assistente de IA, auditoria, um design que aprovas antes de escrever código, testes de campo e publicação. Funciona de duas maneiras: desde o início, ou para diagnosticar e continuar um projeto já começado. É a edição básica, pensada para extensões e projetos pequenos de um ou dois dias num só computador.

## O que contém
- `skills/metodo-speccy81-pt/SKILL.md`: a skill. O Claude carrega-a quando pedes para aplicar o método, diagnosticar um projeto existente ou preparar o lançamento.
- `skills/metodo-speccy81-pt/GUIA.md`: o método, passo a passo.
- `skills/metodo-speccy81-pt/modelos/`: oito modelos em Markdown (ficha de contexto, lista de lacunas, design, factos canónicos, testes de campo, memória idempotente, incidente e prestação de contas).

## O que executa, envia ou descarrega
Nada. O plugin é só Markdown: sem scripts, sem hooks, sem servidores MCP, sem acesso à rede e sem comandos. O Claude lê os ficheiros e, só quando pedes, escreve os modelos preenchidos na pasta do teu projeto.

## Instalação
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install metodo-speccy81-pt@speccy81
```

## Línguas
O mesmo método existe em inglês, espanhol, catalão, francês, italiano, alemão, neerlandês e polaco como plugins à parte.

## Licença
Guia, skill e modelos: Creative Commons Atribuição 4.0 (CC BY 4.0). Código, se houver: MIT. Atribuição sugerida: «Método Speccy81 · Shania Webstudio». A edição completa não está coberta por estas licenças. Ver `LICENSE`.

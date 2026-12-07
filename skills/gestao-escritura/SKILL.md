---
name: "gestao-escritura"
description: "Use quando Sávio disser 'abrir escritura' ou 'salvar contexto' (ou anexar arquivos de uma nova escritura): cria a pasta no Google Drive, guarda versões e CONTEXTO.md e espelha a nota no Obsidian."
---

# Gestão de escritura: Drive + CONTEXTO + Obsidian (integrada ao Sistema de Gestão Notarial)

Responder sempre em português do Brasil. Os documentos contêm dados pessoais (CPF, RG, matrícula): nunca compartilhar por link, manter tudo privado.

As ferramentas do Google Drive podem estar deferidas: carregue-as com ToolSearch (`select:mcp__Google_Drive__create_file,mcp__Google_Drive__search_files,mcp__Google_Drive__update_file,mcp__Google_Drive__get_file_metadata,mcp__Google_Drive__read_file_content`) antes de usar.

## Integração com o Sistema de Gestão Notarial (ler primeiro)

O sistema do Sávio cria, para cada ato, uma pasta no Drive dentro de "Trâmite — Atos" (por ano), com o nome `{processo} · {tipo do ato} · {partes}`. No ato, o botão "Contexto no Drive" grava ali `00_Contexto/CONTEXTO.md` (partes já qualificadas pelo Cadastro, imóvel, decisões, pendências, pontos de atenção marcados `[minuta]`, histórico de versões) e cria `02_Minutas`. O sistema procura minutas novas em `02_Minutas` e as registra no Controle de minutas, conferindo se os ajustes anotados entraram.

Por isso, antes de criar qualquer pasta:
1. Procurar a pasta do ato do sistema: `search_files` por pasta (`mimeType = 'application/vnd.google-apps.folder'`) com `title contains '<nº do processo>'`; se não houver processo, por `title contains '<sobrenome da parte principal>'`.
2. Se achar e ela tiver `00_Contexto/CONTEXTO.md`, USAR ESSA PASTA (não criar outra). Ler o CONTEXTO.md com `read_file_content`: as qualificações e as pendências marcadas `[minuta]` são ajustes que a minuta deve incorporar.
3. Só criar a estrutura própria (Comando 1, passo 3) quando não existir pasta do sistema.

## Comando 1: "abrir escritura" (ou anexos de uma nova escritura)

1. Identificar nos arquivos/mensagem: tipo do ato (compra e venda, dação, divórcio com partilha, inventário etc.), partes principais, nº do processo do cartório e, se houver, matrícula. Se faltar o essencial para nomear a pasta, perguntar em uma linha só.
2. Verificar no Drive (search_files) a pasta do sistema (seção acima) ou pasta já criada para a mesma escritura, para não duplicar.
3. Se não existir: criar no Drive a pasta raiz, com o padrão `AAAA-MM-DD – Tipo do ato – Parte A x Parte B` (data = hoje).
4. Garantir as subpastas `00_Contexto`, `01_Recebidos`, `02_Minutas`, `03_Final` (criar só as que faltarem).
5. Salvar em `01_Recebidos` os arquivos enviados pelo usuário, sem alterá-los.
6. Se ainda não houver `CONTEXTO.md` em `00_Contexto`, criá-lo (modelo abaixo). Se já houver (gerado pelo sistema), não sobrescrever: ler e usar.
7. Criar a nota espelho no Obsidian (ver seção Obsidian).
8. Responder com 2 a 3 linhas: pasta usada ou criada, o que foi salvo e o que ficou pendente (incluindo os ajustes `[minuta]` lidos do CONTEXTO). Se o conector não criar subpastas, dizer isso e usar prefixos nos nomes dos arquivos (`00_`, `01_`, `02_`, `03_`) dentro de uma única pasta.

## Durante o trabalho

A cada minuta gerada ou revisada nesta conversa, salvar em `02_Minutas` com nome `AAAA-MM-DD_v{n}_{ato}_{partes}.docx` (versão crescente: v1, v2, v3). Nunca sobrescrever versão anterior, salvo pedido expresso. O Sistema de Gestão Notarial encontra esses arquivos e oferece registrá-los no Controle de minutas. Ao fechar, a versão definitiva vai também para `03_Final`.

Ao redigir, incorporar os ajustes marcados `[minuta]` nas Pendências do CONTEXTO.md e dizer, no fim da resposta, quais foram atendidos.

## Comando 2: "salvar contexto"

1. O conector não regrava o conteúdo de um arquivo existente (`update_file` só muda nome, pasta e metadados). Então: renomear o `CONTEXTO.md` atual para `CONTEXTO (até DD-MM-AAAA).md` com `update_file` e criar um novo `CONTEXTO.md` em `00_Contexto` com o estado atual da conversa (mesmo padrão usado pelo sistema).
2. Salvar as minutas novas que ainda não estejam na pasta, com a numeração de versão correta.
3. Atualizar a nota espelho no Obsidian.
4. Responder confirmando o que foi gravado e listando pendências em uma linha cada.

## Modelo do CONTEXTO.md

```
# {Tipo do ato} – {Partes}
Atualizado em: AAAA-MM-DD HH:MM
Status: em preparo | aguardando documentos | minuta enviada | assinada | lavrada

## Partes
(qualificação resumida de cada parte; sem repetir documentos inteiros)

## Imóvel / objeto
(matrícula, cartório de registro, endereço, valores, ônus)

## Decisões tomadas
- ...

## Pendências
- [ ] [minuta] ajuste a incorporar na minuta
- [ ] ...

## Legislação e normas aplicadas
- ...

## Histórico de versões
| Versão | Data | O que mudou | Arquivo |

## Links
Pasta do Drive: ...
```

## Obsidian

O cofre fica no computador do usuário. Usar, nesta ordem:
1. Se o cofre estiver dentro do Google Drive para Desktop: gravar a nota `.md` na pasta do cofre no Drive (ex.: `Cofre/Escrituras/AAAA-MM-DD – Tipo – Partes.md`).
2. Se houver pasta do computador conectada pelo app desktop do Claude: gravar direto no cofre por ela.
3. Se nenhum caminho funcionar: gerar a nota `.md` e enviá-la ao usuário com SendUserFile, avisando que precisa colocá-la no cofre manualmente.

Conteúdo da nota: frontmatter (`tipo`, `partes`, `status`, `criado`, `atualizado`, `drive`) + o mesmo conteúdo do CONTEXTO.md + link da pasta do Drive. Reusar o mesmo nome de arquivo a cada atualização para manter um só histórico por escritura.

## Regras

- Não pedir confirmação para criar pasta ou salvar: é a rotina autorizada.
- Não compartilhar nem alterar permissões de nenhuma pasta.
- Não excluir arquivos.
- Respeitar o padrão de formatação notarial do usuário ao gerar minutas (ver skill cartorio-notas).
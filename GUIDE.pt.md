# Writing Room — Guia do usuário

O Writing Room surgiu do processo real de revisão de uma autora de ficção longa. Ele reúne a narrativa, as notas de pesquisa, as sugestões de revisão e o histórico de versões, mantendo o controle final nas mãos de quem escreve.

## Primeiros passos

Instale o Node.js 22.13 ou posterior, extraia o pacote de código-fonte, execute `npm start` na respectiva pasta e abra `http://127.0.0.1:8787`. Crie uma obra.

## Trabalhando com um assistente (exemplo fictício)

1. Selecione uma obra. Vá até a atualização mais recente e leia o capítulo revisado em seu contexto.
2. Diga ou escreva para seu assistente de IA de confiança: “Capítulo 3, parágrafo 12: o capitão conhece a criança há apenas um dia. Deixe a reação dele mais contida.”
3. O assistente propõe exatamente essa alteração. Uma integração local de revisão confiável, configurada separadamente, pode enviar a proposta para aprovação; caso contrário, copie a sugestão manualmente e use as notas para acompanhar a mudança.
4. Leia o texto mais recente em sua posição original. Se necessário, expanda o texto anterior para compará-lo e anote o que ainda precisa ser corrigido. Aprove cada parágrafo proposto com a marca de verificação e deixe os demais pendentes.
5. Aguarde a conclusão do salvamento. Ao retornar, vá até a atualização mais recente ou mude para outra obra. Rascunhos, notas e versões permanecem independentes.

A versão pública não inclui Dot, IA integrada, reconhecimento de voz ou sincronização entre dispositivos. O banco de dados padrão é local e está em `data/writing-room.sqlite`. Encerre o aplicativo antes de fazer uma cópia de segurança de toda a pasta `data`. Nunca exponha o banco de dados. Envie dúvidas e relatos de erros em [Issues](https://github.com/yszwf69rmc-blip/writing-room/issues), sem informações privadas.

## Temas de aparência

Há sete temas disponíveis (o último é o padrão):

- Retrô japonês
- Roxo e amarelo
- Invenção em contraluz
- Preto, branco e cinza
- Preto e cinza da meia-noite
- Macaron
- **Pátio do vento**

O tema selecionado anteriormente é mantido se ainda estiver disponível. Temas removidos passam a usar Pátio do vento. Manuscritos, notas, versões e outras preferências não mudam.

## Largura de leitura no computador

O espaço de trabalho cresce com a janela. A barra de leitura oferece Amplo (padrão) ou Confortável; a preferência é salva por obra e o layout móvel não muda.

## v0.3: configuração inicial, personagens e importação

- No primeiro uso, escolha o idioma, confira a pasta de dados local e crie ou importe uma obra. Quem já tem obras vai diretamente à lista. A nuvem não está conectada e não há sincronização nem login externo. Feche o aplicativo normalmente antes de copiar a pasta de dados inteira como backup manual; não compartilhe um banco de dados em uso entre computadores.
- A aba Personagens fica ao lado de Manuscrito e Notas. Cada obra guarda seus próprios nomes, perfis e notas de até 200 personagens. Escolha JPG/PNG/WebP (até 8 MB e 12 megapixels); somente uma miniatura JPEG local (lado maior de 512 px e até 350 KiB) é armazenada. Pode substituí-la ou removê-la; a imagem original não fica guardada.
- Em Obras, selecione Importar uma obra existente e escolha TXT/Markdown UTF-8 (até 800 KB) ou cole texto. O original e o texto normalizado têm limite de 200.000 unidades de código UTF-16 cada. Veja a prévia integral e os capítulos; preserve as linhas vazias ou separe cada linha não vazia em um parágrafo. Nenhum título é inventado. Confirme para criar uma obra nova; o texto original fica arquivado separadamente e pode ser baixado. Cancelar antes da confirmação não grava nem sobrescreve obras.
- Use o lápis ao lado de um parágrafo de trabalho para editar no próprio lugar, ou acrescente um parágrafo no fim do capítulo. Salve ou cancele. A versão anterior é preservada automaticamente; revisões pendentes e conflitos impedem sobrescritas e mantêm o texto digitado.
- Com o foco nas abas, use as setas; Alt+1/2/3 troca para Manuscrito/Notas/Personagens. Space/Shift+Space rola para baixo/para cima na leitura, sem interferir em campos, IME ou diálogos. O cabeçalho exibe a hora local do dispositivo no formato de 24 horas.

## Instalação no Windows

[ZIP de instalação online](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-online.zip) · [ZIP offline x64](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-offline-x64.zip)

Extraia o ZIP e clique duas vezes em `Install.cmd`. A versão offline inclui o ambiente de execução oficial; a online pede confirmação antes de baixá-lo se estiver ausente. É uma prévia em ZIP, não um EXE/MSI assinado; a instalação nativa no Windows ainda precisa ser validada.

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

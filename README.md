O que vale colocar no repo 1, sem mexer no código:

Um manifesto (manifesto.json ou .csv): arquivo, linguagem, origem (biblioteca ou dataset do mainframe, módulo Java), data da extração e hash de cada arquivo. É o que permite saber o que mudou numa próxima carga.
Um README curto dizendo de onde veio o código, quando foi extraído e que ninguém deve editar à mão.
Uma tag ou release por carga, como extracao-2026-12, para fixar uma versão.

O que garante a amarração entre os repos:

Toda nota do repo 2 aponta para o repo 1 com caminho, linhas e commit (ou tag), por exemplo codigo-raw@extracao-2026-12:cobol/GARP0120.cbl#L120-L124. Com o commit fixado, a evidência continua válida mesmo se o código mudar depois.
O repo 3 aponta para o repo 2 e nunca direto para o código. Assim a cadeia fica limpa: vault → detalhado → código.

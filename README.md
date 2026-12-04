# guia-de-revisao-git

Mini guia de revisão de Versionamento e Colaboração.

## Integrantes
- Aluno A: Rafael Bellis
- Aluno B: Rodrigo Matos

## O que tem aqui
- glossario.md: oito termos de versionamento
- github-flow.md: os seis passos do fluxo
- combinados.md: o dia de estudo da dupla

## Nossas respostas

### 1. O diff
No commit de ajuste, o que estava em vermelho e o que estava em
verde? O que cada cor significa?

**Resposta:** No commit "Atualizei horario" (f5b1e59), a linha em vermelho era `Dia de estudo: a definir` e a linha em verde era `Dia de estudo: a definir - quarta feira as 14 horas`. O vermelho mostra o que foi removido da versão antiga e o verde mostra o que foi adicionado na versão nova. Como só uma linha foi editada, o Git mostrou 1 linha removida (-1) e 1 adicionada (+1). As outras linhas do arquivo não mudaram e ficaram sem cor.

### 2. O conflito
O que é um conflito? O que significava cada um dos três marcadores
que apareceram? Como ficou o texto final e por que escolhemos assim?

**Resposta:** Um conflito acontece quando duas branches mudam a mesma linha e o Git não consegue decidir sozinho qual versão manter. No nosso caso, a main dizia "quarta feira as 14 horas" e a branch `Rafaelbellis-patch-1` dizia "quinta-feira as 10 horas". Os três marcadores foram:
- `<<<<<<<`: começa a versão da branch em que estávamos (quinta-feira, 10h);
- `=======`: separa as duas versões;
- `>>>>>>>`: termina a versão que veio da outra branch, a main (quarta-feira, 14h).

O texto final ficou `Dia de estudo: quinta-feira às 10 horas`. Escolhemos a quinta porque, na conversa do Pull Request #6, concordamos em manter na quinta. Depois removemos os marcadores e a versão que não foi escolhida, e fizemos o commit.

### 3. A revisão
Copiem aqui o comentário de revisão que cada um recebeu. Ele foi
específico, sugeriu solução e reconheceu algo bom? Qual opção de
revisão foi usada antes e depois do ajuste?

**Resposta:**
- Rafael recebeu a revisão do Rodrigo no Pull Request #4 (glossário): "certo, concordo". No Pull Request #6 (horário), o Rodrigo respondeu: "ok, vamos manter na quinta".
- Rodrigo abriu o Pull Request #5 (GitHub flow) e pediu revisão ao Rafael, mas esse PR não recebeu nenhum comentário de revisão.

Esses comentários não foram bons revisões: foram curtos, não apontaram nenhum ponto específico do texto, não sugeriram solução e não reconheceram o que estava bom. Uma revisão melhor diria, por exemplo, qual definição ficou clara e qual precisava de ajuste. A opção usada foi apenas "Comment" (deixar um comentário). Não usamos "Approve" nem "Request changes".

### 4. Segurança
Se alguém publicasse um telefone neste repositório e apagasse no
commit seguinte, a informação estaria segura? Por quê? Citem dois
outros tipos de informação que nunca devem ser publicados.

**Resposta:** Não, não estaria segura. O Git guarda o histórico completo, então o commit antigo continua no repositório e qualquer pessoa pode abri-lo e ver, em vermelho no diff, o telefone que foi apagado. Apagar no commit seguinte só tira a informação da versão atual. Dois outros tipos de informação que nunca devem ser publicados são senhas e chaves de API (tokens de acesso). Dados pessoais como CPF e endereço também não devem ser publicados. Se algo assim for publicado por engano, o certo é trocar a senha ou a chave imediatamente.

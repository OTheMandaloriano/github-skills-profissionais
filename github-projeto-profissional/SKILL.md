---
name: github-projeto-profissional
description: Organiza e mantém a apresentação profissional de um repositório no GitHub, incluindo README e identidade visual, About, Topics, releases, demonstrações, deployments, packages, branches, automação e segurança. Use ao criar, publicar ou revisar um projeto.
---

# Projeto profissional no GitHub

Esta skill cuida da apresentação e da operação do repositório como produto.
Ela se complementa com `versionamento-git`, que cuida dos commits, do
changelog e do envio das mudanças.

## Intenção antes de agir

Classifique o pedido antes de criar, editar ou publicar qualquer coisa:

| Intenção identificada | Conduta |
| --- | --- |
| Dúvida ou explicação | Responda no chat. Não crie arquivos, repositório, branch, commit, tag ou release. |
| Diagnóstico ou revisão | Inspecione em modo leitura e apresente o diagnóstico. Não altere o projeto sem pedido de correção. |
| Início ou organização de projeto | Inspecione a pasta e proponha somente a estrutura necessária para o objetivo pedido. |
| Implementação ou correção | Trabalhe localmente, valide e informe o resultado. Não publique sem pedido ou autorização prévia. |
| Publicação ou release | Use também `versionamento-git` para revisar o estado, registrar e enviar a mudança. |

Em uma conversa nova dentro de um projeto, verifique silenciosamente se há
repositório Git, remoto, branch, alterações pendentes e convenções locais para
entender o contexto. Não reorganize, inicialize Git, crie documentação ou
publique por essa verificação. Pergunte somente se a decisão for necessária
para cumprir um pedido de trabalho, como "vamos começar este projeto" ou
"prepare este repositório para o GitHub".

## Conteúdo que pertence ao repositório

O repositório deve explicar e entregar o projeto, nunca registrar a conversa
que levou até ele. Não inclua em código, documentação, commits, changelog,
releases, branches ou nomes de arquivo referências a conversa, prompt,
aprovação ou instrução de bastidor.

Use linguagem destinada a quem usa, mantém ou contribui com o projeto. Em vez
de registrar uma solicitação, descreva o comportamento corrigido ou a
funcionalidade entregue. Só mantenha arquivos necessários para executar,
compreender, distribuir, testar ou manter o produto. Arquivos temporários,
exportações de conversa, rascunhos e artefatos sem uso ficam fora do controle
de versão.

Leia o código, os arquivos de documentação, a configuração de build e o
histórico recente antes de propor alterações. Preserve a convenção existente
quando ela estiver clara. Não invente funcionalidades, números, imagens,
releases, deployments ou packages para preencher uma página vazia.

Descreva práticas pelo que elas fazem, sem citar projetos, repositórios ou
perfis de terceiros como referência de padrão: eles podem sair do ar. Link
externo entra quando for dependência, fonte ou atribuição necessária.

## A identidade do repositório

O nome da pasta e o título devem descrever o produto de forma direta. Evite
nomes internos, provisórios ou genéricos como `teste`, `projeto-novo` e
`versao-final`. Se o repositório já estiver publicado, não renomeie-o sem
avaliar links, clones, integrações e dependentes.

Configure a seção **About** com informação verificável:

- **Descrição:** uma frase que diga o que o projeto é e para quem serve.
- **Website:** a documentação, demonstração ou página oficial, quando existir;
  vazio é melhor que link morto.
- **Topics:** de 3 a 10 termos em minúsculas que descrevam tecnologia,
  plataforma, domínio e finalidade. Não repita o nome do repositório.
- **Licença:** use uma licença real e compatível com o código. Forks sem
  licença não podem receber uma licença inventada.

O README explica o produto por completo. About e Topics servem para que ele
seja encontrado antes mesmo de ser aberto.

Em Settings → About, em **Include in the home page**, marque Releases, Packages
e Deployments somente quando existirem e forem mantidos; desmarque o que está
vazio. Em Settings → Features, mantenha Wiki, Discussions, Projects e Issues
somente com conteúdo ou manutenção real. Para o preview social, use uma imagem
1280×640 com a mesma identidade do README.

## README e documentação

Antes de criar ou revisar um README, leia
[o padrão de README e verificação visual](references/padrao-readme.md).
Ele detalha herói, âncoras nomeadas, catálogo de seções, ícones, badges,
bandeiras, requisitos, capturas, matriz de documentação, escrita e inventários.

Ao preparar uma apresentação completa ou adaptar referências visuais, leia também
[conteúdo do projeto e adaptação da apresentação](references/conteudo-projeto.md).
Selecione seções com base no código, documentação e necessidades do leitor:
desenvolvimento, primeiro uso, requisitos, compatibilidade, documentação por
objetivo, estado/roadmap, autoria e créditos. Exemplos visuais não comprovam
funcionalidade, licença ou maturidade; não copie essas alegações.

O README deve dizer o que o projeto é, o problema que resolve, requisitos,
instalação, uso e limitações reais. Em projetos que se beneficiem disso,
inclua recursos principais, arquitetura e uma demonstração visual.

Comece pelo produto, não pelo histórico de desenvolvimento. A pessoa que abre
o repositório precisa entender o que ele faz, para quem serve e como começar a
usá-lo. Mudanças têm lugar no changelog.

### Decisões que exigem briefing interativo

Ao criar ou reorganizar um README, aplique por padrão a apresentação
profissional compatível com o projeto: cabeçalho hierárquico, ícones quando
ajudarem, badges verificáveis em duas linhas, navegação por links existentes,
estrutura orientadora e `<details>` para inventários extensos. Use referências
visuais fornecidas para orientar a qualidade e a organização, sem transformar
esse padrão em uma pergunta.

Pergunte somente sobre decisões que a pessoa precisa tomar e que mudam o
escopo: idiomas adicionais que serão mantidos, inclusão de explicação de
arquitetura no README quando ela não foi solicitada e qualquer recurso externo,
release ou publicação que não esteja autorizado.

Use a interface nativa de seleção interativa disponível no agente para essas
perguntas. Apresente opções curtas, mutuamente exclusivas, com uma recomendação
e seu impacto; agrupe as escolhas independentes em uma única interação. Não
trate a opção pré-selecionada como resposta. Aguarde a decisão para as alterações
que dependem dela e avance nas independentes. Se o seletor estiver indisponível,
informe a limitação; não simule uma interface interativa com opções escritas
quando a pessoa exigir seleção nativa. Não invente ferramentas nem contorne
as restrições de uso da plataforma.

Não deduza idiomas, bandeiras, uma explicação de arquitetura ou uma imagem só
porque são comuns em outros repositórios. Não use bandeiras sem uma versão
correspondente e mantida do README. Quando uma referência visual for fornecida,
aplique seus princípios de organização, hierarquia e densidade de informação;
não copie nomes, números, tecnologias ou alegações da referência.

Para árvores muito longas, mantenha a visão que orienta a navegação aberta no
README e use `<details>` para o inventário completo. Cada item do inventário
deve refletir um caminho existente e uma função confirmada, sem preencher
lacunas com suposições.

- Use ícones SVG consistentes do [Iconify](https://icon-sets.iconify.design/)
  em títulos quando eles melhorarem a leitura. Prefira uma coleção, como
  `solar`, e poucas cores com significado consistente.
- Use um logo próprio ou um ativo cuja licença permita distribuição. Sem marca
  definida, use o nome em texto em vez de criar identidade visual não aprovada.
- Use Mermaid para diagramas pequenos de componentes e fluxos. O diagrama deve
  corresponder ao código atual.
- Inclua capturas de tela, GIF ou vídeo somente quando o projeto tiver uma
  interface ou resultado visual que mereça demonstração e o autor quiser
  publicá-lo. Remova e-mails, tokens, dados de clientes e qualquer informação
  pessoal. Guarde capturas em `assets/screenshots/` ou pasta equivalente.
- O GitHub gera a lista de contribuidores a partir de commits. Não duplique
  essa lista manualmente. Quando útil ao leitor, apresente o mantenedor e seus
  canais reais, distinguindo autoria original, manutenção do fork e contribuições
  de terceiros. Preserve atribuições exigidas e créditos que expliquem a origem.


### Seleção interativa em diferentes agentes

Esta regra se aplica a Codex, Claude Code, OpenCode e outros agentes que
carreguem esta skill. Descubra a ferramenta nativa de perguntas/seleção
disponível na sessão e respeite suas restrições de modo e uso; o nome da
ferramenta e a aparência do formulário variam entre plataformas.

Use seleção para preferências ou decisões ainda não resolvidas que mudam o
resultado: idiomas, escopo de arquitetura, destino de publicação ou tratamento
de alterações conflitantes. Apresente poucas opções curtas, explique o impacto
e indique recomendação quando houver fundamento. Permita resposta livre quando
a interface oferecer isso. Reutilize escolhas anteriores; não transforme
padrões profissionais ou ações já autorizadas em pedidos de confirmação.

Não trate opção marcada, silêncio ou passagem de tempo como resposta. Aguarde
a escolha para ações dependentes e continue o trabalho independente. Se não
houver seletor permitido, informe a limitação; não apresente listas A/B/C como
se fossem uma interface interativa. Para informação indispensável, faça uma
pergunta curta em texto ou mantenha a escolha pendente quando a pessoa exigir
seleção nativa. Uma skill orienta o comportamento, mas não cria ferramentas
nem garante interface idêntica entre produtos.

### Ícones, badges e idiomas



Use ícones SVG do [Iconify](https://icon-sets.iconify.design/) quando eles
melhorarem a leitura de títulos ou destaques. Escolha uma coleção coerente,
como `solar`, e use poucas cores com significado estável: azul para informação,
verde para disponibilidade e laranja para atenção.

Confirme cada nome no catálogo oficial antes de gerar seu SVG. Para imagens
remotas, use o endpoint documentado coleção/ícone.svg, sem presumir que isso
garante carregamento. Prefira SVGs versionados com licença e atribuição quando
houver falhas externas. Só declare carregamento confirmado após verificá-lo;
commit e push não comprovam que a imagem aparece. Consulte a referência acima.

Organize badges em duas fileiras quando houver informações suficientes:

1. Tecnologias, em `for-the-badge`, para mostrar as bases do projeto.
2. Fatos verificáveis, em `flat-square`, para versão, licença e status.

Cada badge deve apontar para uma fonte útil. Evite badges decorativos ou com
status que não seja medido. Se houver mais de um idioma, mantenha o README
principal na raiz e traduções em `docs/idiomas/`. Use a mesma navegação de
idiomas em todos os arquivos e só mantenha traduções que possam continuar
atualizadas.

O cabeçalho deve formar uma unidade visual: título, descrição curta, badges e
links de entrada precisam explicar o projeto antes da primeira seção técnica.
Use uma primeira linha para tecnologias verificáveis e uma segunda para fatos
do repositório, quando ambos existirem. Inclua somente links de navegação que
levem a seções ou documentos existentes.

### Organização da documentação

Mantenha a raiz como vitrine do projeto. Uma estrutura comum é:

```text
README.md            apresentação e uso
CHANGELOG.md         alterações relevantes entre versões
LICENSE ou NOTICE.md licenciamento e atribuições
docs/                documentação técnica e traduções
.github/             modelos de issue, pull request e automações
CONTRIBUTING.md      regras de contribuição
SECURITY.md          política de segurança
```

Use tabelas para comparações, como requisitos, limitações e compatibilidade.
Use callouts do GitHub para avisos que não podem passar despercebidos e
`<details>` para aprofundar um assunto sem poluir a leitura principal.

Mantenha a raiz enxuta: `README.md`, `CHANGELOG.md`, licença ou `NOTICE.md` e
os arquivos essenciais. Coloque documentação técnica em `docs/` e modelos de
issue e pull request em `.github/`.

## Recursos do GitHub

Use cada recurso somente quando houver produto ou processo para sustentá-lo:

| Recurso | Quando faz sentido | Padrão de qualidade |
| --- | --- | --- |
| Releases | Existe uma versão utilizável, testada, versionada e pronta para consumo. | Tag anotada `vX.Y.Z`, título `vX.Y.Z — estado curto`, notas em bullets para quem usa, arquivos verificáveis e instruções de atualização. |
| Tags | Existe versão publicada ou candidata a publicação. | Uma tag anotada por versão, presa ao commit liberado; depois de enviada, não se move nem se renumera. |
| Deployments | Há ambiente real de preview, homologação ou produção. | Ambiente, URL e estado refletem a implantação real. |
| Packages | O projeto publica biblioteca, imagem, ação ou pacote consumido por outros projetos. | Versão, licença, instruções de uso e registro compatível. |
| Issues e discussões | Existe manutenção pública, suporte ou decisões abertas. | Modelos claros para falhas e sugestões. |
| Segurança | O projeto recebe contribuições ou processa dados relevantes. | `SECURITY.md` com canal de reporte e escopo real. |

Uma release não é um commit. O commit registra uma unidade coesa de trabalho;
a release apresenta uma versão pronta para quem consome o projeto.

### Publicação de release

- O título segue `vX.Y.Z — estado curto`, por exemplo `v1.2.0 — Stable`.
- O corpo abre com o nome do produto e a versão, e lista em bullets o que a
  pessoa ganha, o que foi corrigido e o que fazer para atualizar.
- Marque como pré-release até validar; o selo "Latest" pertence ao último
  estável. Anexe os arquivos de distribuição quando o produto for executável.
- Produto executável sai como release asset com um arquivo de conferência
  (`SHA256SUMS`) e o comando de verificação nas notas; binário não entra no
  histórico do git. Arquivo grande e inevitável entra por Git LFS, com o
  motivo registrado em `.gitattributes`.
- Número de versão publicado não se renumera e tag enviada não se move: erro
  corrigido sai na próxima versão.

### Antes de tornar público

Antes de publicar, verifique se o repositório não contém e-mails pessoais,
caminhos locais, IPs, senhas, tokens, chaves, dados de clientes ou imagens de
terceiros sem licença. Confira se Description, Website, Topics, README,
licença e arquivos de contribuição descrevem o mesmo produto.

Conferir só a árvore atual não basta: o que foi apagado num commit continua no
histórico e fica público no instante do push. Antes de tornar público ou
convidar contribuidores, varra o histórico inteiro:

```bash
git log --all -p | grep -inE "password|senha|secret|token|api[_-]?key|BEGIN (RSA|PRIVATE|OPENSSH)"
git rev-list --all --objects | grep -iE "\.env|id_rsa|credentials|\.pem"
git log --all --format='%ae' | sort -u   # identidades: só o noreply da conta
```

Segredo encontrado se rotaciona primeiro: limpar o histórico depois não desfaz
a exposição. Ferramenta dedicada, como gitleaks ou trufflehog, cobre o mesmo
terreno com menos falso negativo.

Não atribua uma licença nova a um fork que não possua licença compatível. Nesse
caso, preserve a atribuição original e use `NOTICE.md` para explicar a origem
e as limitações de distribuição.

## Branches

Uma branch é uma linha de trabalho isolada. Ela evita que uma mudança
incompleta se misture à branch principal e permite revisão por pull request.

Criar uma branch não publica uma versão e não cria uma release. Ela pode ser
enviada ao remoto para abrir um pull request, mas a publicação de uma versão
para quem consome o produto continua dependendo de commit integrado, tag e
release quando solicitada.

Não crie branches por hábito. Para uma mudança pequena, de baixo risco, feita
por uma pessoa, trabalhar na branch principal pode ser correto se essa for a
convenção do projeto. Sugira uma branch quando houver revisão, mudança
arriscada, experimento, correção urgente, trabalho paralelo ou mais de uma
pessoa alterando o projeto.

Use nomes curtos e objetivos:

```
feat/exportacao-pdf
fix/sessao-expirada
docs/guia-instalacao
```

Não mantenha branches permanentes como `dev`, `teste` ou `nova-versao` sem um
processo de entrega que realmente as utilize. Proteja `main` quando houver
equipe, revisão obrigatória, CI ou publicação automática. Apague a branch de
trabalho depois do merge, local e remota: a lista de branches mostra só o que
está em uso. Não renomeie a branch padrão de um repositório já publicado sem
avaliar clones, links e rotinas que apontam para ela; em repositório novo, use
`main` desde o início.

Escolha o fluxo a partir do repositório, nesta ordem:

| Cenário | Fluxo adequado |
| --- | --- |
| `main` protegida, pull request obrigatório ou revisão de outra pessoa | Crie branch, implemente, valide, envie e abra pull request. |
| Mudança arriscada, experimento, correção urgente ou trabalho paralelo | Crie branch isolada, mesmo que a `main` aceite push direto. |
| Mudança pequena, baixo risco, uma pessoa e convenção de commits diretos | Trabalhe na branch atual e faça commit. Só envie se houver pedido de publicação. |
| Usuário pediu uma release | Não deduza branch. Primeiro confirme se a versão está pronta, validada e integrada conforme a convenção. |

Se a configuração do repositório não deixar claro se `main` aceita push direto,
inspecione as regras e o histórico. Quando ainda houver escolha de processo que
afete outras pessoas, explique a opção e peça direção antes de criar ou enviar
uma branch.

## Automação e proteção

Automação entra quando o repositório já tem algo verificável que roda local:
um validador, uma suíte de testes ou um build. O fluxo de integração contínua
roda exatamente o mesmo comando que a pessoa roda na máquina; quando os dois
divergem, o verde não significa nada.

- Um workflow por portão, disparado em `push` na branch padrão e em
  `pull_request`, com `permissions` mínimas, em geral `contents: read`.
- Ação de terceiro presa por SHA completo, com a versão em comentário, nunca
  `@v4` solto. `pull_request_target` não faz checkout de código vindo de pull
  request de fora.
- Badge de CI só depois do workflow existir e ter rodado; exigir o status como
  obrigatório só depois de o fluxo ficar verde com regularidade.
- Segredo de automação fica em Actions secrets, nunca no YAML.

Em repositório público, ligue nas configurações do GitHub o que não vive em
arquivo: Secret scanning e Push protection barram o segredo antes do push;
Dependabot alerts valem quando há manifest de dependência; Private vulnerability
reporting é obrigatório quando existe `SECURITY.md`; releases imutáveis entram
quando o plano oferecer. Sem esses interruptores, a política de segurança no
papel aponta para um canal que ninguém recebe.

## Issues, pull requests e labels

Modelo de issue só funciona quando o rótulo declarado no cabeçalho existe no
repositório: crie a label antes do template, com o mesmo nome.

- Prefira issue forms (`.yml`) quando dá para validar campo: versão, passos
  para reproduzir, ambiente, evidência. Markdown livre (`.md`) só quando a
  pergunta é aberta.
- `.github/ISSUE_TEMPLATE/config.yml` aponta `contact_links` para documentação
  ou discussões e, quando o repositório quer funil fechado, desliga issue em
  branco com `blank_issues_enabled: false`. Sem esse arquivo, o template é só
  sugestão.
- O template de pull request pede apenas verificação que dá para rodar com o
  que o repositório tem, como o comando do validador; checklist sobre algo que
  o projeto não fornece vira ruído.

## Administração contínua

Após uma atualização, avalie o impacto antes de mudar a documentação ou o
GitHub:

1. **Mudança interna:** se não alterou o comportamento visível, a instalação,
   a compatibilidade ou a arquitetura documentada, normalmente basta o commit.
2. **Correção ou recurso visível:** atualize README ou documentação quando a
   pessoa usuária precisa saber como usar, configurar ou entender a novidade.
3. **Mudança relevante:** atualize o changelog quando alterar comportamento,
   segurança, compatibilidade, distribuição ou experiência de uso.
4. **Nova versão pronta:** crie release somente quando a mudança estiver
   validada, com tag e notas para consumo. Uma sequência de commits não exige
   uma sequência de releases.
5. **Mudança de posicionamento:** revise descrição, Topics, logo, capturas e
   arquitetura quando o produto, o público ou a tecnologia principal mudarem.

Não deixe a documentação defasada, mas também não reescreva o README para
registrar cada detalhe de implementação. A revisão deve acompanhar mudanças
que alteram o entendimento ou o uso do produto.

### Atualizar e retirar informação defasada

- A mudança que altera, renomeia ou remove algo visível revisa, no mesmo
  trabalho, o README, o About e os documentos que descrevem aquele ponto: o
  trecho recebe a informação nova ou sai. Não empilhe a novidade ao lado do
  texto antigo.
- Seção, âncora, link, badge, captura, requisito e item de inventário que só
  existiam para o que foi removido saem junto. Nenhum link aponta para seção
  que não existe mais.
- Antes de fechar a mudança, procure nos textos públicos o nome do recurso, o
  comando, o caminho, a versão, o número e a imagem afetados: o que deixou de
  ser verdade é corrigido ou removido.
- A descrição do About segue uma frase sobre o que o produto é hoje e para
  quem serve. Quando escopo, público ou nome mudam, reescreva a frase em vez
  de acumular funções; revise Topics, Website e as caixas ligadas na home na
  mesma passada.
- Requisito, versão mínima, porta, medida e contagem exata envelhecem rápido:
  mudou o valor no projeto, mudou o texto na mesma mudança.
- O histórico do que mudou vive no `CHANGELOG.md` e nas releases; o README
  descreve apenas o estado atual.

## Encerramento do projeto

Projeto descontinuado não se apaga: apagar quebra clones, links, citações e
builds que dependem dele.

- Abra o README com a nota de descontinuação: o que foi encerrado, a data e o
  sucessor real, se existir. Sem sucessor, diga isso e pare.
- Publique a release final registrando o encerramento e responda as issues e
  pull requests abertos dizendo o estado.
- Arquive o repositório em Settings → Danger Zone → Archive this repository.
  Ele fica somente leitura, com histórico, releases e código preservados.
  Excluir é o último recurso, não o primeiro.

## Limpeza antes de publicar

Antes de preparar um commit ou uma publicação, confira `git status --short` e
revise os arquivos que serão adicionados. Procure especialmente por logs,
arquivos de build, cópias de banco de dados, exportações, capturas temporárias,
arquivos `.env`, relatórios locais e rascunhos.

Não remova arquivos por suposição. Use uma simulação, como `git clean -nd`,
para identificar resíduos ignorados e explique o resultado antes de apagar
qualquer coisa. Um arquivo fica no repositório somente quando tem função clara
no produto, na documentação, nos testes ou na distribuição.

## Primeiro uso e acesso ao GitHub

Quando o pedido envolver criar, organizar, versionar ou publicar um projeto,
verifique primeiro a disponibilidade de Git, GitHub CLI, identidade local,
repositório e remoto. Faça essas verificações sem alterar o computador.

Se faltar Git ou GitHub CLI, informe o que falta e ofereça o instalador ou
comando oficial. Instale somente quando o usuário solicitar explicitamente.
Se a conta não estiver autenticada, inicie o fluxo oficial de login e deixe a
pessoa concluir a autorização no navegador. Não solicite senha, token, cookie,
chave privada ou código de autenticação no chat.

Use `user.name` e `user.email` já configurados no repositório quando forem
adequados. Se a identidade não existir ou a conta pessoal e a organização
exigirem identidades diferentes, pergunte qual deve ser usada. Recomende o
e-mail `noreply` do GitHub para privacidade; ele continua permitindo que o
GitHub associe o commit ao perfil e à foto da pessoa. Configure a identidade
por repositório, não globalmente, quando houver conta corporativa e pessoal no
mesmo computador.

## Revisão final

Antes de concluir, confira que About, Topics, README, changelog, links,
licença, imagens e releases descrevem o mesmo produto, que nenhum trecho
descreve comportamento, arquivo ou recurso que já não existe e que âncoras
nomeadas e links relativos do que mudou resolvem. Informe o que foi
configurado e o que foi deixado de fora porque ainda não existe no projeto.

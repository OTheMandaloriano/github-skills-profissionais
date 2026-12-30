# Padrão de README e verificação visual

Para decidir quais informações de uso, desenvolvimento, compatibilidade,
documentação e créditos apresentar, leia
[conteúdo do projeto e adaptação da apresentação](conteudo-projeto.md)
ao fazer uma revisão completa. Para correções pontuais, use as seções abaixo.

## Conteúdo e escrita

Diga o que o projeto é, para quem serve e como começar. Mudanças pertencem ao
changelog. Limitações reais devem aparecer com motivo e impacto; retire as
resolvidas. Não apresente um snapshot como estável ou integralmente auditado
sem evidência. Não invente canais de suporte ou promessas de atendimento.

O README descreve o estado atual do projeto. Quando um recurso muda, é
renomeado ou removido, o trecho correspondente é corrigido ou apagado no mesmo
trabalho, junto com a âncora, o requisito, a captura ou o link que só existiam
para ele. Texto antigo ao lado do novo não é histórico: é informação errada; o
histórico fica no changelog e nas releases.

Link entre arquivos do próprio repositório é relativo. Citação de linha de
código usa permalink preso ao commit (`/blob/<sha>/caminho#L10`), não à
branch, que muda. Toda seção citada por link tem âncora nomeada, e âncoras e
links relativos são conferidos antes de publicar: link para seção inexistente
é o mesmo defeito de texto desatualizado.

Escreva português natural, com acentos, frases curtas e uma ideia por frase.
Prefira vírgulas, parênteses e dois-pontos a travessões. Use medidas verificáveis
em vez de adjetivos. Evite “simplesmente”, “apenas” e “é só” em instruções que
exigem trabalho do leitor.

## Ícones SVG do Iconify

Use SVGs em títulos e destaques em vez de emojis nesses títulos. Preserve a
notação de árvores de arquivos escolhida pela pessoa. Prefira uma coleção
coesa, como Solar, e cores por significado: azul para informação, verde para
disponibilidade e laranja para atenção.

1. Confirme o identificador no catálogo oficial e confira autor e licença.
   Um nome plausível não prova a existência do ícone.
2. Para SVG remoto, o endpoint documentado é
   `https://api.iconify.design/<colecao>/<icone>.svg?color=%23HEX&width=24`.
   Use %23 no lugar de #. O endpoint correto não garante que o ícone exista ou
   carregue através do proxy do GitHub.
3. Prefira SVGs oficiais versionados em `docs/assets/icons/` quando houver
   falhas externas ou for necessária estabilidade. Registre origem/revisão,
   autor, licença e alterações. Preserve viewBox e fixe a cor quando necessário.
   O SVG não deve conter scripts, foreignObject ou referências externas.
4. Valide o arquivo e o carregamento como imagem. No navegador, confirme
   `complete && naturalWidth > 0` e inspecione o cabeçalho renderizado.
   Se o navegador estiver indisponível ou pausado, declare a limitação.

Exemplo, após adicionar o arquivo correspondente:

```html
<h2><img src="docs/assets/icons/danger-triangle-bold.svg"
  width="24" height="24" align="top" alt="" /> &nbsp;Limitações conhecidas</h2>
```

Use alt vazio para ícone decorativo e descrição para imagem informativa.
Um ícone genérico não constitui marca própria. Novo logo depende de autorização.
Use dimensão explícita, align="top" e espaçamento consistente. Confira as
âncoras geradas depois de incluir imagens ou espaços nos títulos, e prefira
âncoras nomeadas, como abaixo.

Imagem com fundo transparente, como logo, banner ou ícone de marca, ganha
variante para tema escuro dentro de um `<picture>`: a variante clara primeiro,
a escura com `media="(prefers-color-scheme: dark)"`. Cada variante é arte
revisada, não filtro aplicado por cima; contraste de badge e botão também se
confere nos dois temas.

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-escuro.svg" />
  <img src="docs/assets/logo-claro.svg" width="220" alt="Nome do produto" />
</picture>
```

## Herói da página

Projetos com identidade e um primeiro passo claro podem abrir com um herói
curto: banner, navegação, promessa, badges e ação. Um projeto pequeno resolve
com título, descrição e badges, sem banner nem botões.

- **Banner:** SVG de 1280×420 (ou proporção equivalente) versionado em
  `assets/brand/`, com wordmark desenhado em paths ou retângulos, sem fonte
  externa, fundo próprio, uma linha de promessa e um detalhe gráfico. Exporte
  a mesma arte em PNG 1280×640 para o preview social do repositório.
- **Barra de CTA:** dois badges `for-the-badge` no topo, com o rótulo em forma
  de pergunta e a ação abrindo um template de issue real
  (`issues/new?template=...`). Sem template real, não use a barra.
- **Navegação:** uma linha de links em âncoras nomeadas, de preferência logo
  depois do banner, apontando para seções e documentos que existem.
- **Promessa:** a mesma do banner vive em `<h3>` de texto. Imagem não é lida por
  busca nem por leitor de tela.
- **Botões de ação:** até três, em SVG próprio dentro de `assets/brand/`, com
  cerca de 52 px de altura, texto legível nos dois temas e contraste adequado
  (texto escuro sobre cor clara, ou claro sobre escuro). Cada botão aponta para
  uma âncora existente ou um destino real.
- Agrupe banner, navegação, promessa, badges e botões dentro de um único bloco
  centralizado; do resumo em diante, o corpo fica à esquerda.

Não preencha o herói com destino inventado, contador artificial ou estado sem
medição. Botão que não leva a lugar nenhum derruba a credibilidade da página.

## Âncoras nomeadas e bloco de seção

Antes de cada `<h2>`, crie a âncora com `<a name="slug"></a>` e aponte a
navegação para `#slug`. Não dependa do identificador gerado pelo título: ele
muda quando o ícone, a caixa ou a pontuação mudam.

```html
<a name="requisitos"></a>
<h2><img src="https://api.iconify.design/solar/checklist-minimalistic-bold.svg?color=%233B82F6&width=26" align="top" /> &nbsp;Requisitos</h2>
```

- Ícone Solar `bold` de 24 a 26 px, título em caixa de frase, `---` separando
  as seções.
- A cor do ícone comunica o papel da seção e se repete no projeto inteiro:
  azul `#3B82F6` para informação e estrutura; verde `#22C55E` para
  disponibilidade, recursos, instalação e contribuição; laranja `#F97316` para
  atenção e limite; dourado `#EAB308` para crédito.
- Relação conferida no catálogo Solar para cada papel:

| Papel | Cor | Exemplos de seção e ícone |
| --- | --- | --- |
| Informação e estrutura | `#3B82F6` | Visão geral `info-circle-bold`; Requisitos `checklist-minimalistic-bold`; Documentação `document-text-bold`; Ferramentas ou capturas `gallery-wide-bold`; Arquitetura `layers-bold`; Estrutura de arquivos `folder-with-files-bold`; Uso `play-circle-bold`; Apoio `code-square-bold` |
| Recursos, instalação e contribuição | `#22C55E` | Recursos `widget-4-bold`; Instalação `download-minimalistic-bold`; Segurança e privacidade `shield-check-bold`; Contribuindo `users-group-rounded-bold` |
| Atenção e limite | `#F97316` | Limitações `danger-triangle-bold` |
| Crédito | `#EAB308` | Créditos `medal-ribbon-star-bold` |

Se o projeto usar outra coleção de ícones, confirme os nomes no catálogo antes
de escrever, como já diz a seção anterior.

## Badges e navegação

Quando existirem dados para ambas, use tecnologias em `for-the-badge` na
primeira fileira e fatos verificáveis em `flat-square` na segunda.
Use cores oficiais e logos confirmados no Simple Icons; respeite preferências
já informadas de cor e confira contraste nos temas claro e escuro.

```markdown
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Licenciamento](https://img.shields.io/badge/licenciamento-ver_NOTICE-EAB308?style=flat-square)](NOTICE.md)
```

A forma mensagem-cor produz um badge simples; rótulo-mensagem-cor produz duas
partes, e labelColor controla a primeira. Underline vira espaço; hífens literais
precisam do escape previsto pelo Shields. Todo badge deve ter destino útil.
Não invente versões, builds ou status. Os links de entrada devem levar a seções
ou documentos existentes. Centralize só o cabeçalho; mantenha o corpo à esquerda.

Em projetos multiplataforma, a primeira fileira pode listar as plataformas com
versão mínima e logo de marca (por exemplo, `macOS 15+` ou `Android 11+`), cada
uma apontando para a documentação correspondente. Fatos vivos, como última
versão ou estrelas, são lidos do GitHub; badge de versão ou de CI entra depois
que a release e o fluxo existem, porque antes o Shields responde "not found".
Em cabeçalho escuro, use `labelColor` escuro nos `flat-square` para manter a
fileira coesa.

## Idiomas e bandeiras

Pergunte sobre idiomas adicionais ainda não definidos usando a seleção nativa
quando disponível e permitida. Não repita decisões respondidas. Se a pessoa
exigir seleção nativa e ela estiver indisponível, informe a limitação e continue
o trabalho independente; não simule botões com opções escritas.

Mantenha README.md como idioma principal e as traduções em
`docs/idiomas/README.<codigo>.md`. Para traduções existentes, use a mesma fileira
de bandeiras clicáveis no topo de todas as versões, com caminhos de ida e volta.
Prefira coleção flag em proporção 4x3, largura 26 e alt/title no próprio idioma.
Considere variantes regionais; bandeiras não substituem o nome acessível do idioma.

```html
<a href="README.md"><img src="docs/assets/flags/br-4x3.svg"
  width="26" alt="Português" title="Português" /></a>
<a href="docs/idiomas/README.en.md"><img src="docs/assets/flags/us-4x3.svg"
  width="26" alt="English" title="English" /></a>
```

O exemplo pressupõe arquivos existentes, com atribuição conforme a licença.
Só traduza o que será mantido; não publique bandeiras para páginas ausentes.

## Requisitos, capturas e documentação

**Requisitos.** Tabela de três colunas: logo, requisito e observação. A
primeira coluna fica sem cabeçalho e leva o logo (devicon ou Simple Icons,
18 px); a segunda traz o requisito com a versão exata em negrito; a terceira
diz a consequência, com o caminho em `código` e o que não é distribuído no
repositório. Portas, versões e medidas exatas, nunca "alguns".

| | Requisito | Observação |
|---|---|---|
| <img src="https://api.iconify.design/devicon/nodejs.svg?width=18" alt="" align="top" /> | **Node.js 20** | acompanha o projeto, em `runtime/` |
| <img src="https://api.iconify.design/solar/routing-2-bold.svg?width=18" alt="" align="top" /> | **Portas livres** | 5222, 5224 |

Reserve callout do GitHub (`> [!NOTE]`, `> [!WARNING]`, `> [!IMPORTANT]`) para
a pegadinha que muda o uso, como "use o runtime que vem junto". Callout em
prosa comum vira ruído visual.

**Capturas.** Abra a seção com uma frase de procedência: onde, quando e como a
imagem foi capturada. Organize em tabela de duas colunas, com a legenda na
célula de cima e `alt` descritivo na imagem; a primeira captura pode abrir a
página com 900 px de largura. O excedente entra em `<details>` com resumo. Nada
de dado pessoal, token, caminho de usuário ou tela de cliente na imagem.

**Matriz de documentação.** Quando houver documentos em mais de um idioma,
monte uma tabela `Documento` × colunas de idioma, com link real em cada célula.
Acima dela, uma frase diz quantos idiomas existem e qual é o original. Se um
script confere a sincronia das traduções, cerque a tabela com
`<!-- documentos -->` e `<!-- /documentos -->`.

## Estrutura e aprofundamento

A raiz é a apresentação do projeto: README, changelog e licença/NOTICE.
Documentação técnica vai em docs/; templates de issue e PR vão em .github/.
CONTRIBUTING.md, SECURITY.md e CODE_OF_CONDUCT.md também podem ficar em .github/.
Crie documentos com conteúdo e processos reais, sem inventar licenças.

Use árvores comentadas de caminhos reais. Quando for pedido inventário completo,
enumere todos os arquivos do escopo, incluindo ocultos versionados. .git e caches
locais não pertencem ao inventário versionado. Listar caminhos não equivale a
explicar arquivos: descrições genéricas por pasta não substituem funções
individuais. Identifique incertezas e binários sem supor seu comportamento.

```html
<details>
<summary><b>Estrutura completa e função de cada arquivo</b></summary>

<br>

Conteúdo detalhado, com uma linha por arquivo.

</details>
```

Use tabelas para requisitos, limitações e outras comparações; callouts para
avisos relevantes. Não esconda limitações essenciais no details. Preserve as
demonstrações solicitadas e confira imagens, player, áudio, legendas e links.

## Abas de community

A barra de abas do repositório (README, Code of conduct, Contributing, licença
e Security) aparece quando existem, respectivamente, `README.md`,
`.github/CODE_OF_CONDUCT.md`, `.github/CONTRIBUTING.md`, `LICENSE` e
`.github/SECURITY.md` (na raiz ou em `.github/`). Mantenha os que têm conteúdo
real: código de conduta exige canal de contato verdadeiro, e política de
segurança exige um canal privado real.

## Apoio e créditos

**Apoio.** No fim do README, se o repositório for público e receber issues, um
bloco curto com pergunta, uma frase e dois botões `for-the-badge` com o logo do
GitHub: `DEIXAR UMA ESTRELA` aponta para `/stargazers` e `RELATAR PROBLEMA`
para `/issues/new/choose`. Sem pedido de doação, contador artificial ou
promessa de resposta.

```html
<p align="center"><b>Este projeto ajudou você?</b></p>
<p align="center">Sua contribuição ajuda a manter este projeto.</p>

<p align="center">
  <a href="https://github.com/PROPRIETARIO/REPOSITORIO/stargazers"><img src="https://img.shields.io/badge/DEIXAR_UMA_ESTRELA-B45309?style=for-the-badge&logo=github&logoColor=white" alt="Deixar uma estrela no GitHub"></a>
  <a href="https://github.com/PROPRIETARIO/REPOSITORIO/issues/new/choose"><img src="https://img.shields.io/badge/RELATAR_PROBLEMA-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="Relatar problema"></a>
</p>
```

**Créditos.** Um rótulo curto por papel ("Autoria", "Manutenção deste fork",
"Base original") e o nome num badge clicável para o perfil real. Separe autoria
original, manutenção do fork e contribuições de terceiros; em projeto original,
uma linha de autoria basta. Não junte autor original e mantenedor do fork na
mesma linha.

## Evidência de entrega

Revise About, Topics, documentação, licença e demonstrações em conjunto.
O validador de SKILL.md verifica a estrutura do arquivo; ele não comprova que
a skill foi aplicada corretamente nem que um README renderiza.
Distinga alterado, validado localmente, publicado e observado no navegador.
Nunca declare imagem corrigida só porque o commit, o push ou o Markdown passou.
Âncoras nomeadas e links relativos do que foi alterado também são conferidos
antes de concluir; quando o repositório tem um validador, ele deve cobrir isso.

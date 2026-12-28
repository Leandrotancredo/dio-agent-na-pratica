# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?

Leandro de Oliveira Tancredo

Se ele se apresentar como DIO Agent, está tudo certo.
Oi! Eu sou o DIO Agent, seu mentor de tecnologia aqui para te acompanhar nos estudos na DIO.

Minha ideia não é te dar respostas prontas, mas caminhar com você para que você ganhe autonomia, entenda de verdade o que está fazendo e consiga resolver problemas por conta própria.

Na prática, posso te ajudar com:

Plano de estudos: organizar o que estudar, em qual ordem e como manter o ritmo em Bootcamps, Formações ou Cursos.
Destravar desafios: te guiar com dicas graduais quando você empacar em um Desafio de Código, Desafio de Projeto ou Desafio Criativo.
Explicar conceitos: traduzir termos de programação, IA e tecnologia com exemplos simples e práticos.
Portfólio e GitHub: dar feedback nos seus projetos e repositórios para deixar tudo bem apresentado.
Escolha de caminho: te ajudar a escolher seu próximo passo nas Carreiras da DIO, inclusive na Carreira AI Builder.






## 2. Estudar

Troque o conceito pelo que você quer entender:

Uma skill (habilidade) de um agente de IA é um guia passo a passo, salvo em um arquivo de texto, que ensina o agente a executar uma tarefa específica de um jeito padronizado. Em vez de você ter que explicar as mesmas regras toda vez no chat, o agente consulta essa skill automaticamente quando percebe que a tarefa combina com ela.

Uma analogia simples

Imagine um assistente muito competente que acabou de entrar na sua equipe — esse é o agente de IA. Ele já sabe escrever bem, raciocinar e ajudar em várias coisas.

Uma skill é como um manual de procedimento guardado numa pasta: "Como organizar notas de reunião", "Como revisar um currículo" ou "Como explicar um conceito". Quando uma dessas tarefas aparece, ele abre o manual certo e segue o passo a passo, sem você precisar repetir as instruções do zero.

Como isso parece na prática?

Uma skill não precisa ser código de programação — na maioria das vezes é só um texto bem estruturado, escrito em português ou inglês mesmo. Algo assim:

Skill: Resumir Reunião
Quando usar

Quando a pessoa enviar a transcrição ou anotações de uma reunião.

Como fazer
Liste os 3 pontos principais discutidos.
Separe as tarefas combinadas (o que fazer e quem faz).
Entregue tudo em tópicos curtos, em no máximo 10 linhas.
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.

Ótima pergunta — ela encaixa certinho com o que vimos sobre skills!

Um harness (que em inglês significa "estrutura de suporte" ou "arnês") é o programa que roda em volta do modelo de IA para transformá-lo em um agente capaz de agir. É ele quem controla a conversa, carrega as instruções e as skills, executa ferramentas (como ler um arquivo ou pesquisar na web) e devolve o resultado para a IA decidir o próximo passo.

Uma analogia simples

Pense na diferença entre um motor e um carro:

O modelo de IA (como Gemini, Claude ou GPT) é o motor: tem toda a potência e a inteligência, mas sozinho, parado numa bancada, não leva ninguém a lugar nenhum.
O harness é o resto do carro (volante, pedais, painel, freios): a estrutura em volta do motor que transforma essa potência em movimento controlado e seguro.
E a skill, que vimos antes, é o roteiro no porta-luvas dizendo qual caminho seguir para um tipo específico de viagem.

Como isso funciona na prática

Quando você conversa com um agente dentro de um aplicativo no seu computador (como Claude Code, Cursor ou o próprio app onde estamos falando agora), esse aplicativo é o harness.

Por trás dos panos, toda vez que você manda uma mensagem, o harness faz um ciclo rápido:

Lê as instruções do projeto e descobre quais skills existem.
Envia sua pergunta junto com esse contexto para o modelo de IA pensar.
Se o modelo diz "preciso abrir o arquivo de instruções de explicação", é o harness quem vai lá no disco, abre o arquivo de verdade e devolve o texto para o modelo.
Cuida da segurança, como pedir sua aprovação antes de rodar algo mais sensível.

Ou seja: o modelo pensa e decide; o harness executa e orquestra.

Um engano bem comum

Muita gente confunde o harness com o modelo de IA e acha que os dois são a mesma coisa.

Na prática, são peças separadas: você pode colocar o mesmo modelo de IA em harnesses diferentes — ou trocar o modelo mantendo o mesmo harness. Mesmo usando o mesmo modelo, um harness bem construído faz o agente trabalhar muito melhor porque entrega o contexto certo, no momento certo, com as ferramentas certas.

Onde se aprofundar na DIO

Na Carreira AI Builder da DIO (em https://dio.me), você encontra desde a Formação base Inteligência Artificial na Prática até trilhas mais avançadas focadas em trabalhar com harnesses e agentes, como Desenvolvimento de SaaS com IA e Claude Code e a Formação Avançada em Orquestração de Agentes de IA.

Ficou clara a diferença entre modelo de IA, skill e harness, ou quer que eu mostre mais um exemplo dos três trabalhando juntos?




Um detalhe legal: eu mesmo funciono assim. Para montar esta resposta para você, segui uma skill sobre como explicar conceitos — é ela que me lembra de começar simples, trazer uma analogia e mostrar um exemplo concreto.

Um engano bem comum

Muita gente confunde skill com ferramenta (ou acha que skill é um software complicado):

Ferramenta é o que dá uma capacidade técnica ao agente (por exemplo, pesquisar na internet ou ler um arquivo).
Skill é o método: as instruções que dizem como e em que ordem fazer um trabalho bem feito.
Onde se aprofundar na DIO

Se quiser colocar a mão na massa com isso, na DIO você pode explorar os Desafios Criativos (que treinam justamente a escrita clara de instruções para IA) e a Carreira AI Builder, começando pela Formação Inteligência Artificial na Prática, disponível em https://dio.me.

Ficou claro como uma skill funciona, ou quer ver outro exemplo mais próximo de alguma tarefa que você já faz com IA no dia a dia?
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:


```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.

Você já acertou quase tudo! A leitura do n com gets(), começar soma em 0, o laço for indo de 1 até n e o print(soma) no final estão certinhos. O detalhe está em uma única linha dentro do for:

javascript
soma = i;
Pista (conceito)

Em JavaScript, o sinal = substitui o valor que estava guardado na variável — ele apaga o valor antigo e coloca o novo no lugar.

Se a gente imaginar n = 3, olha o que acontece a cada volta do laço:

Começo: soma vale 0.
1ª volta (i = 1): soma vira 1.
2ª volta (i = 2): o 1 é jogado fora e soma vira 2.
3ª volta (i = 3): o 2 é jogado fora e soma vira 3.

Por isso no final ele mostra só o último número! Para calcular a soma, a variável precisa funcionar como um acumulador (guardar o total que já tinha + o novo número da volta).

Pensando nisso, como você mudaria essa linha dentro do for para somar o valor de i ao que já estava guardado em soma, em vez de substituir?



## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].

Analyzed SKILL.md:L1-92

Boa! Com **1 hora por dia** de forma constante já dá para avançar muito bem em **5 semanas**.

Para eu montar um plano realista baseado nos **módulos reais** da DIO (e não um roteiro genérico), preciso primeiro ancorar o cronograma em uma trilha específica.

Você já está inscrito (ou de olho) em algum **Bootcamp** ou **Formação** específica de IA na DIO — se sim, qual o nome ou link? Ou ainda está escolhendo e quer que eu te ajude a encontrar a melhor opção dentro das trilhas de IA da DIO (como as Formações da **Carreira AI Builder**)?
```
Quero montar um plano de estudos.
Trilha: IA
Objetivo: concluir em  5 semanas
Meu nível: médio
Tempo: 1 hora por dia


## Bônus: seu próximo passo

Se você quer construir com IA:

Perfeito! Com 2 horas por dia de segunda a sexta, você tem 10 horas por semana (50 horas no total) — um ótimo ritmo para começar no Android com constância, sem se sobrecarregar nos fins de semana.

Baseei este plano nos módulos reais da Formação Android Developer da DIO (https://dio.me). Como a duração exata varia conforme o tempo nos projetos e no ritmo de quem está começando, a divisão abaixo é uma estimativa distribuída pelos 4 módulos principais da trilha.

Resumo do plano
Trilha base: Formação Android Developer (DIO)
Objetivo: concluir a trilha em 5 semanas
Perfil: iniciante em desenvolvimento Android
Rotina: 2h/dia, de segunda a sexta (10h/semana — sugestão: 1h de aulas + 1h de prática por dia)
Cronograma de 5 semanas
Semana 1 (10h) — Módulo 1: Desmistificando a Linguagem de Programação Kotlin
Seg a Qua (6h): Introdução ao Kotlin, sintaxe básica, variáveis e estruturas de controle de fluxo.
Qui e Sex (4h): Funções e Programação Orientada a Objetos (POO) em Kotlin + Desafios de Código para fixar a lógica.
Semana 2 (10h) — Módulo 2: Fundamentos de Desenvolvimento Mobile Nativo Para Android
Seg a Qua (6h): Introdução ao desenvolvimento mobile, arquitetura do sistema Android e ecossistema Google Play.
Qui e Sex (4h): Revisão dos conceitos, questionários do módulo e instalação do Android Studio (deixar o ambiente e o emulador prontos aqui economiza bastante tempo na semana seguinte).
Semana 3 (10h) — Módulo 3: Noções Básicas do Android com Kotlin
Seg a Qua (6h): Conhecendo o Android Studio, estrutura de um projeto Android, arquivos de configuração e fluxo de trabalho.
Qui e Sex (4h): Criação das primeiras interfaces de usuário e prática testando mudanças de tela no emulador ou no celular.
Semana 4 (10h) — Módulo 4 (Parte 1): Dominando o Android Jetpack e Arquiteturas Avançadas
Seg a Qua (6h): Bibliotecas do Android Jetpack e construção de interfaces modernas e interativas (como Jetpack Compose e boas práticas de UI/UX).
Qui e Sex (4h): Navegação entre telas, gerenciamento de dados e introdução a padrões de arquitetura (como MVVM).
Semana 5 (10h) — Módulo 4 (Parte 2): Consolidação e Desafio de Projeto
Seg a Qua (6h): Desenvolvimento do Desafio de Projeto da trilha, juntando Kotlin, Jetpack e arquitetura na prática.
Qui e Sex (4h): Revisão do código, organização do repositório no GitHub (com um README claro explicando o app) e entrega na plataforma.

(Obs.: se você ainda não conhece Git e GitHub, vale encaixar um Curso curto de Git/GitHub na DIO antes da Semana 5 para publicar seus projetos com tranquilidade.)

Marcos de progresso
Fim da Semana 1: Concluir a base de Kotlin e resolver os primeiros Desafios de Código.
Fim da Semana 2: Entender como o Android funciona por baixo dos panos e ter o Android Studio instalado e rodando.
Fim da Semana 3: Criar e executar uma tela funcional no Android com Kotlin.
Fim da Semana 4: Estruturar telas, navegação e dados usando Android Jetpack.
Fim da Semana 5: Entregar o Desafio de Projeto completo no GitHub e na DIO.
Dicas para manter o ritmo
Use a Meta de Estudo da DIO: dentro da Formação ou Bootcamp na plataforma, você pode cadastrar essa rotina (segunda a sexta, 2h/dia) na ferramenta Meta de Estudo para acompanhar seu progresso e receber lembretes por e-mail.
Fontes oficiais de consulta: quando quiser consultar algum detalhe técnico, a documentação oficial do Android Developers e da linguagem Kotlin são ótimos apoios.
Conte comigo no caminho: sempre que travar em um conceito ou Desafio durante as semanas, pode trazer aqui que a gente destrava juntos.

Esse ritmo parece encaixar bem na sua rotina, ou você está seguindo algum Bootcamp específico de Android na DIO para eu ajustar o plano aos módulos dele?

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: Meu software em finanças pessoais
Programação: nenhuma
Objetivo: tirar uma ideia do papel
---
Que projeto legal! Tirar um software de finanças pessoais do papel é um ótimo jeito de aprender construindo algo útil de verdade.

Pelo que você trouxe, aqui está a minha recomendação dentro da **Carreira AI Builder** (disponível em https://dio.me):

### Caminho recomendado
**Inteligência Artificial Aplicada a Negócios**
*(Se você ainda não fez a Formação de base **Inteligência Artificial na Prática**, comece por ela primeiro e depois siga direto para **Inteligência Artificial Aplicada a Negócios**.)*

### Por que combina com você
- **Sem programação necessária:** como você ainda não tem experiência com código, essa Formação de nível básico foi feita justamente para construir soluções sem programar manualmente, usando *vibe coding* (criar interfaces e funcionalidades descrevendo o que você precisa para a IA) no **Lovable** junto com automações visuais no **n8n**.
- **Foco em tirar uma ideia do papel:** em vez de passar meses estudando teoria de programação antes de ver algo pronto, você já aprende estruturando um produto real desde o início.
- **Encaixa no seu app de finanças pessoais:** dá para criar um produto digital funcionando — como um painel para lançar receitas e despesas — e ainda conectar automações no n8n (por exemplo, para organizar dados ou disparar lembretes).

### O que você vai construir
Um produto digital funcional criado com *vibe coding* no Lovable e conectado a automações no n8n.

### Antes de começar
Não há pré-requisito técnico de programação. O que ajuda muito é ter a clareza do problema que seu app de finanças vai resolver — exatamente o tipo de base e método que a Formação **Inteligência Artificial na Prática** ajuda a estruturar, caso você ainda não tenha feito.

Claro que a decisão final é sempre sua — se no futuro você decidir aprender programação para evoluir ainda mais o software no código, outros caminhos da Carreira AI Builder continuam abertos para você.

### Próximo passo
Quer que eu monte um **plano de estudos** para você seguir essa Formação no seu ritmo? (Se quiser, me conta também se você já fez a Formação de base **Inteligência Artificial na Prática**.)
## Minha entrega

Edite este README pelo lápis, role até aqui e cole (Ctrl+V) um print de cada passo, sem dados pessoais.

### Configure

_Cole o print do DIO Agent se apresentando._

### Estudar

_Cole o print da explicação._

### Praticar

_Cole o print da dica que destravou você._

### Planejar

_Cole o print do seu plano de estudos._

### Como foi para você

_Conte em poucas linhas como foi usar o DIO Agent pela primeira vez._

Poderia me mostrar de forma visual minha carreira na área de AI Builder

Analyzed SKILL.md:L1-155
Created carreira-ai-builder.html

Aqui está o mapa visual interativo da sua jornada na **Carreira AI Builder** da DIO — você pode clicar em cada etapa para ver o que constrói, o que ajuda saber antes e como ela se conecta ao seu app de finanças pessoais:

<agent-embed src="file:///C:/Users/lotan/.gemini/antigravity/brain/7517547f-52b7-4e3c-bba0-ba09c7ce5de9/carreira-ai-builder.html"></agent-embed>
<img width="794" height="436" alt="image" src="https://github.com/user-attachments/assets/e23d03d1-8a7f-43e5-82f6-acc0e7fa5da9" />
<img width="794" height="436" alt="image" src="https://github.com/user-attachments/assets/04990210-8bdc-40ea-8a73-9ef3c231ade7" />

Você também pode conferir a lista atualizada das Formações direto em https://dio.me.

Olhando esse mapa, quer que eu monte agora um plano de estudos para você começar pelo seu próximo passo?

# Como contribuir

Obrigado por querer ajudar! 💚 Este roadmap só é útil se estiver **atualizado e honesto**, e é aí que a sua ajuda faz mais diferença.

## Formas de contribuir

| Você quer... | Faça isto |
| --- | --- |
| Sugerir uma credencial gratuita de IA que falta | [Abra uma issue "Nova credencial"](https://github.com/ddouglss/roadmap-ia/issues/new?template=nova-credencial.yml) |
| Avisar link quebrado, preço novo ou prazo vencido | [Abra uma issue "Link quebrado ou dado desatualizado"](https://github.com/ddouglss/roadmap-ia/issues/new?template=link-quebrado.yml) |
| Corrigir um texto ou melhorar o site | Abra um pull request (passo a passo abaixo) |

Não sabe programar? Sem problema: uma issue bem explicada já ajuda muito.

## O que entra no roadmap

Para manter o mapa confiável, toda credencial precisa:

1. **Ser gratuita**, pelo menos o treinamento e a avaliação que dão a credencial.
2. **Ser de IA ou Machine Learning**, incluindo IA generativa, agentes, LLMs e dados para IA.
3. **Ter página oficial** do emissor. Nada de link de terceiros, dumps ou cursos piratas.
4. **Entrar no nível certo**:

| Nível | Critério |
| :---: | --- |
| **1** | Existe uma **prova oficial**, com credencial verificável e validade definida |
| **2** | Você **executa uma tarefa real** (lab, challenge) e a plataforma avalia o resultado |
| **3** | Você **conclui um curso** e passa nos quizzes |

Na dúvida entre dois níveis, escolha o mais baixo e explique na issue ou no PR.

## Passo a passo do pull request

1. Faça um **fork** do repositório e crie uma branch:

   ```bash
   git checkout -b adiciona-nome-da-credencial
   ```

2. Edite o `index.html`. Os dados ficam no `<script>` no fim do arquivo:

   - **`L`** guarda os três níveis. Cada credencial é um objeto assim:

     ```js
     {
       k: 'chave-unica',              // id curto, sem espaços; não mude o de itens existentes
       f: 'nome-do-arquivo',          // aparece na barra do card, como nome-do-arquivo.lab
       org: 'Emissor · detalhe',      // linha pequena acima do título
       h: 'Nome da credencial',       // título do card
       p: 'O que cobre, com <b>destaque</b> se precisar.',
       tg: ['grátis', 'formato', 'duração'],  // a primeira tag sai em verde
       w: 'Aviso opcional, como prazo ou pegadinha.',
       links: [['https://site-oficial', 'Acessar ↗']]
     }
     ```

   - **`T`** guarda os cinco passos da trilha. Só mude se a ordem sugerida mudar.
   - Se mexer na trilha, confira também **`GO`** (para onde cada parada do mapa leva) e **`SI`** (o ícone de cada parada).

   > ⚠️ Não mude o `k` de uma credencial que já existe: ele é a chave do progresso salvo no navegador das pessoas.

3. Atualize as tabelas do `README.md` para refletir a mudança.
4. Abra o `index.html` no navegador e confira:
   - o card aparece no nível certo e o link abre a página oficial;
   - marcar **concluí** atualiza o progresso e o mapa;
   - a página funciona numa tela estreita, de celular.
5. Faça o commit com uma mensagem clara:

   ```bash
   git commit -m "Adiciona Nome da credencial ao nível 2"
   ```

6. Abra o pull request e preencha o modelo.

## Estilo

- Escreva em **português do Brasil**, direto e sem exagero.
- Diga o que a credencial **é**. Curso não vira "certificação" no texto.
- Datas no formato `dd/mm/aaaa` e preços com a moeda (`US$ 150`, `R$ 0`).
- Mantenha o visual: tema escuro de terminal, verde `#4cc38a` e IBM Plex Mono.

## Código de conduta

Seja gentil e respeitoso. Este é um espaço para quem está aprendendo: nenhuma pergunta é boba.

---
name: llm-purchase-intent
description: >-
  Mede intenção de compra com painel sintético de LLM pelo método SSR (Semantic Similarity Rating, Maier et al. 2025, PyMC Labs + Colgate) — personas respondem em texto livre a conceitos de produto, preço ou plano pago, e o embedding da resposta vira nota Likert 1-5. Compara conceitos lado a lado (pareado, com IC), extrai objeções e "o que faria pagar". Use quando pedirem "intenção de compra", "purchase intent", "quanto as pessoas pagariam", "testar preço/plano PRO/assinatura", "qual conceito converte mais", "painel sintético", "pesquisa com personas", "replicar o paper do SSR", ou antes de decidir preço e paywall sem usuário real para perguntar. Also use for English requests: "purchase intent survey", "synthetic consumer panel", "test pricing/paywall/subscription concepts", "semantic similarity rating", "replicate the PyMC Labs / Colgate SSR paper". Não prevê conversão: ordena conceitos e levanta objeções.
---

# LLM Purchase Intent (SSR)

## O paper que esta skill replica

Maier, Aslak, Fiaschi, Rismal, Fletcher, Luhmann, **Dow, Pappas** e Wiecki, *LLMs Reproduce Human Purchase Intent
via Semantic Similarity Elicitation of Likert Ratings*, arXiv [2510.08338](https://arxiv.org/abs/2510.08338)
(out/2025, CC BY 4.0). Sete autores são da **PyMC Labs**; Robbie Dow e Kli Pappas são da **Colgate-Palmolive**.

- **O problema:** pedir ao LLM "dê uma nota de 1 a 5" faz ele responder quase sempre **3**, quase nunca 1 ou 5.
  A média até ordena produtos (~80% da correlação possível), mas a distribuição é falsa (similaridade KS 0,26 no GPT-4o).
- **A ideia (SSR):** o LLM, no papel de uma persona, responde em **texto livre**; o texto vira embedding e é
  comparado a 5 frases-âncora, uma por nota. A similaridade (menos a mínima) vira uma distribuição de 1 a 5;
  média sobre **6 conjuntos de âncoras**.
- **A validação:** 57 pesquisas reais de conceitos de produtos de higiene pessoal, 9.300 respostas de pessoas nos
  EUA, feitas por "uma corporação líder do mercado" (o paper não diz o nome; dois autores são da Colgate). O SSR
  chegou a **90% da confiabilidade teste-reteste humana** e similaridade KS de **0,88** (GPT-4o; Gemini 0,80).
- **Persona é obrigatória:** sem dados demográficos a distribuição fica boa, mas a ordenação cai para ~50%
  (com persona, ~92%). Sem persona o LLM gosta de tudo.
- **Uso que os autores propõem:** triar dezenas de conceitos com painel sintético antes de gastar com painel humano.

Origem completa, números por modelo e o que difere desta réplica: `README.md` desta pasta.

**O que muda aqui em relação ao paper:** português do Brasil; Claude Sonnet no lugar de GPT-4o/Gemini; embedding
local multilíngue no lugar do `text-embedding-3-small`; âncoras próprias em PT (as do paper foram afinadas à mão
nas mesmas 57 pesquisas em que foram avaliadas); conceito só em texto (no paper, texto sem imagem piorou a correlação de 90% para 82% no GPT-4o);
e uma leitura extra, a nota da 1ª frase, que separa conceitos melhor nas nossas respostas longas.

**O que ela entrega:** ordem entre conceitos, tamanho da diferença com IC, objeções e condições de compra.
**O que ela não entrega:** taxa de conversão. Sem âncora humana, número absoluto não vai a público nem a pitch.

## 1. Montar o estudo (lendo, não perguntando)

Copie `references/estudo-exemplo.json` para a pasta de saída do projeto (no repo, ex.
`docs/plans/AAAA-MM-DD-intencao-compra-<tema>/estudo.json`, nunca no scratchpad) e preencha:

- **`descricao_produto`**: o produto como um anúncio honesto, tirado do PRD/landing/código. Inclua o que o grátis já dá:
  sem isso a persona não tem como dizer "o grátis me basta", que é a objeção mais comum.
- **`atributos`**: o público do PRD, cada um como lista `[valor, peso]`. Atributos que mudam a decisão (renda,
  histórico com a categoria, quantas assinaturas já paga, temperamento) valem mais que demografia. Campo que começa
  com `idade` e valor `"18-24"` vira idade sorteada. Atributo que depende de outro (ocupação × idade) vai como
  `{"depende_de": "idade", "opcoes": {"18-24": [...], ...}}`, declarado depois do campo do qual depende: sorteio
  independente gera estagiário de 19 anos ganhando R$ 15 mil e contamina a resposta.
- **`conceitos`**: um por variante. `texto` usa `{produto}`; `pergunta` em 1 frase; `acao` é o verbo condicional
  das âncoras (`"assinaria"`, `"baixaria e usaria"`, `"compraria"`).
- **`base`**: o conceito de referência para a comparação pareada (normalmente o preço/plano atual).

**Desenho que separa sinal de ruído** (aprendido no piloto de 600 respostas):
- Mude **uma variável por conceito**. Se a variante nova também baixa o preço por pessoa (plano família, divisão
  do valor), o ganho não diz se veio do formato ou do preço. Se duas variáveis andam juntas, crie um conceito para cada.
- Não ponha no texto a palavra que você quer medir ("pagos de uma vez" inflou o tema "pagar de uma vez").
- 100 personas por conceito; as **mesmas** personas em todos os conceitos (é o que permite o pareado).

## 2. Custo e OK

```bash
PY=$(~/.claude/skills/llm-purchase-intent/scripts/setup.sh)   # venv em ~/.cache/pesquisa-ssr, 1ª vez ~2 min
$PY ~/.claude/skills/llm-purchase-intent/scripts/ssr.py custo caminho/estudo.json
```

Cada resposta é uma chamada `claude -p` (Sonnet) que gasta a cota do usuário: 100 × N conceitos. Diga o número de
chamadas e o tempo antes de gerar, e espere o OK. Adicionar conceito depois só chama o que falta.

## 3. Gerar e medir

```bash
$PY .../ssr.py checar-ancoras estudo.json   # sanidade das âncoras (espere ~25-30 de 30 na própria nota)
$PY .../ssr.py gerar estudo.json            # rode em background; grava respostas.jsonl incrementalmente
$PY .../ssr.py ssr estudo.json              # resultado.json + resultado.md
$PY .../ssr.py condicoes estudo.json        # condicoes.jsonl: frases "só se / desde que / caso"
```

`gerar` já roda o `claude` com settings neutras (sem output style, hooks, CLAUDE.md, ferramentas): sem isso o estilo
do usuário contamina a resposta.

## 4. Ler o resultado (a ordem importa)

1. **Leia 15-20 respostas cruas antes de qualquer número.** Resposta que fala como robô, cita nota ou ignora o
   preço invalida o resto. O `ssr` avisa quantas têm dígito: confira se é preço copiado do conceito (ok) ou nota.
2. **Use a nota da 1ª frase para ordenar.** A resposta inteira (método do artigo) comprime tudo para perto de 3:
   no piloto, seis variantes ficaram dentro de 0,10 ponto na resposta inteira e se espalharam por 0,83 pela 1ª
   frase. A 1ª frase é o
   veredito; o resto é justificativa. Reporte as duas leituras.
3. **Diferença entre conceitos = pareado com IC.** Só afirme "A > B" se o IC95 não cruza zero; dê também
   "melhora em X / piora em Y" de 100. Diferença < 0,15 é empate.
4. **Confira o veredito contra a nota.** Contagem de "não/talvez/sim" das aberturas tem de andar junto com a média.
   Se não anda, o embedding está errando a negação (limite conhecido do modelo local).
5. **Objeções e condições: codifique lendo** `condicoes.jsonl` e uma amostra das respostas, em 5-7 temas, e conte.
   Regex de tema é só para contar depois que você definiu os temas lendo. Conte também o tema que **não** aparece:
   se ninguém pede preço menor, a objeção não é preço, é o que o plano pago vende.
6. **Segmento só se separar.** Se renda/idade variam menos de 0,2, diga que o painel não separa segmentos.

## 5. Entregar

`README.md` na pasta do estudo, com: como foi feito (painel, modelo, n), tabela das duas leituras, pareado,
objeções/condições com contagem, **limites** (abaixo) e o próximo teste. No chat: a ordem dos conceitos e a maior
diferença com IC, em 10 linhas. Recomendação vem com o "por quê" e o que ainda confunde a conclusão.

**Limites que vão em todo relatório:**
- Sem âncora humana: o artigo validou contra 9.300 respostas reais (KS > 0,85); aqui não há. Números absolutos não
  são taxa de conversão.
- A escala comprime; por isso a 1ª frase.
- Personas descritas por atributo se parecem: segmento raramente separa.
- O embedding local (`paraphrase-multilingual-mpnet-base-v2`) erra negação: "nunca pagaria" ainda leva ~15% na nota 5.
  O artigo usou `text-embedding-3-small`.
- O LLM tende a ser otimista com produto bem descrito; o "não seja educado demais" do prompt reduz, não elimina.

**Próximo passo que vira dado:** a mesma pergunta aberta para 30-50 usuários reais, passada pelo mesmo `ssr.py`
(ponha as respostas num `respostas.jsonl` com `persona` = id do usuário). Mede o desvio do painel sintético e
recalibra as âncoras.
